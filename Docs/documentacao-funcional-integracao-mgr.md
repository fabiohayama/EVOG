# Documentação Funcional — Integração MGRNET (EDI) x Protheus

**Cliente:** Evog
**Processo:** Recepção da programação de entregas (EDI) e geração automática de Pedidos de Venda
**Versão do documento:** 1.0 — 15/12/2026
**Base:** plano de implementação `Docs/feature-integracao-mgr-1.md`, versão 1.6
**Situação:** especificação concluída, aguardando aprovação do cliente. Os objetos descritos aqui ainda não foram desenvolvidos.

---

## 1. Descrição

A Evog recebe dos clientes (montadoras) a programação de entregas por EDI, pela plataforma **MGRNET**. Hoje esses arquivos são consultados na plataforma e os pedidos são digitados no Protheus.

Esta integração automatiza o processo em duas etapas, executadas pelo Schedule do Protheus:

1. **Recepção dos arquivos:** o Protheus consulta a MGRNET, baixa os arquivos novos, guarda cada um numa tabela própria (ZZ0) e confirma à MGRNET que o arquivo foi recebido.
2. **Geração dos pedidos:** o Protheus lê os arquivos recebidos, interpreta o **layout 5.1 (Simplificado de Programação de Entregas)** e, para a programação **diária (DELJIT)**, inclui os Pedidos de Venda (MATA410) na empresa/filial que produz para cada cliente.

Um monitor mostra cada arquivo recebido, o resultado do processamento e os pedidos gerados, e permite reprocessar os arquivos com erro.

## 2. Objetivo

- Eliminar a digitação manual dos pedidos da programação diária.
- Garantir que todo arquivo recebido fique registrado no Protheus, com o conteúdo original, antes de ser marcado como lido na MGRNET.
- Gerar o pedido na empresa/filial correta, com cliente, produto, preço, condição de pagamento e TES vindos dos cadastros do Protheus.
- Dar rastreabilidade entre o arquivo EDI e o Pedido de Venda: cada pedido guarda o arquivo de origem e o pedido do cliente.
- Concentrar o acompanhamento e o tratamento de erros num único monitor.

## 3. Escopo

**Dentro do escopo**

- Consulta, download e confirmação de leitura dos arquivos na API de recepção da MGRNET (`GetFileInfo`, `GetFile` e `SetDocRead`).
- Interpretação do layout 5.1, versão `02`, para todos os clientes.
- Geração de Pedido de Venda somente a partir da programação **diária (DELJIT)**.
- Monitor com visualização, reprocessamento e importação manual de arquivo.

**Fora do escopo**

- Envio de arquivos para a MGRNET (`UpLoadFile`: aviso de embarque, ASN/DESADV).
- Layouts 5.2, 5.3, 5.4 e 5.5.
- Geração de pedido a partir da programação mensal (DELFOR) ou de atraso.
- Alteração, consolidação ou eliminação de pedidos gerados por arquivos anteriores.
- Liberação automática do pedido, gravação da hora de entrega e aviso de erro por e-mail.

## 4. Premissas

| Nº | Premissa |
|---|---|
| P-01 | O layout usado é o 5.1 (Simplificado de Programação de Entregas), igual para todos os clientes. |
| P-02 | Só a programação **diária (DELJIT)** gera pedido. Arquivos DELFOR (mensal) e de atraso são recebidos, registrados e descartados (status `D`). |
| P-03 | Cada arquivo processado gera pedidos **novos**, mesmo que já exista pedido com o mesmo cliente, produto e data. Pedidos anteriores não são alterados nem eliminados. |
| P-04 | A MGRNET garante que cada programação é enviada uma única vez. A integração não verifica reenvio. |
| P-05 | O cliente é identificado pelo **COMCODE** do emitente (campo 6 do layout, ex.: `MZ7`), gravado no cadastro do cliente. Cada COMCODE corresponde a um único cliente/loja. |
| P-06 | Cada cliente é atendido por **uma única empresa/filial produtora**, informada no cadastro do cliente. Todos os itens do arquivo desse cliente vão para essa filial. |
| P-07 | O produto é identificado pela **Amarração Produto x Cliente (SA7)**, pelo código do item do cliente. O ano do modelo não é considerado. |
| P-08 | A quantidade do pedido é a **Quantidade** da programação (campo 29). A Quantidade Acumulada não é usada. A quantidade é considerada na unidade de medida do produto, sem conversão. |
| P-09 | Preço pela tabela de preço do cliente, condição de pagamento do cliente, tipo de pedido Normal, moeda 1 (real) e TES pela **TES Inteligente**, inclusive para clientes de exportação. A Evog não usará o SIGAEEC. |
| P-10 | O pedido é incluído **sem liberação**. A liberação segue o processo normal da Evog. |
| P-11 | A data de entrega é a do arquivo, mesmo quando anterior à data do processamento. A hora de entrega não é gravada. |
| P-12 | **Cadastros corretamente preenchidos são requisito.** A integração não usa valores reserva: cadastro faltando ou errado deixa o arquivo com erro, para correção e reprocessamento pelo monitor. |
| P-13 | Os erros são acompanhados **só pelo monitor**, sem aviso por e-mail. O reprocessamento de erro é manual. |
| P-14 | A importação roda num grupo de empresas por vez, hoje a empresa `01`, filial `01`. As tabelas da integração (ZZ0 e ZZ1) são compartilhadas entre as filiais desse grupo. |

## 5. Estrutura de empresas (SIGAMAT)

| Empresa | Filial | Código Emp+Fil | Nome | CNPJ |
|---|---|---|---|---|
| 01 | 01 | `0101` | EVOG MATRIZ (EVOG INDUSTRIA E COMERCIO) | 33.530.849/0001-26 |
| 01 | 02 | `0102` | EVOG FILIAL (EVOG FABRICACAO DE PECAS PLASTICAS LTDA) | 33.530.849/0002-07 |
| 02 | 01 | `0201` | EVOG INDUSTRIAL | 17.194.056/0001-27 |

- **Empresa/filial central:** `01`/`01`. É onde rodam os agendamentos e onde ficam as tabelas ZZ0 e ZZ1.
- **Empresa/filial produtora:** `0101`, `0102` ou `0201`, conforme o campo **Emp/Fil Prod** (`A1_ZFILPRD`) do cliente. Para gerar pedido na empresa `02`, a integração abre um processo naquela empresa; o processo da central não muda de empresa.
- Se um dia a importação passar para o grupo `02`, as tabelas ZZ0/ZZ1 de lá começam vazias, e os parâmetros e o cadastro de clientes da integração precisam estar preenchidos nesse grupo.

## 6. Detalhamento do processo

### 6.1 Etapa 1 — Recepção dos arquivos

Executada pelo Schedule a cada 15 minutos, na empresa `01`, filial `01`.

1. Consulta à MGRNET a lista de arquivos disponíveis (`GetFileInfo`). Sem arquivos, a execução termina e o Schedule tenta de novo no próximo ciclo.
2. Para cada arquivo da lista:
   1. **Arquivo já recebido antes** (mesmo identificador GUI já gravado na ZZ0): não baixa de novo; só confirma o recebimento na MGRNET (`SetDocRead`). Isso cobre o caso em que, na execução anterior, a gravação deu certo e a confirmação falhou.
   2. **Arquivo novo:** baixa o conteúdo (`GetFile`), com até 3 tentativas em caso de falha de comunicação.
   3. Grava o arquivo na ZZ0 com status **Pendente**, o conteúdo original e o **tipo do arquivo** (DELJIT, DELFOR ou Atraso), e confere a gravação.
   4. Só depois da gravação confirmada, marca o arquivo como recebido na MGRNET (`SetDocRead`).
3. Se o download ou a gravação falhar, o arquivo **não** é marcado como recebido e continua disponível na MGRNET para o próximo ciclo. Nenhum arquivo se perde.
4. A falha de um arquivo não interrompe os demais. Ao final, o log do servidor registra os totais: listados, baixados, gravados, confirmados e com erro.

### 6.2 Etapa 2 — Geração dos Pedidos de Venda

Executada pelo Schedule a cada 15 minutos, na empresa `01`, filial `01`. Processa os arquivos com status **Pendente**, dos mais antigos para os mais novos.

**a) Leitura e validação do arquivo**

1. Converte o conteúdo recebido para texto e o grava no registro (campo **Conteúdo**).
2. Lê as linhas conforme o layout 5.1 e valida a estrutura: tamanho mínimo da linha, tipo de release válido e data de entrega válida. Erro de layout leva o arquivo inteiro para **Erro**.
3. **Tipo de release:** se não for DELJIT, o arquivo é **Desconsiderado** (status `D`) e nenhum pedido é gerado.
4. **Quantidade:** linhas com quantidade zero são ignoradas. Se nenhuma linha tiver quantidade, o arquivo é **Desconsiderado** com a mensagem "Arquivo sem quantidades a programar".

**b) Agrupamento**

5. As linhas são agrupadas por **cliente (COMCODE, campo 6) + pedido do cliente (campo 11)**. Cada grupo gera **um Pedido de Venda**, com um item por linha. Um arquivo pode gerar vários pedidos.
6. Se o grupo já tiver pedido registrado na ZZ1 (reprocessamento), ele é pulado.

**c) Roteamento para a empresa/filial produtora**

7. Na empresa central, localiza o cliente pelo **Cod.Cli EDI** (`A1_ZIDEDI`) e lê a **Emp/Fil Prod** (`A1_ZFILPRD`). Nessa busca, o cadastro serve só de DE-PARA, e o bloqueio do cliente não é considerado.
8. Confere se a empresa/filial informada existe. Se não existir ou estiver em branco, o grupo fica com erro.

**d) Geração na empresa/filial produtora**

9. Na empresa/filial produtora, a integração:
   - localiza o cliente pelo mesmo **Cod.Cli EDI** e confere se ele **não está bloqueado** nessa empresa;
   - verifica se o pedido do grupo **já existe** (proteção contra duplicidade em caso de queda no meio do processo). Se existir, devolve esse pedido sem gerar outro;
   - valida a condição de pagamento e a tabela de preço do cliente e o parâmetro de tipo de operação;
   - para cada linha, encontra o **produto** pela amarração Produto x Cliente (SA7), o **preço** na tabela de preço do cliente e a **TES** pela TES Inteligente;
   - acumula todas as inconsistências do grupo. Se houver alguma, o pedido não é gerado e o grupo fica com erro;
   - sem inconsistências, inclui o **Pedido de Venda** pela rotina-padrão (MATA410) e devolve o número gerado.
10. Cada pedido gerado é registrado na **ZZ1** (empresa, filial e número do pedido).

**e) Resultado do arquivo**

11. Todos os grupos com pedido: o arquivo fica **Integrado** (`I`).
12. Algum grupo com erro: o arquivo fica com **Erro** (`E`). Os pedidos dos outros grupos continuam gerados. No reprocessamento, só os grupos sem pedido são gerados.
13. Todas as mensagens ficam no campo **Resultado** do registro, com data e hora, preservando o histórico de execuções anteriores.

### 6.3 Regras de preenchimento do Pedido de Venda

**Cabeçalho (SC5)**

| Campo do pedido | Origem | Regra |
|---|---|---|
| Tipo de pedido (`C5_TIPO`) | Fixo | `N` (Normal) |
| Cliente / Loja (`C5_CLIENTE`, `C5_LOJACLI`) | Cadastro de clientes da empresa produtora | Cliente com **Cod.Cli EDI** = COMCODE do arquivo (campo 6) |
| Condição de pagamento (`C5_CONDPAG`) | Cliente | Condição de pagamento do cliente (`A1_COND`). Em branco = erro |
| Tabela de preço (`C5_TABELA`) | Cliente | Tabela de preço do cliente (`A1_TABELA`). Em branco = erro |
| Emissão (`C5_EMISSAO`) | Sistema | Data do processamento |
| Moeda (`C5_MOEDA`) | Fixo | `1` (real), também para exportação |
| ID EDI MGR (`C5_ZIDZZ0`) | Integração | Identificador do arquivo na ZZ0 |
| GUI EDI MGR (`C5_ZGUI`) | Integração | Identificador do arquivo na MGRNET (vazio na importação manual) |
| Pedido EDI (`C5_ZPEDIDO`) | Arquivo, campo 11 | Pedido do cliente; vazio quando o arquivo não traz pedido |

**Itens (SC6)**

| Campo do pedido | Origem | Regra |
|---|---|---|
| Item (`C6_ITEM`) | Sistema | Sequencial, com as linhas ordenadas por produto e data de entrega |
| Produto (`C6_PRODUTO`) | Amarração Produto x Cliente (SA7) | Produto amarrado ao código do item do cliente (campo 24). O produto precisa estar ativo |
| Quantidade (`C6_QTDVEN`) | Arquivo, campo 29 | Quantidade da entrega, com 4 decimais (ex.: `00000000010400000` = 1.040) |
| Preço de venda / de lista (`C6_PRCVEN`, `C6_PRUNIT`) | Tabela de preço do cliente | Preço vigente na data do processamento. Sem preço = erro |
| Tipo de operação (`C6_OPER`) | Parâmetro `GK_MGROPER` | Operação da TES Inteligente definida para a filial |
| TES (`C6_TES`) | TES Inteligente | Regra da TES Inteligente para a operação, o cliente e o produto. Sem regra = erro |
| Entrega (`C6_ENTREG`) | Arquivo, campo 27 | Data da entrega, sem ajuste |
| Pedido do cliente (`C6_PEDCLI`) | Arquivo, campo 11 | Pedido do cliente |
| Quantidade liberada (`C6_QTDLIB`) | Fixo | `0`: o pedido é incluído sem liberação |

**Demais campos:** seguem os inicializadores e gatilhos do cadastro (por exemplo, vendedor e transportadora do cliente e armazém do produto). Todo campo que a implantação tornar obrigatório no pedido precisa ter inicializador ou gatilho; caso contrário, o pedido é recusado e o arquivo fica com erro.

**Dados do arquivo que não são usados:** Quantidade Acumulada (campo 23), código do item da Evog (campo 25), unidade de medida (campo 30) e hora de entrega (campos 28 e 41).

### 6.4 Campos do layout 5.1 utilizados

| Nº | Campo | Posições | Uso na integração |
|---|---|---|---|
| 5 | Tipo de release | 021 | `1` = DELFOR, `2` = DELJIT, `3` = Atraso. Só `2` gera pedido. Gravado no campo **Tipo Arquivo** da ZZ0 |
| 6 | Código do cliente (COMCODE) | 022-035 | Identifica o cliente (ex.: `MZ7`) e agrupa os pedidos |
| 11 | Pedido | 076-087 | Agrupa os pedidos; vai para **Pedido EDI** e **Pedido do cliente** |
| 24 | Código do item do cliente | 224-253 | Localiza o produto na amarração Produto x Cliente |
| 27 | Data da entrega | 285-292 | Data de entrega do item (AAAAMMDD) |
| 29 | Quantidade da entrega | 295-311 | Quantidade do item (4 decimais) |

As linhas têm entre 334 e 632 posições. Linhas vazias são ignoradas, e linha com menos de 334 posições é erro de layout. O layout completo está em `Docs/Layouts_Completo_Jun2026v1.pdf`, seção 5.1.

### 6.5 Status do arquivo

| Status | Legenda no monitor | Significado | Próxima ação |
|---|---|---|---|
| `P` — Pendente | Amarelo | Arquivo recebido, aguardando a Etapa 2 | Automática (próximo ciclo do Schedule) |
| `I` — Integrado | Verde | Todos os pedidos do arquivo gerados | Nenhuma |
| `E` — Erro | Vermelho | Erro de layout ou de cadastro em algum grupo | Corrigir o cadastro e **Reprocessar** pelo monitor |
| `D` — Desconsiderado | Azul | Arquivo que, por regra, não gera pedido (DELFOR, atraso ou sem quantidade) | Nenhuma (não é reprocessável) |

### 6.6 Mensagens de processamento

| Mensagem (campo **Resultado**) | Status | Como tratar |
|---|---|---|
| Conteúdo base64 vazio ou inválido | E | Verificar o arquivo na MGRNET; importar manualmente, se necessário |
| Layout não reconhecido: linha `<n>` com `<x>` posições | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Layout não reconhecido: tipo de release `<x>` na linha `<n>` | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Inconsistência de layout na data de entrega | E | Verificar o arquivo com a MGRNET |
| Tipo de release `<x>` não configurado para gerar pedido (GK_MGRTPRL) | D | Nenhuma: DELFOR ou atraso |
| Arquivo sem quantidades a programar | D | Nenhuma |
| Cliente não encontrado/ambíguo para o código EDI `<COMCODE>` (A1_ZIDEDI) | E | Preencher o **Cod.Cli EDI** em um único cliente/loja, na empresa central e na produtora |
| Cliente `<cod>`/`<loja>` sem empresa/filial produtora válida (A1_ZFILPRD) | E | Preencher a **Emp/Fil Prod** do cliente com `0101`, `0102` ou `0201` |
| Cliente `<cod>`/`<loja>` bloqueado em `<empresa>`/`<filial>` | E | Desbloquear o cliente na empresa produtora |
| Cliente sem condição de pagamento | E | Preencher a condição de pagamento do cliente na empresa produtora |
| Cliente sem tabela de preço | E | Preencher a tabela de preço do cliente na empresa produtora |
| Item cliente `<código>` sem amarração Produto x Cliente (SA7) | E | Cadastrar a amarração Produto x Cliente na empresa produtora |
| Item cliente `<código>` ambíguo na SA7: `<produtos>` | E | Deixar um único produto para o código do item do cliente |
| Produto `<cod>` sem preço na tabela `<tab>` | E | Incluir o produto, com preço vigente, na tabela de preço do cliente |
| Parâmetro GK_MGROPER não preenchido em `<empresa>`/`<filial>` | E | Preencher o tipo de operação da filial |
| Sem TES Inteligente (SFM) para a operação `<op>`, cliente `<cod>`/`<loja>` e produto `<prod>` | E | Cadastrar a regra de TES Inteligente (área fiscal) |
| Texto de erro da rotina de Pedido de Venda (MATA410) | E | Tratar conforme a mensagem (ex.: TES bloqueada, campo obrigatório sem valor) |
| Falha na thread de geração do pedido em `<empresa>`/`<filial>` | E | Reprocessar; se persistir, verificar o log do servidor |
| Pedido do grupo `<cliente>`/`<pedido>` já gerado anteriormente | — | Informativa (reprocessamento) |
| Pedido já existente | — | Informativa: pedido gerado numa execução interrompida, agora registrado |
| Pedido `<número>` gerado em `<empresa>`/`<filial>` com `<n>` item(ns) | — | Informativa (sucesso) |

### 6.7 Reprocessamento e importação manual

- **Reprocessar:** disponível só para arquivos com status **Erro**. Depois da correção do cadastro, o usuário seleciona o arquivo no monitor e escolhe **Reprocessar**. Só os grupos sem pedido são gerados; os pedidos já gerados não se repetem.
- **Importar arquivo:** contingência e testes. O usuário escolhe um arquivo `.txt` no layout 5.1, que é copiado para o servidor e gravado na ZZ0 como **Pendente** (remetente "MANUAL", sem GUI). A Etapa 2 o processa no próximo ciclo.
- **Cópia de pedido:** ao copiar na MATA410 um pedido gerado pela integração, os campos **ID EDI MGR**, **GUI EDI MGR** e **Pedido EDI** ficam em branco no pedido novo, que não tem origem EDI.

## 7. Fluxo operacional

Diagrama do fluxo geral: `Docs/Fluxo.drawio` (imagem em `Docs/Fluxo.drawio.png`).

![Fluxo da integração MGRNET x Protheus](Fluxo.drawio.png)

```text
[Schedule Etapa 1 — 15 min, empresa 01/filial 01]
  GetFileInfo -> há arquivos? -não-> fim
     | sim, para cada arquivo
     v
  já existe na ZZ0? -sim-> SetDocRead (confirma) -> próximo
     | não
     v
  GetFile -> grava ZZ0 (Pendente, tipo do arquivo) -> gravação confirmada? -não-> fica pendente na MGRNET
     | sim
     v
  SetDocRead (marca como recebido)

[Schedule Etapa 2 — 15 min, empresa 01/filial 01]
  ZZ0 Pendente -> converte e lê o layout 5.1 -> erro de layout? -sim-> Erro
     -> não é DELJIT ou sem quantidade? -sim-> Desconsiderado
     -> agrupa por cliente + pedido do cliente
     -> para cada grupo: já tem pedido na ZZ1? -sim-> próximo grupo
        -> cliente na empresa central (Cod.Cli EDI) -> Emp/Fil Prod
        -> na empresa/filial produtora:
             cliente desbloqueado -> pedido já existe? -> produto (SA7)
             -> preço (tabela do cliente) -> TES Inteligente -> inclui Pedido de Venda
        -> sucesso: registra na ZZ1 | erro: acumula a mensagem
  -> todos os grupos com pedido: Integrado | algum erro: Erro
```

**Papéis no processo**

| Quem | O que faz | Quando |
|---|---|---|
| Sistema (Schedule) | Recebe os arquivos e gera os pedidos | A cada 15 minutos |
| Usuário responsável pelo EDI | Acompanha o monitor; trata os arquivos com erro e reprocessa | Diariamente |
| Cadastro / comercial | Mantém clientes (Cod.Cli EDI, Emp/Fil Prod, condição, tabela), amarrações Produto x Cliente e tabelas de preço | Antes da entrada em produção e a cada cliente ou item novo |
| Fiscal | Define o tipo de operação e mantém as regras de TES Inteligente das filiais | Antes da entrada em produção e quando as regras mudarem |
| Comercial / faturamento | Libera e fatura os pedidos pelo processo normal | Conforme a rotina da Evog |
| TI / infraestrutura | Mantém o Schedule, a saída HTTPS para a MGRNET e os diretórios no servidor | Contínuo |

**Rotina diária do usuário**

1. Abrir o monitor e filtrar os arquivos com status **Erro** (vermelho).
2. Ler o campo **Resultado** e corrigir o cadastro indicado (tabela da seção 6.6).
3. Selecionar o arquivo e escolher **Reprocessar**.
4. Conferir que o status passou para **Integrado** e, em **Visualizar**, os pedidos gerados.

## 8. Tabelas customizadas

| Tabela | Descrição | Compartilhamento | Conteúdo |
|---|---|---|---|
| **ZZ0** | Arquivos EDI MGRNET | Compartilhada (filiais `01` e `02` da empresa `01`) | Um registro por arquivo recebido: dados da MGRNET, conteúdo original e em texto, tipo do arquivo, status e log de processamento |
| **ZZ1** | Pedidos gerados EDI MGR | Compartilhada (como a ZZ0) | Um registro por Pedido de Venda gerado: arquivo de origem, cliente e pedido do EDI, empresa, filial e número do pedido |

**Índices**

| Tabela | Ordem | Chave | Descrição |
|---|---|---|---|
| ZZ0 | 1 | `ZZ0_FILIAL+ZZ0_ID` | Filial + ID |
| ZZ0 | 2 | `ZZ0_FILIAL+ZZ0_GUI` | Filial + GUI |
| ZZ0 | 3 | `ZZ0_FILIAL+ZZ0_STATUS+DTOS(ZZ0_DATA)` | Filial + Status + Data Msg |
| ZZ1 | 1 | `ZZ1_FILIAL+ZZ1_IDZZ0+ZZ1_CODCLI+ZZ1_PEDCLI` | Filial + ID Arquivo + Cliente + Pedido EDI |
| ZZ1 | 2 | `ZZ1_FILIAL+ZZ1_EMPPED+ZZ1_FILPED+ZZ1_PEDIDO` | Filial + Empresa + Filial + Pedido |

As duas tabelas são alimentadas só pela integração: no monitor, todos os campos são apenas para visualização.

## 9. Campos customizados

### 9.1 Tabela ZZ0 — Arquivos EDI MGRNET

| Campo | Tipo | Tam. | Título | Descrição |
|---|---|---|---|---|
| ZZ0_FILIAL | Caractere | Filial | Filial | Filial do sistema (em branco: tabela compartilhada) |
| ZZ0_ID | Caractere | 36 | ID | Identificador único do registro |
| ZZ0_DATA | Data | 8 | Data Msg | Data da mensagem na MGRNET |
| ZZ0_EMPMGR | Caractere | 4 | Empresa MGR | Código da empresa na MGRNET |
| ZZ0_ARQUIV | Caractere | 128 | Arquivo | Nome do arquivo |
| ZZ0_GUI | Caractere | 13 | GUI | Identificador do arquivo na MGRNET |
| ZZ0_SENDER | Caractere | 80 | Remetente | Originador na MGRNET (`MANUAL` na importação manual) |
| ZZ0_TAMANH | Numérico | 10 | Tamanho | Tamanho do arquivo em bytes |
| ZZ0_ASSUNT | Caractere | 128 | Assunto | Assunto da mensagem |
| ZZ0_BASE64 | Memo | 10 | Base64 | Conteúdo original recebido (base64) |
| ZZ0_DATINC | Data | 8 | Dt Inclusao | Data de inclusão |
| ZZ0_HRINC | Caractere | 8 | Hr Inclusao | Hora de inclusão |
| ZZ0_DTPROC | Data | 8 | Dt Process. | Data do último processamento |
| ZZ0_HRPROC | Caractere | 8 | Hr Process. | Hora do último processamento |
| ZZ0_STATUS | Caractere | 1 | Status | `P`=Pendente; `I`=Integrado; `E`=Erro; `D`=Desconsiderado |
| ZZ0_TPARQ | Caractere | 1 | Tipo Arquivo | `1`=DELFOR; `2`=DELJIT; `3`=Atraso (tipo de release do arquivo) |
| ZZ0_TEXTO | Memo | 10 | Conteudo | Conteúdo do arquivo em texto |
| ZZ0_RESULT | Memo | 10 | Resultado | Log de processamento, com data e hora de cada execução |

### 9.2 Tabela ZZ1 — Pedidos gerados EDI MGR

| Campo | Tipo | Tam. | Título | Descrição |
|---|---|---|---|---|
| ZZ1_FILIAL | Caractere | Filial | Filial | Filial do sistema (em branco: tabela compartilhada) |
| ZZ1_IDZZ0 | Caractere | 36 | ID Arquivo | ID do arquivo de origem (ZZ0) |
| ZZ1_CODCLI | Caractere | 14 | Cod.Cli EDI | COMCODE do cliente no EDI |
| ZZ1_PEDCLI | Caractere | 12 | Pedido EDI | Pedido do cliente no EDI (pode ser vazio) |
| ZZ1_EMPPED | Caractere | 2 | Emp. Pedido | Empresa onde o pedido foi gerado |
| ZZ1_FILPED | Caractere | Filial | Fil. Pedido | Filial onde o pedido foi gerado |
| ZZ1_PEDIDO | Caractere | 6 | Pedido | Número do Pedido de Venda gerado |
| ZZ1_DATINC | Data | 8 | Dt Inclusao | Data de inclusão |
| ZZ1_HRINC | Caractere | 8 | Hr Inclusao | Hora de inclusão |

### 9.3 Campos em tabelas-padrão

| Tabela | Campo | Tipo | Tam. | Título | Descrição | Edição |
|---|---|---|---|---|---|---|
| SA1 — Clientes | A1_ZIDEDI | Caractere | 14 | Cod.Cli EDI | COMCODE do cliente no EDI MGR (ex.: `MZ7`). Identifica o cliente nos arquivos | Alterável |
| SA1 — Clientes | A1_ZFILPRD | Caractere | 4 | Emp/Fil Prod | Empresa + filial que gera o pedido do cliente: `0101`, `0102` ou `0201`. Validado contra as filiais existentes | Alterável |
| SC5 — Pedidos de Venda | C5_ZIDZZ0 | Caractere | 36 | ID EDI MGR | ID do arquivo de origem (ZZ0) | Somente leitura |
| SC5 — Pedidos de Venda | C5_ZGUI | Caractere | 13 | GUI EDI MGR | Identificador do arquivo na MGRNET | Somente leitura |
| SC5 — Pedidos de Venda | C5_ZPEDIDO | Caractere | 12 | Pedido EDI | Pedido do cliente no EDI (campo 11) | Somente leitura |

Os campos da SA1 e da SC5 são criados nas empresas `01` e `02`. Os campos da SC5 são preenchidos só pela integração e ficam em branco na cópia de pedido.

## 10. Parâmetros customizados

| Parâmetro | Tipo | Conteúdo padrão | Descrição | Onde preencher |
|---|---|---|---|---|
| GK_MGRURL | Caractere | `https://api.mgrnet.com.br` | URL base da API MGRNET | Empresa central |
| GK_MGRUSR | Caractere | (vazio) | Usuário na plataforma MGRNET | Empresa central |
| GK_MGRPSW | Caractere | (vazio) | Senha na plataforma MGRNET | Empresa central |
| GK_MGRVER | Caractere | (vazio) | Identificação do cliente na API (`Client.<código>.1`) | Empresa central |
| GK_MGRTENT | Numérico | `3` | Número de tentativas por chamada à API | Empresa central |
| GK_MGRTPRL | Caractere | `2` | Tipos de release que geram pedido (1=DELFOR, 2=DELJIT, 3=Atraso). Padrão: só DELJIT | Empresa central |
| GK_MGROPER | Caractere | (vazio) | Tipo de operação da TES Inteligente usado nos pedidos EDI | Cada filial produtora (`0101`, `0102`, `0201`) |
| GK_MGRLOG | Caractere | `\mgr\logs\` | Diretório no servidor para os logs de exceção | Empresa central |
| GK_MGRIMP | Caractere | `\mgr\import\` | Diretório no servidor para a importação manual | Empresa central |

Os parâmetros são criados nas empresas `01` e `02`. Usuário e senha da MGRNET ficam **somente** nos parâmetros: nunca aparecem em fontes, logs ou mensagens.

## 11. Menus customizados

| Rotina | Módulo | Descrição | Opções |
|---|---|---|---|
| `custom.evog.integracaoMGR.monitor.u_monitorMGR` — Monitor da Integração MGR | SIGAFAT | Browse dos arquivos recebidos (ZZ0), com legenda por status | **Visualizar** (arquivo e pedidos gerados), **Reprocessar** (só status Erro) e **Importar arquivo** (contingência) |

O monitor é incluído no menu do SIGAFAT (Configurador > Menus), no grupo de usuários responsável pelo EDI, definido na implantação.

**Agendamentos (Schedule — não são menus)**

| Rotina | Descrição | Frequência | Empresa/Filial |
|---|---|---|---|
| `custom.evog.integracaoMGR.buscaArquivosMGR.u_sBuscaArquivosMGR` | Etapa 1 — recepção dos arquivos | 15 minutos | `01`/`01` |
| `custom.evog.integracaoMGR.processaPedidos.u_sProcessaPedidos` | Etapa 2 — geração dos pedidos | 15 minutos | `01`/`01` |

Se o Schedule do ambiente não aceitar o nome com namespace, as duas rotinas rodam como job no `appserver.ini` (seções `[MGR_BUSCAARQ]` e `[MGR_PROCPED]`, a cada 900 segundos, empresa `01`, filial `01`). As duas etapas têm trava de execução: uma nova execução não começa enquanto a anterior está rodando, mesmo que agendada em outra filial.

## 12. Fontes customizados

Pasta no repositório: `Integracoes/MGR/`.

| Fonte | Descrição |
|---|---|
| `Update/UPDMGR01.prw` | Update de dicionário (`U_UPDMGR01`): cria as tabelas ZZ0 e ZZ1, os campos da SA1 e da SC5, os índices, os parâmetros e os helps. Executado uma vez em cada empresa (`01` e `02`), com acesso exclusivo |
| `custom.evog.integracaoMGR.apiMGR.tlpp` | Comunicação com a API MGRNET (`GetFileInfo`, `GetFile`, `SetDocRead`), com novas tentativas e sem registrar credenciais em log |
| `custom.evog.integracaoMGR.tabelaZZ0.tlpp` | Gravação e atualização das tabelas ZZ0 e ZZ1 (inclusão do arquivo, status, resultado e pedidos gerados) |
| `custom.evog.integracaoMGR.layout51.tlpp` | Leitura e validação do layout 5.1 |
| `custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` | Etapa 1 — recepção dos arquivos (Job: `u_jBuscaArquivosMGR`; Schedule: `u_sBuscaArquivosMGR`) |
| `custom.evog.integracaoMGR.processaPedidos.tlpp` | Etapa 2 — leitura, filtros, agrupamento e roteamento dos pedidos (Job: `u_jProcessaPedidos`; Schedule: `u_sProcessaPedidos`; reprocessamento: `u_processaPedidos`) |
| `custom.evog.integracaoMGR.geraPedido.tlpp` | Geração do Pedido de Venda na empresa/filial produtora: cliente, duplicidade, produto, preço, TES e inclusão pela MATA410 (`u_geraPedido`). Se o ambiente não aceitar o nome com namespace, ganha o atalho `U_MGRGERPV` |
| `custom.evog.integracaoMGR.monitor.tlpp` | Monitor da integração (`u_monitorMGR`, `u_reprocessar`, `u_importarArquivo`) |
| `MT410CPY.tlpp` | Ponto de entrada da cópia de pedido (seção 13) |

Todos os fontes são TLPP (o update é AdvPL), gravados em cp1252.

## 13. Pontos de entrada

| Ponto de entrada | Rotina-padrão | Momento | O que faz |
|---|---|---|---|
| `MT410CPY` | MATA410 — Pedidos de Venda (opção **Copiar**) | Depois de carregar cabeçalho e itens do pedido copiado | Limpa **ID EDI MGR** (`C5_ZIDZZ0`), **GUI EDI MGR** (`C5_ZGUI`) e **Pedido EDI** (`C5_ZPEDIDO`), para que o pedido novo não pareça ter origem EDI |

Se já existir um `MT410CPY` no ambiente da Evog, a limpeza é acrescentada ao fonte existente.

## 14. Cadastros e configurações necessários

Lista de conferência para a implantação. Cadastros corretamente preenchidos são requisito da integração (premissa P-12).

**Empresa central (`01`/`01`)**

- [ ] Parâmetros `GK_MGRUSR`, `GK_MGRPSW` e `GK_MGRVER` preenchidos com os dados de acesso da MGRNET.
- [ ] Todo cliente EDI cadastrado com **Cod.Cli EDI** (`A1_ZIDEDI`) e **Emp/Fil Prod** (`A1_ZFILPRD`), inclusive os atendidos só pela empresa `02`. Nessa empresa, o cadastro serve só de DE-PARA e pode estar bloqueado.

**Cada empresa/filial produtora (`0101`, `0102`, `0201`)**

- [ ] Cliente com o mesmo **Cod.Cli EDI**, desbloqueado, com condição de pagamento e tabela de preço. Um único cliente/loja por COMCODE.
- [ ] Amarração Produto x Cliente (SA7): um produto para cada código de item do cliente (ex.: `26306724`, `52032530`, `52168102`, `52178761`, `52178762`).
- [ ] Produtos ativos, com a unidade de medida em que o cliente programa (não há conversão).
- [ ] Tabela de preço do cliente com os produtos e preços vigentes.
- [ ] Tipo de operação (`GK_MGROPER`) definido pelo fiscal e regras de TES Inteligente cadastradas para clientes nacionais e de exportação.
- [ ] Campos obrigatórios do pedido com inicializador ou gatilho.

**Servidor e ambiente**

- [ ] Saída HTTPS do servidor de aplicação para `api.mgrnet.com.br` (porta 443).
- [ ] Diretórios `\mgr\logs\` e `\mgr\import\` criados no servidor.
- [ ] Schedules (ou jobs) das duas etapas ativos na empresa `01`, filial `01`.
- [ ] Monitor incluído no menu do SIGAFAT do grupo de usuários do EDI.
- [ ] Acesso ao Configurador restrito, porque a senha da MGRNET fica no parâmetro `GK_MGRPSW`.

## 15. Segurança

- Usuário e senha da MGRNET ficam só nos parâmetros `GK_MGRUSR` e `GK_MGRPSW`. Nunca aparecem em fontes, no log do servidor, em arquivos de log, no campo **Resultado** nem em coleções de teste versionadas.
- O conteúdo dos arquivos não é escrito no log do servidor; só identificador, nome e tamanho.
- A senha fica em texto no parâmetro. Por isso, o acesso ao Configurador deve ser restrito.

## 16. Riscos e pontos de atenção

| Ponto | Descrição | Situação |
|---|---|---|
| Demanda acumulada | A programação de entregas é substitutiva: cada release reapresenta o horizonte do item. Como cada arquivo gera pedidos novos, sem alterar os anteriores, a demanda em aberto se acumula a cada release. Eliminar resíduos de pedidos anteriores fica fora do escopo | Aceito pela Evog |
| Reenvio de arquivo | Se a MGRNET reenviar o mesmo programa com outro identificador, os pedidos são gerados em dobro e precisam ser eliminados manualmente | Aceito: a MGRNET garante o envio único |
| Unidade de medida | A quantidade é considerada na unidade do produto. Produto com unidade diferente da usada pelo cliente gera quantidade errada | Aceito: orientar o cadastro de produtos |
| TES Inteligente | Regra faltando = arquivo com erro; regra errada = pedido com TES errada, que a integração não detecta | Mitigado: regras definidas e validadas pelo fiscal |
| Cadastro divergente entre empresas | O cliente precisa ter o mesmo **Cod.Cli EDI** na empresa central e na produtora | Mitigado: lista de conferência (seção 14) |
| Pedido com muitos itens | Acima de 99 itens, a numeração do item passa a alfanumérica (`9A`, `9B`...) | Pouco provável na programação diária |
| Tempo de processamento | Cada pedido abre um processo na empresa produtora, o que leva alguns segundos | Aceitável para o volume diário |

## 17. Cenários de homologação

Os cenários completos (TEST-001 a TEST-037) estão na seção 6 do plano de implementação. Os principais, do ponto de vista funcional:

| Cenário | Resultado esperado |
|---|---|
| Arquivo DELJIT com duas datas de entrega para o mesmo item | Um pedido com dois itens, datas e quantidades do arquivo; arquivo **Integrado**; pedido sem liberação |
| Arquivo com dois pedidos do cliente | Dois Pedidos de Venda, um por pedido do cliente |
| Arquivo DELFOR | Arquivo **Desconsiderado**, tipo DELFOR, sem pedido |
| Arquivo DELJIT sem quantidade (como o `GM PED.txt` de exemplo) | Arquivo **Desconsiderado**, sem pedido |
| Cliente sem **Cod.Cli EDI**, item sem amarração, produto sem preço, sem regra de TES Inteligente | Arquivo com **Erro** e a mensagem correspondente; nenhum pedido do grupo |
| Correção do cadastro e **Reprocessar** | Só os pedidos que faltavam são gerados; arquivo **Integrado** |
| Cliente com **Emp/Fil Prod** `0201` e `0102` | Pedido gerado na empresa/filial informada; o registro na ZZ1 mostra empresa, filial e número |
| Cliente bloqueado na empresa central e ativo na produtora | Pedido gerado |
| Cliente bloqueado na empresa produtora | Arquivo com **Erro** ("bloqueado em ...") |
| Mesmo arquivo importado duas vezes | Dois pedidos distintos, cada um com o seu arquivo de origem |
| Falha de download ou de gravação | Arquivo não é marcado como recebido na MGRNET e é baixado no próximo ciclo |
| Cópia, na MATA410, de um pedido gerado pela integração | Pedido novo com os campos de origem EDI em branco |
| Data de entrega anterior à data do processamento | Pedido gerado com a data do arquivo |
| Busca da senha da MGRNET nos logs do servidor | Nenhuma ocorrência |

## 18. Pendências

Não há pendência de definição de negócio. Restam ações da Evog, previstas depois da aprovação desta documentação:

- Usuário, senha e identificação (`version`) da MGRNET.
- Teste da API com o formato real das respostas.
- Liberação da saída HTTPS do servidor para a MGRNET.
- Conferência, no dicionário da Evog, de que os nomes de tabelas e campos acima estão livres.
- Consulta à MGRNET sobre a possibilidade de a conta da Evog receber só DELJIT. Se não for possível, os DELFOR continuam sendo recebidos e descartados.

## 19. Principais decisões registradas

O histórico completo (DEF-001 a DEF-038) está no plano de implementação, seção "Revisões".

| Tema | Decisão | Ref. |
|---|---|---|
| Fluxo geral | Verificar novos arquivos → baixar → marcar como recebido → processar → gerar Pedido de Venda | DEF-001, DEF-028 |
| Tipo de programação | Só DELJIT gera pedido; DELFOR e atraso são desconsiderados | DEF-016, DEF-026 |
| Quantidade | Coluna Quantidade (campo 29); linha zerada é ignorada | DEF-003, DEF-017 |
| Novo arquivo | Sempre gera pedido novo; anteriores não são alterados | DEF-004, DEF-036 |
| Cliente | COMCODE no campo **Cod.Cli EDI**; um cliente/loja por COMCODE | DEF-007, DEF-011, DEF-037 |
| Filial produtora | Empresa + filial no campo **Emp/Fil Prod**; um cliente, uma filial | DEF-008, DEF-013, DEF-032 |
| Produto | Amarração Produto x Cliente (SA7); ano do modelo desconsiderado | DEF-010, DEF-012 |
| Vários pedidos ou clientes no arquivo | Um Pedido de Venda por cliente + pedido do cliente | DEF-014, DEF-020 |
| Regras comerciais | Tabela e condição do cliente, tipo Normal, moeda 1, sem SIGAEEC | DEF-019, DEF-031 |
| TES | TES Inteligente para todos os clientes, uma operação por filial, sem TES reserva | DEF-021, DEF-030 |
| Data e hora de entrega | Data do arquivo, sem ajuste; hora não gravada | DEF-005, DEF-023, DEF-027 |
| Liberação | Pedido incluído sem liberação | DEF-024, DEF-034 |
| Campos de origem no pedido | ID do arquivo, GUI e pedido do cliente, somente leitura e limpos na cópia | DEF-002, DEF-015, DEF-025 |
| Empresas | Importação num grupo por vez, na `01`/`01`; tabelas da integração compartilhadas | DEF-018, DEF-022, DEF-029 |
| Erros | Só no monitor; reprocessamento manual; Schedules a cada 15 minutos; 3 tentativas por chamada | DEF-033, DEF-038 |
| Cadastros | Cadastros corretos são requisito; demais campos do pedido seguem o cadastro | DEF-030, DEF-035 |

## 20. Glossário

| Termo | Significado |
|---|---|
| MGRNET | Plataforma de EDI pela qual a Evog troca arquivos com os clientes |
| EDI | Troca eletrônica de documentos entre empresas |
| DELJIT | Programação **diária** de entregas (tipo de release `2`). Gera pedido |
| DELFOR | Programação **mensal** (planejada) de entregas (tipo de release `1`). Não gera pedido |
| Atraso | Programação de itens em atraso (tipo de release `3`). Não gera pedido |
| Release | Cada nova versão da programação enviada pelo cliente |
| COMCODE | Código do emitente (cliente) na MGRNET, enviado no campo 6 do layout (ex.: `MZ7`) |
| GUI | Identificador único do arquivo na MGRNET |
| Layout 5.1 | Layout Simplificado de Programação de Entregas da MGRNET (PEM001S/PED001S) |
| Empresa/filial central | Empresa/filial onde rodam os agendamentos e ficam as tabelas da integração (`01`/`01`) |
| Empresa/filial produtora | Empresa/filial onde o pedido do cliente é gerado (`A1_ZFILPRD`) |
| TES Inteligente | Recurso do Protheus que define a TES pelas regras cadastradas (operação, cliente e produto) |

## 21. Referências

- `Docs/feature-integracao-mgr-1.md` — plano de implementação (v1.6), com requisitos, tarefas, testes e histórico de decisões.
- `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf` — contrato das APIs da MGRNET.
- `Docs/Layouts_Completo_Jun2026v1.pdf` — layouts da MGRNET (seção 5.1).
- `Docs/GM PED.txt` e `Docs/GM PEM.txt` — exemplos reais do layout 5.1 (DELJIT e DELFOR).
- `Docs/PED26344 - 72671.pdf` — visualização de uma programação diária na MGRNET.
- `Docs/Fluxo.drawio` e `Docs/Fluxo.drawio.png` — fluxo geral da integração.

## Controle de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 15/12/2026 | Versão inicial, a partir do plano de implementação v1.6 |

# Documentação Funcional — Integração MGRNET (EDI) x Protheus

**Cliente:** Evog
**Processo:** Recepção da programação de entregas (EDI) e geração e alteração automática de Pedidos de Venda
**Versão do documento:** 1.4 — 20/12/2026
**Base:** plano de implementação `Docs/feature-integracao-mgr-1.md`, versão 1.10
**Situação:** especificação revisada com as respostas de 20/12/2026 (alteração entre arquivos, tipo EDI no pedido, OP por pedido + item, alteração manual no histórico, aviso no reprocessamento e entregas que a integração não altera como as demais), aguardando aprovação do cliente e a resposta das pendências da seção 18. Os objetos descritos aqui ainda não foram desenvolvidos.

---

## 1. Descrição

A Evog recebe dos clientes (montadoras) a programação de entregas por EDI, pela plataforma **MGRNET**. Hoje esses arquivos são consultados na plataforma e os pedidos são digitados no Protheus.

Esta integração automatiza o processo em duas etapas, executadas pelo Schedule do Protheus:

1. **Recepção dos arquivos:** o Protheus consulta a MGRNET, baixa os arquivos novos, guarda cada um numa tabela própria (ZZ0) e confirma à MGRNET que o arquivo foi recebido.
2. **Geração dos pedidos:** o Protheus lê os arquivos recebidos, interpreta o **layout 5.1 (Simplificado de Programação de Entregas)** e, para as programações **diária (DELJIT)** e **mensal (DELFOR, também chamada Forecast)**, inclui os Pedidos de Venda (MATA410) na empresa/filial que produz para cada cliente. Se já existir pedido gerado pela integração com o mesmo cliente, produto e data de entrega, a integração altera a quantidade desse pedido, em vez de gerar outro, desde que não haja Ordem de Produção vinculada a ele.

Um monitor mostra cada arquivo recebido, o resultado do processamento e os pedidos gerados, e permite reprocessar os arquivos com erro. Na rotina de Pedidos de Venda (MATA410), a opção **Histórico de alterações** mostra as alterações de quantidade feitas em cada pedido, pela integração ou pelos usuários.

## 2. Objetivo

- Eliminar a digitação manual dos pedidos das programações diária (DELJIT) e mensal (DELFOR).
- Garantir que todo arquivo recebido fique registrado no Protheus, com o conteúdo original, antes de ser marcado como lido na MGRNET.
- Gerar o pedido na empresa/filial correta, com cliente, produto, preço, condição de pagamento e TES vindos dos cadastros do Protheus.
- Dar rastreabilidade entre o arquivo EDI e o Pedido de Venda: cada pedido guarda o arquivo de origem, o tipo do arquivo (DELFOR ou DELJIT) e o pedido do cliente.
- Concentrar o acompanhamento e o tratamento de erros num único monitor.
- Manter um único pedido por cliente, produto e data de entrega: a programação seguinte altera a quantidade do pedido gerado pela integração, em vez de gerar outro.
- Registrar cada alteração de quantidade e mostrá-la no próprio Pedido de Venda.

## 3. Escopo

**Dentro do escopo**

- Consulta, download e confirmação de leitura dos arquivos na API de recepção da MGRNET (`GetFileInfo`, `GetFile` e `SetDocRead`).
- Interpretação do layout 5.1, versão `02`, para todos os clientes.
- Geração de Pedido de Venda a partir das programações **diária (DELJIT)** e **mensal (DELFOR)**, com as mesmas regras.
- Monitor com visualização, reprocessamento e importação manual de arquivo (protótipo de tela na seção 6.8).
- Alteração da quantidade dos pedidos gerados pela integração com o mesmo cliente, produto e data de entrega, salvo Ordem de Produção vinculada (seção 6.9).
- Histórico de alterações do pedido, na MATA410, com as alterações feitas pela integração e as alterações manuais de quantidade nos pedidos da integração (protótipo de tela na seção 6.10).

**Fora do escopo**

- Envio de arquivos para a MGRNET (`UpLoadFile`: aviso de embarque, ASN/DESADV).
- Layouts 5.2, 5.3, 5.4 e 5.5.
- Geração de pedido a partir da programação de atraso (tipo de release `3`).
- Previsão de Vendas (SC4) a partir do DELFOR: o DELFOR gera Pedido de Venda, como o DELJIT.
- Alteração de pedidos incluídos manualmente ou copiados na MATA410.
- Eliminação ou cancelamento automático de pedidos cujas entregas deixam de vir no arquivo (PEND-030) e consolidação de pedidos.
- Liberação automática do pedido, gravação da hora de entrega e aviso de erro por e-mail.

## 4. Premissas

| Nº | Premissa |
|---|---|
| P-01 | O layout usado é o 5.1 (Simplificado de Programação de Entregas), igual para todos os clientes. |
| P-02 | As programações **diária (DELJIT)** e **mensal (DELFOR)** geram pedido, com as mesmas regras e as mesmas posições do layout. Arquivos de atraso são recebidos, registrados e descartados (status `D`). |
| P-03 | Antes de gerar pedido, a integração procura **pedido gerado via EDI** com o mesmo cliente, o mesmo produto e a mesma data de entrega. Se encontrar, altera a quantidade desse pedido (a quantidade do arquivo substitui a anterior), desde que não haja Ordem de Produção vinculada ao item; se não encontrar, gera pedido novo. Vale também entre DELFOR e DELJIT, em qualquer ordem: mesma data, mesmo produto e mesmo cliente altera; qualquer diferença (outra data, por exemplo) gera pedido novo, seja qual for o arquivo. Pedidos incluídos manualmente não são verificados nem alterados (seção 6.9). |
| P-04 | A MGRNET garante que cada programação é enviada uma única vez. A integração não verifica reenvio; se acontecer, o arquivo reenviado encontra os pedidos com as mesmas quantidades e não gera pedido em dobro. |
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
| P-15 | A Ordem de Produção gerada a partir do pedido guarda o número e o item do pedido (`C2_PEDIDO` e `C2_ITEMPV`). É por esses campos que a integração identifica a OP vinculada. |
| P-16 | A quantidade de cada entrega no arquivo é o **total da entrega** naquela data, incluído o que já foi faturado, e não um acréscimo (definição de 20/12/2026). |

## 5. Estrutura de empresas (SIGAMAT)

| Empresa | Filial | Código Emp+Fil | Nome | CNPJ |
|---|---|---|---|---|
| 01 | 01 | `0101` | EVOG MATRIZ (EVOG INDUSTRIA E COMERCIO) | 33.530.849/0001-26 |
| 01 | 02 | `0102` | EVOG FILIAL (EVOG FABRICACAO DE PECAS PLASTICAS LTDA) | 33.530.849/0002-07 |
| 02 | 01 | `0201` | EVOG INDUSTRIAL | 17.194.056/0001-27 |

- **Empresa/filial central:** `01`/`01`. É onde rodam os agendamentos e onde ficam as tabelas ZZ0 e ZZ1.
- **Empresa/filial produtora:** `0101`, `0102` ou `0201`, conforme o campo **Emp/Fil Prod** (`A1_ZFILPRD`) do cliente. Para gerar ou alterar pedido na empresa `02`, a integração abre um processo naquela empresa; o processo da central não muda de empresa. O histórico de alterações (ZZ5) fica na empresa do pedido.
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
3. **Tipo de release:** DELJIT (`2`) e DELFOR (`1`) seguem para a geração dos pedidos, com as mesmas regras. O arquivo de atraso (`3`) é **Desconsiderado** (status `D`), e nenhum pedido é gerado. Os tipos que geram pedido ficam no parâmetro `GK_MGRTPRL`.
4. **Quantidade:** linhas com quantidade zero são ignoradas. Se nenhuma linha tiver quantidade, o arquivo é **Desconsiderado** com a mensagem "Arquivo sem quantidades a programar".

**b) Agrupamento**

5. As linhas são agrupadas por **cliente (COMCODE, campo 6) + pedido do cliente (campo 11)**. As linhas do grupo que não alteram pedido existente (item d) formam **um Pedido de Venda novo**, com um item por linha. Um arquivo pode gerar vários pedidos. O layout traz uma linha por data de entrega: no DELFOR, com horizonte de meses, o pedido pode ter muitos itens (seção 16).
6. Se o grupo já tiver pedido registrado na ZZ1 (reprocessamento), ele é pulado.

**c) Roteamento para a empresa/filial produtora**

7. Na empresa central, localiza o cliente pelo **Cod.Cli EDI** (`A1_ZIDEDI`) e lê a **Emp/Fil Prod** (`A1_ZFILPRD`). Nessa busca, o cadastro serve só de DE-PARA, e o bloqueio do cliente não é considerado.
8. Confere se a empresa/filial informada existe. Se não existir ou estiver em branco, o grupo fica com erro.

**d) Geração na empresa/filial produtora**

9. Na empresa/filial produtora, a integração:
   - localiza o cliente pelo mesmo **Cod.Cli EDI** e confere se ele **não está bloqueado** nessa empresa;
   - verifica se o pedido do grupo **já existe** (proteção contra duplicidade em caso de queda no meio do processo). Se existir, devolve esse pedido sem gerar outro;
   - para cada linha, encontra o **produto** pela amarração Produto x Cliente (SA7);
   - para cada linha, procura **item de pedido gerado via EDI** com o mesmo cliente, produto e data de entrega (seção 6.9): com a mesma quantidade, nada muda; com quantidade diferente, o item será alterado, desde que **não haja Ordem de Produção vinculada** a ele; com OP, o grupo fica com erro, e a mensagem informa a OP;
   - para as linhas sem pedido a alterar, valida a condição de pagamento e a tabela de preço do cliente e o parâmetro de tipo de operação, e encontra o **preço** na tabela de preço do cliente e a **TES** pela TES Inteligente;
   - acumula todas as inconsistências do grupo. Se houver alguma, nada do grupo é gravado e o grupo fica com erro;
   - sem inconsistências, altera os pedidos existentes e inclui o **Pedido de Venda** novo pela rotina-padrão (MATA410), tudo de uma vez: se uma das gravações falhar, nenhuma fica gravada. Cada alteração é registrada no histórico do pedido (ZZ5).
10. Cada pedido gerado é registrado na **ZZ1** (empresa, filial e número do pedido). As alterações ficam no campo **Resultado** do arquivo e no histórico do pedido.

**e) Resultado do arquivo**

11. Todos os grupos processados (pedido gerado, pedido alterado ou nada a alterar): o arquivo fica **Integrado** (`I`).
12. Algum grupo com erro, inclusive Ordem de Produção que impede a alteração: o arquivo fica com **Erro** (`E`). Os outros grupos continuam gravados. No reprocessamento, os grupos que ainda não têm pedido registrado são processados de novo, sem gerar nem alterar duas vezes.
13. Todas as mensagens ficam no campo **Resultado** do registro, com data e hora, preservando o histórico de execuções anteriores.

### 6.3 Regras de preenchimento do Pedido de Venda

As regras valem igualmente para os pedidos gerados de DELJIT e de DELFOR. Na alteração de pedido existente (seção 6.9), só a quantidade do item (`C6_QTDVEN`) muda: preço, TES, data de entrega e os demais campos ficam como estão.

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
| Tipo EDI (`C5_ZTPARQ`) | Integração | DELFOR ou DELJIT: tipo do arquivo que gerou o pedido. Não muda quando outro arquivo altera o pedido |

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
| 5 | Tipo de release | 021 | `1` = DELFOR, `2` = DELJIT, `3` = Atraso. `1` e `2` geram pedido; `3` é desconsiderado. Gravado no campo **Tipo Arquivo** da ZZ0 |
| 6 | Código do cliente (COMCODE) | 022-035 | Identifica o cliente (ex.: `MZ7`), agrupa os pedidos e localiza o pedido a alterar |
| 11 | Pedido | 076-087 | Agrupa os pedidos; vai para **Pedido EDI** e **Pedido do cliente**. Não é usado para localizar o pedido a alterar |
| 24 | Código do item do cliente | 224-253 | Localiza o produto na amarração Produto x Cliente; com o produto, localiza o pedido a alterar |
| 27 | Data da entrega | 285-292 | Data de entrega do item (AAAAMMDD); localiza o pedido a alterar |
| 29 | Quantidade da entrega | 295-311 | Quantidade do item (4 decimais); na alteração, substitui a quantidade do pedido |

As linhas têm entre 334 e 632 posições. Linhas vazias são ignoradas, e linha com menos de 334 posições é erro de layout. O layout completo está em `Docs/Layouts_Completo_Jun2026v1.pdf`, seção 5.1.

**DELFOR e DELJIT no mesmo layout.** O layout 5.1 atende às programações mensal e diária (códigos MGRNET PEM001S e PED001S), com as mesmas posições. O que distingue um arquivo do outro é o tipo de release (campo 5, posição 021), que os exemplos do PDF chamam de "Campo 21". Não há posição específica do DELFOR. Conferência no exemplo `GM PEM.txt` (DELFOR):

| Nº | Campo | Posições | Valor no `GM PEM.txt` |
|---|---|---|---|
| 5 | Tipo de release | 021 | `1` (DELFOR) |
| 6 | Código do cliente (COMCODE) | 022-035 | `MZ7` |
| 11 | Pedido | 076-087 | `4D5V0020` |
| 24 | Código do item do cliente | 224-253 | `26306724` |
| 27 | Data da entrega | 285-292 | `20261207`, `20270315`, `20270405`, `20270426` e `20270517`, uma linha por data |
| 29 | Quantidade da entrega | 295-311 | `00000000010400000` (1.040) nas cinco linhas |

O arquivo tem 5 linhas de 562 posições, até o campo 44. Em relação ao DELJIT de exemplo (`GM PED.txt`: 1 linha de 632 posições, pedido em branco e quantidade zero), o DELFOR traz o pedido do cliente, um horizonte de meses e pode ter data de entrega anterior à data do arquivo: a primeira entrega, 07/12/2026, é anterior à criação do arquivo, 11/12/2026. Pela premissa P-11, o item é gerado com essa data.

### 6.5 Status do arquivo

| Status | Legenda no monitor | Significado | Próxima ação |
|---|---|---|---|
| `P` — Pendente | Amarelo | Arquivo recebido, aguardando a Etapa 2 | Automática (próximo ciclo do Schedule) |
| `I` — Integrado | Verde | Todos os grupos do arquivo processados: pedidos gerados e alterados, ou nada a alterar | Nenhuma |
| `E` — Erro | Vermelho | Erro de layout, de cadastro ou Ordem de Produção que impede a alteração, em algum grupo | Corrigir o cadastro ou resolver a OP e **Reprocessar** pelo monitor |
| `D` — Desconsiderado | Azul | Arquivo que, por regra, não gera pedido (atraso ou sem quantidade) | Nenhuma (não é reprocessável) |

### 6.6 Mensagens de processamento

| Mensagem (campo **Resultado**) | Status | Como tratar |
|---|---|---|
| Conteúdo base64 vazio ou inválido | E | Verificar o arquivo na MGRNET; importar manualmente, se necessário |
| Layout não reconhecido: linha `<n>` com `<x>` posições | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Layout não reconhecido: tipo de release `<x>` na linha `<n>` | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Inconsistência de layout na data de entrega | E | Verificar o arquivo com a MGRNET |
| Tipo de release `<x>` não configurado para gerar pedido (GK_MGRTPRL) | D | Nenhuma: arquivo de atraso (ou tipo retirado do parâmetro) |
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
| OP `<número>` vinculada ao pedido `<pedido>`/item `<item>` (produto `<produto>`, entrega `<data>`) impede a alteração da quantidade de `<atual>` para `<nova>` | E | O PCP ajusta ou exclui a OP; depois, **Reprocessar** (seção 6.9) |
| Mais de um pedido EDI com o produto `<produto>` e entrega `<data>`: `<pedido>`/`<item>`, ... | E | Ajustar o pedido manualmente, deixando um único pedido EDI para o produto e a data |
| Pedido `<pedido>`/item `<item>` já tem `<quantidade>` faturada(s), mais que a quantidade do arquivo (`<quantidade>`) | E | Ajustar o pedido manualmente |
| Texto de erro da rotina de Pedido de Venda (MATA410), na inclusão ou na alteração | E | Tratar conforme a mensagem (ex.: TES bloqueada, campo obrigatório sem valor, pedido aberto por outro usuário) |
| Falha na thread de geração do pedido em `<empresa>`/`<filial>` | E | Reprocessar; se persistir, verificar o log do servidor |
| Pedido do grupo `<cliente>`/`<pedido>` já gerado anteriormente | — | Informativa (reprocessamento) |
| Pedido já existente | — | Informativa: pedido gerado numa execução interrompida, agora registrado |
| Pedido `<número>` gerado em `<empresa>`/`<filial>` com `<n>` item(ns) | — | Informativa (sucesso) |
| Pedido `<pedido>` alterado em `<empresa>`/`<filial>`: item `<item>` (produto `<produto>`, entrega `<data>`) de `<atual>` para `<nova>` | — | Informativa (alteração; também no histórico do pedido) |
| `<n>` entrega(s) sem alteração: quantidade igual à do pedido | — | Informativa |
| Nenhum pedido gerado ou alterado: `<n>` entrega(s) com quantidade igual à do pedido | — | Informativa (por exemplo, arquivo reenviado) |

### 6.7 Reprocessamento e importação manual

- **Reprocessar:** disponível só para arquivos com status **Erro**. Depois da correção do cadastro, o usuário seleciona o arquivo no monitor e escolhe **Reprocessar**. Os pedidos já gerados não se repetem, e as alterações já feitas não são refeitas (a quantidade do pedido já é a do arquivo). Reprocessar um arquivo antigo depois de um mais recente já integrado volta as quantidades antigas: nesse caso, o monitor avisa antes da confirmação, e o usuário decide se continua (seção 6.8, Tela 3, item 5; seção 16).
- **Importar arquivo:** contingência e testes. O usuário escolhe um arquivo `.txt` no layout 5.1, que é copiado para o servidor e gravado na ZZ0 como **Pendente** (remetente "MANUAL", sem GUI). A Etapa 2 o processa no próximo ciclo.
- **Cópia de pedido:** ao copiar na MATA410 um pedido gerado pela integração, os campos **ID EDI MGR**, **GUI EDI MGR**, **Pedido EDI** e **Tipo EDI** ficam em branco no pedido novo, que não tem origem EDI e, por isso, não é alterado pela integração.

### 6.8 Monitor da integração — protótipo de tela

Rascunho em texto da tela do monitor (rotina `u_monitorMGR`, no menu do SIGAFAT), com todos os campos, as operações e os status dos arquivos. Ele será incluído na próxima revisão da MIT044. Os dados são ilustrativos. Botões, ícones e cores seguem o padrão do Protheus para esse tipo de tela (FWMBrowse e MVC). Como o texto não tem cor, a legenda aparece como `[AM]` amarelo, `[VD]` verde, `[VM]` vermelho e `[AZ]` azul.

**Tela 1 — Lista de arquivos (tela inicial)**

```text
+--------------------------------------------------------------------------------------------------+
| Monitor da Integração MGR                                                                        |
+--------------------------------------------------------------------------------------------------+
| [Visualizar] [Reprocessar] [Importar arquivo] [Outras Ações v]                                   |
| Pesquisar: [Filial + Status + Data Msg  v] [______________________] [>]           [Filtrar v]    |
+----+--------------+------------+----------+----------------+-------------+-----------+-----------+
|    |Status        |Tipo Arquivo|Data Msg  |Arquivo         |GUI          |Dt Inclusao|Hr Inclusao|
+----+--------------+------------+----------+----------------+-------------+-----------+-----------+
|[AZ]|Desconsiderado|DELJIT      |17/12/2026|GM PED.txt      |             |17/12/2026 |10:12:40   |
|[AZ]|Desconsiderado|Atraso      |17/12/2026|PED26398.TXT    |0000000100231|17/12/2026 |16:30:01   |
|[VM]|Erro          |            |16/12/2026|PED26390.TXT    |0000000100224|16/12/2026 |11:00:02   |
|[VM]|Erro          |DELJIT      |18/12/2026|PED26405.TXT    |0000000100238|18/12/2026 |14:15:02   |
|[VD]|Integrado     |DELFOR      |18/12/2026|PEM26402.TXT    |0000000100235|18/12/2026 |08:15:05   |
|[VD]|Integrado     |DELJIT      |19/12/2026|PED26411.TXT    |0000000100244|19/12/2026 |08:45:03   |
|[AM]|Pendente      |DELFOR      |19/12/2026|PEM26412.TXT    |0000000100245|19/12/2026 |09:00:04   |
+----+--------------+------------+----------+----------------+-------------+-----------+-----------+
```

- Colunas: cor do status (legenda), Status, Tipo Arquivo, Data Msg, Arquivo, GUI, Dt Inclusao e Hr Inclusao.
- A ordem da lista acompanha a chave escolhida em **Pesquisar**: Filial + ID, Filial + GUI ou Filial + Status + Data Msg. No exemplo, Filial + Status + Data Msg, que agrupa os arquivos por status.
- As linhas do exemplo mostram os casos possíveis: arquivo importado manualmente (GUI em branco), arquivo de atraso, arquivo com conteúdo inválido (Tipo Arquivo em branco), arquivo com erro de cadastro, DELFOR e DELJIT integrados e um DELFOR aguardando a Etapa 2.

**Legenda e filtros**

```text
 Legenda (duplo clique na coluna de cor)     Filtrar (filtros prontos por status)
+--------------------------------------+    +--------------------------------------+
| Legenda                              |    | Filtros                              |
+--------------------------------------+    +--------------------------------------+
|  [AM]  Pendente                      |    |  [ ] Pendente                        |
|  [VD]  Integrado                     |    |  [ ] Integrado                       |
|  [VM]  Erro                          |    |  [x] Erro                            |
|  [AZ]  Desconsiderado                |    |  [ ] Desconsiderado                  |
|                                      |    |  ----------------------------------  |
|                           [Fechar]   |    |  Criar filtro (qualquer campo)...    |
+--------------------------------------+    +--------------------------------------+
```

- O duplo clique na coluna de cor abre a janela **Legenda**.
- Cada status também vira um filtro pronto em **Filtrar**. Na rotina diária, o usuário marca **Erro** para ver só os arquivos que precisam de tratamento. Também é possível criar filtros por qualquer campo, por exemplo, Tipo Arquivo = DELFOR.

**Tela 2 — Visualizar**

Abre o arquivo posicionado, só para consulta. Os dados do arquivo ficam em quatro pastas, e a grade **Pedidos gerados** mostra os Pedidos de Venda gerados pelo arquivo (tabela ZZ1), um por cliente + pedido do cliente. As alterações de pedidos já existentes não aparecem na grade: ficam na pasta **Resultado** e no histórico de cada pedido (seções 6.9 e 6.10). A tela abre na pasta **Arquivo**:

```text
+--------------------------------------------------------------------------------------------------+
| Monitor da Integração MGR - Visualizar                                 [Outras Ações v] [Fechar] |
+--------------------------------------------------------------------------------------------------+
|  +---------+-----------+----------+--------+                                                     |
|  | Arquivo | Resultado | Conteúdo | Base64 |                                                     |
|  |         +-----------+----------+--------+-------------------------------------------------+   |
|  |  ID           [6f1d2c3a-8b4e-4f7a-9c2d-1e5b7a9c3d40]    Status       [Integrado     ]     |   |
|  |  Tipo Arquivo [DELFOR]                                  Data Msg     [18/12/2026]         |   |
|  |  Arquivo      [PEM26402.TXT                        ]    Empresa MGR  [0001]               |   |
|  |  GUI          [0000000100235]                           Remetente    [GM SAO CAETANO    ] |   |
|  |  Tamanho      [      2820]                              Assunto      [PROGRAMA MENSAL   ] |   |
|  |  Dt Inclusao  [18/12/2026]                              Hr Inclusao  [08:15:05]           |   |
|  |  Dt Process.  [18/12/2026]                              Hr Process.  [10:05:47]           |   |
|  +-------------------------------------------------------------------------------------------+   |
|                                                                                                  |
|  Pedidos gerados                                                                                 |
|  +--------------+------------+-----------+-----------+------+-----------+-----------+            |
|  |Cod.Cli EDI   |Pedido EDI  |Emp. Pedido|Fil. Pedido|Pedido|Dt Inclusao|Hr Inclusao|            |
|  +--------------+------------+-----------+-----------+------+-----------+-----------+            |
|  |MZ7           |4D5V0020    |01         |01         |000123|18/12/2026 |10:05:47   |            |
|  +--------------+------------+-----------+-----------+------+-----------+-----------+            |
+--------------------------------------------------------------------------------------------------+
```

Demais pastas do mesmo arquivo:

```text
+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  18/12/2026 08:30:12                                                                      |
|  Item cliente 26306724 sem amarração Produto x Cliente (SA7)                              |
|  18/12/2026 10:05:47                                                                      |
|  Pedido 000123 gerado em 01/01 com 5 item(ns)                                             |
+-------------------------------------------------------------------------------------------+

+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+-----------+          +--------+-------------------------------------------------+
| 020000202612111733491MZ7           4QX           2026120650        202612074D5V0020   ... |
| 020000202612111733491MZ7           4QX           2026120650        202612074D5V0020   ... |
| 020000202612111733491MZ7           4QX           2026120650        202612074D5V0020   ... |
| 020000202612111733491MZ7           4QX           2026120650        202612074D5V0020   ... |
| 020000202612111733491MZ7           4QX           2026120650        202612074D5V0020   ... |
| (início das 5 linhas de 562 posições, uma por data de entrega)                            |
+-------------------------------------------------------------------------------------------+

+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+-----------+----------+        +-------------------------------------------------+
| MDIwMDAwMjAyNjEyMTExNzMzNDkxTVo3ICAgICAgICAgICA0UVggICAgICAgICAgIDIwMjYxMjA2NTAgICAgI ... |
| (conteúdo original recebido da MGRNET; 3.760 caracteres no exemplo)                       |
+-------------------------------------------------------------------------------------------+
```

- **Resultado:** log de cada processamento, com data e hora, sem apagar os anteriores. No exemplo, o primeiro processamento parou por falta da amarração Produto x Cliente; depois da correção, o Reprocessar gerou o pedido.
- **Conteúdo:** o arquivo convertido para texto, como recebido (layout 5.1).
- **Base64:** o conteúdo original recebido da MGRNET, guardado para auditoria e suporte.

**Pasta Resultado — alteração de pedido e OP vinculada**

Exemplos de arquivos que encontram pedidos já gerados pela integração (seção 6.9). No primeiro, o DELJIT `PED26411.TXT` da lista alterou o item 02 do pedido 000119, gerou um pedido novo para a única data sem pedido e não mexeu nas outras três entregas, que vieram com a mesma quantidade. No segundo, o `PED26405.TXT` (status Erro) não foi gravado, porque uma OP vinculada ao item 01 do mesmo pedido impediu a alteração da quantidade:

```text
+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  19/12/2026 08:50:21                                                                      |
|  Pedido 000119 alterado em 01/01: item 02 (produto PRODUTO A, entrega 22/12/2026)         |
|  de 500 para 480                                                                          |
|  Pedido 000131 gerado em 01/01 com 1 item(ns)                                             |
|  3 entrega(s) sem alteração: quantidade igual à do pedido                                 |
+-------------------------------------------------------------------------------------------+

+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  18/12/2026 14:30:05                                                                      |
|  OP 00045601001 vinculada ao pedido 000119/item 01 (produto PRODUTO A, entrega            |
|  21/12/2026) impede a alteração da quantidade de 500 para 650                             |
+-------------------------------------------------------------------------------------------+
```

- A grade **Pedidos gerados** mostra só os pedidos novos (ZZ1). As alterações ficam na pasta **Resultado** e no histórico de cada pedido (seção 6.10).
- No segundo exemplo, nada do grupo foi gravado, nem as outras entregas: o grupo é gravado inteiro ou não é gravado. Depois que o PCP ajustar ou excluir a OP, o usuário reprocessa o arquivo.

**Tela 3 — Reprocessar**

Disponível só para arquivos com status **Erro**.

```text
1. Confirmação

+------------------------------------------------------------+
| Reprocessar                                                |
+------------------------------------------------------------+
| Confirma o reprocessamento do arquivo PED26405.TXT?        |
| Pedidos já gerados ou alterados não se repetem.            |
|                                               [Sim]  [Não] |
+------------------------------------------------------------+

2. Processamento

+------------------------------------------------------------+
| Aguarde                                                    |
+------------------------------------------------------------+
| Reprocessando o arquivo PED26405.TXT...                    |
+------------------------------------------------------------+

3. Resultado: status final do arquivo

+------------------------------------------------------------+
| Reprocessar                                                |
+------------------------------------------------------------+
| Arquivo PED26405.TXT reprocessado.                         |
| Status: Integrado.                                         |
|                                                       [OK] |
+------------------------------------------------------------+

   ou, se o erro continuar:

+------------------------------------------------------------+
| Reprocessar                                                |
+------------------------------------------------------------+
| Arquivo PED26405.TXT reprocessado.                         |
| Status: Erro. Veja a pasta Resultado em Visualizar.        |
|                                                       [OK] |
+------------------------------------------------------------+

4. Arquivo com status diferente de Erro

+------------------------------------------------------------+
| Não permitido                                              |
+------------------------------------------------------------+
| Somente registros com erro podem ser reprocessados         |
|                                                       [OK] |
+------------------------------------------------------------+

5. Antes da confirmação, se houver arquivo mais recente do mesmo remetente já integrado

+------------------------------------------------------------+
| Reprocessar                                                |
+------------------------------------------------------------+
| Existe arquivo mais recente do mesmo remetente já          |
| integrado: PED26411.TXT, de 19/12/2026. Reprocessar        |
| este arquivo pode voltar quantidades antigas nos           |
| pedidos. Confirma?                                         |
|                                               [Sim]  [Não] |
+------------------------------------------------------------+
```

- O aviso do item 5 não impede o reprocessamento: o usuário decide se continua. **Não** encerra sem reprocessar; **Sim** segue para a confirmação do item 1 (seção 16, arquivo antigo reprocessado).

**Tela 4 — Importar arquivo**

Para contingência e testes. Não depende do arquivo posicionado na lista.

```text
1. Seleção do arquivo, na máquina do usuário

+------------------------------------------------------------+
| Selecione o arquivo EDI 5.1                                |
+------------------------------------------------------------+
| Examinar:        [C:\EDI\                             v]   |
|   GM PED - teste 2 datas.txt                               |
|   GM PEM.txt                                               |
| Nome do arquivo: [GM PED - teste 2 datas.txt           ]   |
| Tipo:            [Arquivos texto (*.txt)              v]   |
|                                        [Abrir]  [Cancelar] |
+------------------------------------------------------------+

2. Confirmação

+------------------------------------------------------------+
| Importar arquivo                                           |
+------------------------------------------------------------+
| Arquivo GM PED - teste 2 datas.txt importado.              |
| ID: 1b4e28ba-2fa1-4d3b-a3f5-ef19b5a7633b                   |
| Status: Pendente. A Etapa 2 processa o arquivo no          |
| próximo ciclo (até 15 minutos).                            |
|                                                       [OK] |
+------------------------------------------------------------+

3. Falha: arquivo vazio ou erro na cópia ou na gravação

+------------------------------------------------------------+
| Importar arquivo                                           |
+------------------------------------------------------------+
| Não foi possível importar o arquivo: <motivo>.             |
| Nenhum registro foi gravado.                               |
|                                                       [OK] |
+------------------------------------------------------------+
```

**Operações**

| Operação | Onde | Disponível para | O que faz |
|---|---|---|---|
| Pesquisar | Barra da lista | Todos os arquivos | Localiza um arquivo pela chave escolhida (Filial + ID, Filial + GUI ou Filial + Status + Data Msg). A lista passa a seguir a ordem dessa chave |
| Filtrar | Barra da lista | Todos os arquivos | Filtros prontos por status (Pendente, Integrado, Erro e Desconsiderado) e filtros por qualquer campo |
| Legenda | Duplo clique na coluna de cor | Todos os arquivos | Mostra a cor de cada status |
| Visualizar | Botão | Todos os status | Mostra as pastas Arquivo, Resultado, Conteúdo e Base64 e a grade Pedidos gerados. As alterações de pedido aparecem na pasta Resultado. Só consulta |
| Reprocessar | Botão | Só status Erro | Avisa se já houver arquivo mais recente do mesmo remetente integrado, pede confirmação, reprocessa o arquivo e mostra o status final. Pedidos já gerados ou alterados não se repetem (seção 6.7). Nos demais status, mostra "Somente registros com erro podem ser reprocessados" |
| Importar arquivo | Botão | Não depende do arquivo posicionado | Seleciona um `.txt` no layout 5.1 (DELJIT ou DELFOR), copia para o servidor e grava como Pendente, com remetente MANUAL e sem GUI. Mostra o ID gravado. A Etapa 2 processa o arquivo no próximo ciclo |
| Outras Ações | Botão | — | Recursos-padrão do Protheus para a lista. A divisão entre botões e Outras Ações segue o padrão do FWMBrowse |

**Status e operações**

| Status | Cor | Visualizar | Reprocessar |
|---|---|---|---|
| `P` — Pendente | Amarelo | Sim | Não: a Etapa 2 processa no próximo ciclo |
| `I` — Integrado | Verde | Sim | Não |
| `E` — Erro | Vermelho | Sim | Sim, depois da correção do cadastro ou da OP |
| `D` — Desconsiderado | Azul | Sim | Não: por regra, o arquivo não gera pedido (atraso ou sem quantidade) |

O significado de cada status está na seção 6.5.

**Campos na tela**

| Tabela | Campo | Título | Lista | Visualizar |
|---|---|---|---|---|
| ZZ0 | ZZ0_STATUS | Status | Sim (texto e cor da legenda) | Pasta Arquivo |
| ZZ0 | ZZ0_TPARQ | Tipo Arquivo | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_DATA | Data Msg | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_ARQUIV | Arquivo | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_GUI | GUI | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_DATINC | Dt Inclusao | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_HRINC | Hr Inclusao | Sim | Pasta Arquivo |
| ZZ0 | ZZ0_ID | ID | — | Pasta Arquivo |
| ZZ0 | ZZ0_EMPMGR | Empresa MGR | — | Pasta Arquivo |
| ZZ0 | ZZ0_SENDER | Remetente | — | Pasta Arquivo |
| ZZ0 | ZZ0_TAMANH | Tamanho | — | Pasta Arquivo |
| ZZ0 | ZZ0_ASSUNT | Assunto | — | Pasta Arquivo |
| ZZ0 | ZZ0_DTPROC | Dt Process. | — | Pasta Arquivo |
| ZZ0 | ZZ0_HRPROC | Hr Process. | — | Pasta Arquivo |
| ZZ0 | ZZ0_RESULT | Resultado | — | Pasta Resultado |
| ZZ0 | ZZ0_TEXTO | Conteudo | — | Pasta Conteúdo |
| ZZ0 | ZZ0_BASE64 | Base64 | — | Pasta Base64 |
| ZZ1 | ZZ1_CODCLI | Cod.Cli EDI | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_PEDCLI | Pedido EDI | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_EMPPED | Emp. Pedido | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_FILPED | Fil. Pedido | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_PEDIDO | Pedido | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_DATINC | Dt Inclusao | — | Grade Pedidos gerados |
| ZZ1 | ZZ1_HRINC | Hr Inclusao | — | Grade Pedidos gerados |

Não aparecem na tela: `ZZ0_FILIAL` e `ZZ1_FILIAL`, em branco porque as tabelas são compartilhadas, e `ZZ1_IDZZ0`, que é o próprio ID do arquivo, já mostrado na pasta Arquivo. Todos os campos são só de consulta.

### 6.9 Alteração de pedido existente

Definição de 19/12/2026: o Pedido de Venda gerado pela integração pode ser alterado pelo arquivo seguinte, desde que não exista Ordem de Produção vinculada a ele. Como a programação é substitutiva (cada arquivo reapresenta o horizonte do item), a integração deixa de gerar um pedido novo para a entrega que já tem pedido.

**Quando o pedido é alterado**

Para cada linha do arquivo, na empresa/filial produtora, a integração procura item de Pedido de Venda com:

- o mesmo cliente;
- o mesmo produto (o da amarração Produto x Cliente);
- a mesma data de entrega (campo 27);
- pedido **gerado pela integração** (campo **ID EDI MGR** preenchido). Pedidos incluídos manualmente e cópias de pedido não são verificados nem alterados;
- pedido de outro arquivo: os pedidos gerados pelo próprio arquivo não são alterados por ele.

O pedido do cliente (campo 11) não entra na busca: um DELJIT altera o pedido gerado por um DELFOR para o mesmo item e data, e vice-versa. Qualquer diferença (outra data, por exemplo) gera pedido novo, seja qual for o arquivo: se o DELFOR trouxe uma necessidade em 15/03 e o DELJIT distribui a mesma necessidade em 12/03 e 19/03, as duas datas do DELJIT geram pedido novo, e o pedido de 15/03 do DELFOR continua como está — a Evog ajusta ou elimina esse pedido pelo processo normal (definição de 20/12/2026).

| Situação encontrada | O que a integração faz |
|---|---|
| Nenhum pedido da integração para o cliente, o produto e a data | A linha vai para o pedido novo do grupo |
| Pedido com a mesma quantidade | Nada; a entrega é contada como "sem alteração" |
| Pedido com quantidade diferente, sem OP vinculada ao item | Altera a quantidade do item para a do arquivo e registra a alteração no histórico (ZZ5) |
| Pedido com quantidade diferente e OP vinculada ao item | Erro do grupo, com o número da OP; nada do grupo é gravado |
| Mais de um pedido da integração para o cliente, o produto e a data | Erro do grupo, com os pedidos na mensagem; a Evog ajusta o pedido manualmente |
| Item com faturamento parcial e quantidade diferente, igual ou maior que a faturada | Altera a quantidade do item para a do arquivo, que é o total da entrega, incluído o já faturado (salvo OP vinculada) |
| Item com faturamento e quantidade do arquivo menor que a faturada | Erro do grupo, com a quantidade faturada; a Evog ajusta o pedido manualmente |
| Item totalmente faturado e quantidade diferente | Depende do parâmetro `MV_ALTPED`: com `N`, a MATA410 recusa a alteração, e o grupo vai para erro; a confirmar na homologação |
| Item eliminado por resíduo | Não é considerado; a linha vai para o pedido novo |

**Ordem de Produção vinculada**

A OP vinculada é a que tem o número e o item do pedido (`C2_PEDIDO` e `C2_ITEMPV`, premissa P-15), em qualquer situação, inclusive encerrada; OP excluída não conta. A verificação é feita no **pedido + item** que seria alterado (definição de 20/12/2026) e só quando a quantidade muda: a OP de outro item do mesmo pedido, ou de um item que veio com a mesma quantidade, não impede o processamento. Com OP, a mensagem no monitor informa a OP, o pedido, o item, o produto, a data e as quantidades. Depois que o PCP ajustar ou excluir a OP, o usuário reprocessa o arquivo pelo monitor.

**O que muda no pedido**

Só a quantidade do item (`C6_QTDVEN`): a quantidade do arquivo é o total da entrega e substitui a anterior, sem somar, inclusive no item já faturado em parte (P-16). Preço, TES, data de entrega, campos de origem (ID EDI MGR, GUI EDI MGR, Pedido EDI e Tipo EDI) e demais campos do pedido ficam como estão. Os valores que a MATA410 calcula pela quantidade, como o valor total do item, são recalculados pela própria rotina.

**Tudo ou nada por grupo**

As alterações e a inclusão do pedido novo de um grupo (cliente + pedido do cliente) são gravadas de uma vez. Se qualquer uma falhar (OP vinculada, cadastro, recusa da MATA410 ou pedido aberto por outro usuário), nenhuma fica gravada, e o arquivo fica com **Erro**. Os outros grupos do mesmo arquivo seguem normalmente.

**Exemplo**

O DELFOR `GM PEM.txt` gerou o pedido 000123 com cinco itens de 1.040 peças. Um DELFOR seguinte traz as mesmas cinco datas, com 980 em 15/03/2027 e 1.100 em 05/04/2027, e uma data nova, 07/06/2027, com 1.040:

| Entrega | Pedido 000123 | Arquivo novo | Resultado |
|---|---|---|---|
| 07/12/2026 | 1.040 | 1.040 | Sem alteração |
| 15/03/2027 | 1.040 | 980 | Item 02 alterado para 980 (variação -60) |
| 05/04/2027 | 1.040 | 1.100 | Item 03 alterado para 1.100 (variação +60) |
| 26/04/2027 | 1.040 | 1.040 | Sem alteração |
| 17/05/2027 | 1.040 | 1.040 | Sem alteração |
| 07/06/2027 | — | 1.040 | Pedido novo, com 1 item |

No monitor, o arquivo fica **Integrado**, e a pasta Resultado mostra as duas alterações, o pedido novo e "3 entrega(s) sem alteração". O histórico do pedido 000123 mostra as duas alterações (seção 6.10).

**Entregas que a integração não altera como as demais** (definição de 20/12/2026)

- **Dois pedidos da integração para a mesma entrega.** Exemplo: um arquivo trouxe os pedidos do cliente `PED-A` e `PED-B` com o mesmo item e a mesma data, 15/03, e gerou dois Pedidos de Venda. O arquivo seguinte, com 15/03, encontra os dois: o arquivo fica com **Erro**, com os dois pedidos na mensagem, e a Evog ajusta o pedido manualmente.
- **Entrega já faturada que volta com outra quantidade.** A quantidade do arquivo é sempre o total da entrega. Exemplo: o item 02, entrega 15/03, tem 1.040 peças, das quais 400 já faturadas; o arquivo novo traz 980 para 15/03 → o item passa a 980, com 580 a entregar, e o histórico registra a variação de -60. Se o arquivo trouxer 400, o item fica sem saldo a entregar. Se trouxer menos do que o faturado (por exemplo, 300), o pedido não pode ficar com essa quantidade: o arquivo fica com **Erro**, com a quantidade faturada na mensagem, e a Evog ajusta o pedido manualmente.
- **Entrega com saldo eliminado (resíduo).** Exemplo: o saldo do item 03, entrega 05/04, foi eliminado, e a GM manda 05/04 de novo com 500 peças → o item eliminado é ignorado, e a entrega gera um pedido novo com as 500 peças.

Item **totalmente** faturado que volta com outra quantidade: com o parâmetro `MV_ALTPED` = `N`, a própria MATA410 não aceita alterar o item, e o arquivo fica com **Erro**, com a mensagem da rotina. Esse comportamento será conferido na homologação, no ambiente da Evog.

### 6.10 Histórico de alterações do pedido — protótipo de tela

Rascunho em texto da consulta do histórico de alterações de um Pedido de Venda, aberta na rotina de Pedidos de Venda (MATA410). Ele será incluído na próxima revisão da MIT044, como o protótipo do monitor. A lista usa a classe-padrão `FWBrowse`, e as alterações vêm da tabela ZZ5 (seção 9.3). Os dados do exemplo seguem a tabela recebida da Evog em 19/12/2026, com a coluna Dt Entrega acrescentada.

**Acesso**

```text
 Pedidos de Venda (MATA410)
+------------------------------------------+
| Outras Ações                             |
+------------------------------------------+
|  (opções-padrão da rotina)               |
|  ...                                     |
|  Histórico de alterações                 |
+------------------------------------------+
```

- Opção **Histórico de alterações** em **Outras Ações** da MATA410, para o pedido posicionado na lista. A opção é incluída pelo ponto de entrada `MA410MNU` (seção 13).

**Tela 5 — Histórico de alterações**

```text
+--------------------------------------------------------------------------------------------------+
| Histórico de alterações do Pedido de Venda                                              [Fechar] |
+--------------------------------------------------------------------------------------------------+
|  Pedido       [000130]                                  Emissão      [18/12/2026]                |
|  Cliente      [000001/01 - GM SAO CAETANO              ]                                         |
|  Pedido EDI   [4D5V0020    ]                                                                     |
|                                                                                                  |
|  Histórico de alterações                                                                         |
+----------------+------------+----------+-------------+--------+-----------+----------------------+
|Data e Hora     |Item / SKU  |Dt Entrega|Qtd. Anterior|Variação|Saldo Final|Responsável           |
+----------------+------------+----------+-------------+--------+-----------+----------------------+
|19/12/2026 14:30|01/PRODUTO A|15/03/2027|           50|      -2|         48|Processamento via EDI |
|19/12/2026 10:15|02/PRODUTO B|15/03/2027|           51|      -1|         50|João                  |
|18/12/2026 16:00|03/PRODUTO C|05/04/2027|           31|     +20|         51|Processamento via EDI |
+----------------+------------+----------+-------------+--------+-----------+----------------------+
```

- **Cabeçalho:** número, emissão, cliente/loja com o nome e pedido do cliente (Pedido EDI) do pedido posicionado. Só consulta.
- **Lista:** uma linha por item alterado, da alteração mais recente para a mais antiga.
- **Data e Hora:** quando a alteração foi gravada.
- **Item / SKU:** item do pedido e código do produto.
- **Dt Entrega:** data de entrega do item. Coluna acrescentada à tabela recebida, porque o pedido gerado pela integração tem o mesmo produto em vários itens, um por data.
- **Qtd. Anterior**, **Variação** e **Saldo Final:** quantidade do item antes da alteração, diferença (com sinal: `-2` diminuiu, `+20` aumentou) e quantidade depois da alteração. O Saldo Final é a nova quantidade do item no pedido, e não o saldo a faturar.
- **Responsável:** "Processamento via EDI" quando a alteração vem do Schedule; "Processamento via EDI (`<usuário>`)" quando vem do Reprocessar do monitor, com o usuário que reprocessou; o nome do usuário quando a alteração é manual, feita na MATA410.
- A segunda linha do exemplo, com responsável "João", é uma alteração manual: o usuário mudou a quantidade do item na MATA410 (definição de 20/12/2026). Na tabela recebida, essa linha veio sem a quantidade anterior; o protótipo usa 51.

**Alterações manuais**

Quando um usuário altera, na MATA410, a quantidade de um item de pedido gerado pela integração, a alteração também entra no histórico, com o nome do usuário em Responsável. Regras:

- Só a **quantidade** de itens que já existiam no pedido. Item incluído ou excluído na alteração e mudança de outros campos (preço, data de entrega etc.) não entram no histórico.
- Só pedidos gerados pela integração (campo ID EDI MGR preenchido). Pedidos incluídos manualmente e cópias não têm histórico.
- A alteração é registrada depois que o pedido é gravado. Alteração cancelada pelo usuário não é registrada.
- A alteração feita pela própria integração aparece uma vez só, com o responsável "Processamento via EDI".
- Botão **Fechar**. A tela não altera nada.

**Pedido sem histórico**

```text
+------------------------------------------------------------+
| Histórico de alterações                                    |
+------------------------------------------------------------+
| O pedido 000140 não foi gerado pela integração EDI e       |
| não tem histórico de alterações.                           |
|                                                       [OK] |
+------------------------------------------------------------+
```

- Pedido incluído manualmente ou copiado (campo ID EDI MGR em branco): o aviso acima, sem abrir a tela.
- Pedido gerado pela integração e ainda sem alteração: aviso "O pedido `<número>` não tem alterações registradas.", também sem abrir a tela.

**Campos na tela**

| Coluna da tela | Origem |
|---|---|
| Data e Hora | `ZZ5_DATA` e `ZZ5_HORA` (hora e minuto) |
| Item / SKU | `ZZ5_ITEM` e `ZZ5_PRODUT` |
| Dt Entrega | `ZZ5_ENTREG` |
| Qtd. Anterior | `ZZ5_QTDANT` |
| Variação | `ZZ5_VARIAC`, com sinal |
| Saldo Final | `ZZ5_QTDFIN` |
| Responsável | `ZZ5_RESPON` |
| Cabeçalho | `C5_NUM`, `C5_EMISSAO`, `C5_CLIENTE`/`C5_LOJACLI` com o nome do cliente (`A1_NOME`) e `C5_ZPEDIDO` |

Não aparecem na tela: `ZZ5_FILIAL`, `ZZ5_PEDIDO` (é o pedido posicionado), `ZZ5_USUARI`, `ZZ5_ORIGEM` e `ZZ5_IDZZ0` (o arquivo que fez a alteração), guardados para auditoria. Todos os campos são só de consulta.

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
     -> atraso (tipo fora do GK_MGRTPRL) ou sem quantidade? -sim-> Desconsiderado
     -> DELJIT ou DELFOR: agrupa por cliente + pedido do cliente
     -> para cada grupo: já tem pedido na ZZ1? -sim-> próximo grupo
        -> cliente na empresa central (Cod.Cli EDI) -> Emp/Fil Prod
        -> na empresa/filial produtora:
             cliente desbloqueado -> pedido já existe? -> produto (SA7)
             -> pedido EDI com o mesmo cliente, produto e data?
                  sim, quantidade diferente: OP vinculada? -sim-> erro do grupo
                                                           -não-> altera a quantidade + histórico (ZZ5)
                  não: preço (tabela do cliente) -> TES Inteligente -> pedido novo
             -> grava alterações e pedido novo de uma vez
        -> sucesso: registra o pedido novo na ZZ1 | erro: acumula a mensagem
  -> todos os grupos processados: Integrado | algum erro: Erro
```

**Papéis no processo**

| Quem | O que faz | Quando |
|---|---|---|
| Sistema (Schedule) | Recebe os arquivos, gera e altera os pedidos | A cada 15 minutos |
| Usuário responsável pelo EDI | Acompanha o monitor; trata os arquivos com erro e reprocessa | Diariamente |
| Cadastro / comercial | Mantém clientes (Cod.Cli EDI, Emp/Fil Prod, condição, tabela), amarrações Produto x Cliente e tabelas de preço | Antes da entrada em produção e a cada cliente ou item novo |
| Fiscal | Define o tipo de operação e mantém as regras de TES Inteligente das filiais | Antes da entrada em produção e quando as regras mudarem |
| PCP | Ajusta ou exclui a Ordem de Produção que impede a alteração de um pedido | Quando o monitor indicar OP vinculada |
| Comercial / faturamento | Libera e fatura os pedidos pelo processo normal | Conforme a rotina da Evog |
| TI / infraestrutura | Mantém o Schedule, a saída HTTPS para a MGRNET e os diretórios no servidor | Contínuo |

**Rotina diária do usuário**

1. Abrir o monitor e, em **Filtrar**, marcar o filtro **Erro** (vermelho). As telas estão na seção 6.8.
2. Ler o campo **Resultado** e corrigir o cadastro indicado (tabela da seção 6.6). Se a mensagem for de OP vinculada, acionar o PCP para ajustar ou excluir a OP.
3. Selecionar o arquivo e escolher **Reprocessar**.
4. Conferir que o status passou para **Integrado** e, em **Visualizar**, os pedidos gerados e, na pasta **Resultado**, os pedidos alterados. O histórico de cada pedido fica na MATA410 (seção 6.10).

## 8. Tabelas customizadas

| Tabela | Descrição | Compartilhamento | Conteúdo |
|---|---|---|---|
| **ZZ0** | Arquivos EDI MGRNET | Compartilhada (filiais `01` e `02` da empresa `01`) | Um registro por arquivo recebido: dados da MGRNET, conteúdo original e em texto, tipo do arquivo, status e log de processamento |
| **ZZ1** | Pedidos gerados EDI MGR | Compartilhada (como a ZZ0) | Um registro por Pedido de Venda gerado: arquivo de origem, cliente e pedido do EDI, empresa, filial e número do pedido |
| **ZZ5** | Historico alteracao PV EDI | Mesmo modo de compartilhamento da SC5 de cada empresa; criada nas empresas `01` e `02` | Um registro por item de pedido alterado pela integração: pedido, item, produto, data de entrega, data e hora, quantidade anterior, variação, quantidade final, responsável e arquivo de origem |

**Índices**

| Tabela | Ordem | Chave | Descrição |
|---|---|---|---|
| ZZ0 | 1 | `ZZ0_FILIAL+ZZ0_ID` | Filial + ID |
| ZZ0 | 2 | `ZZ0_FILIAL+ZZ0_GUI` | Filial + GUI |
| ZZ0 | 3 | `ZZ0_FILIAL+ZZ0_STATUS+DTOS(ZZ0_DATA)` | Filial + Status + Data Msg |
| ZZ1 | 1 | `ZZ1_FILIAL+ZZ1_IDZZ0+ZZ1_CODCLI+ZZ1_PEDCLI` | Filial + ID Arquivo + Cliente + Pedido EDI |
| ZZ1 | 2 | `ZZ1_FILIAL+ZZ1_EMPPED+ZZ1_FILPED+ZZ1_PEDIDO` | Filial + Empresa + Filial + Pedido |
| ZZ5 | 1 | `ZZ5_FILIAL+ZZ5_PEDIDO+ZZ5_ITEM+DTOS(ZZ5_DATA)+ZZ5_HORA` | Filial + Pedido + Item + Data + Hora |
| ZZ5 | 2 | `ZZ5_FILIAL+ZZ5_IDZZ0` | Filial + ID Arquivo |

As três tabelas são alimentadas só pela integração: no monitor e no histórico do pedido, todos os campos são apenas para visualização. A ZZ0 e a ZZ1 ficam na empresa central; a ZZ5 fica na empresa do pedido, com o mesmo modo de compartilhamento da SC5, para acompanhar a filial do pedido.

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

### 9.3 Tabela ZZ5 — Histórico de alterações do Pedido de Venda

| Campo | Tipo | Tam. | Título | Descrição |
|---|---|---|---|---|
| ZZ5_FILIAL | Caractere | Filial | Filial | Filial do pedido (mesmo modo de compartilhamento da SC5) |
| ZZ5_PEDIDO | Caractere | 6 | Pedido | Número do Pedido de Venda alterado |
| ZZ5_ITEM | Caractere | 2 | Item | Item do pedido |
| ZZ5_PRODUT | Caractere | Produto | Produto | Código do produto |
| ZZ5_ENTREG | Data | 8 | Dt Entrega | Data de entrega do item |
| ZZ5_DATA | Data | 8 | Data | Data da alteração |
| ZZ5_HORA | Caractere | 8 | Hora | Hora da alteração |
| ZZ5_QTDANT | Numérico | Como a quantidade do pedido | Qtd Anterior | Quantidade do item antes da alteração |
| ZZ5_VARIAC | Numérico | Como a quantidade do pedido | Variacao | Diferença entre a quantidade final e a anterior (negativa quando diminui) |
| ZZ5_QTDFIN | Numérico | Como a quantidade do pedido | Saldo Final | Quantidade do item depois da alteração |
| ZZ5_RESPON | Caractere | 50 | Responsavel | "Processamento via EDI", "Processamento via EDI (`<usuário>`)" ou, na alteração manual, o nome do usuário |
| ZZ5_USUARI | Caractere | 6 | Cod.Usuario | Código do usuário que reprocessou ou que alterou o pedido manualmente (vazio no Schedule) |
| ZZ5_ORIGEM | Caractere | 1 | Origem | `1`=Schedule EDI; `2`=Monitor EDI; `3`=Manual (alteração feita na MATA410) |
| ZZ5_IDZZ0 | Caractere | 36 | ID Arquivo | ID do arquivo que fez a alteração (ZZ0); vazio na alteração manual |

### 9.4 Campos em tabelas-padrão

| Tabela | Campo | Tipo | Tam. | Título | Descrição | Edição |
|---|---|---|---|---|---|---|
| SA1 — Clientes | A1_ZIDEDI | Caractere | 14 | Cod.Cli EDI | COMCODE do cliente no EDI MGR (ex.: `MZ7`). Identifica o cliente nos arquivos | Alterável |
| SA1 — Clientes | A1_ZFILPRD | Caractere | 4 | Emp/Fil Prod | Empresa + filial que gera o pedido do cliente: `0101`, `0102` ou `0201`. Validado contra as filiais existentes | Alterável |
| SC5 — Pedidos de Venda | C5_ZIDZZ0 | Caractere | 36 | ID EDI MGR | ID do arquivo de origem (ZZ0) | Somente leitura |
| SC5 — Pedidos de Venda | C5_ZGUI | Caractere | 13 | GUI EDI MGR | Identificador do arquivo na MGRNET | Somente leitura |
| SC5 — Pedidos de Venda | C5_ZPEDIDO | Caractere | 12 | Pedido EDI | Pedido do cliente no EDI (campo 11) | Somente leitura |
| SC5 — Pedidos de Venda | C5_ZTPARQ | Caractere | 1 | Tipo EDI | DELFOR ou DELJIT: tipo do arquivo que gerou o pedido. Não muda quando outro arquivo altera o pedido | Somente leitura |

Os campos da SA1 e da SC5 são criados nas empresas `01` e `02`. Os campos da SC5 são preenchidos só pela integração e ficam em branco na cópia de pedido.

## 10. Parâmetros customizados

| Parâmetro | Tipo | Conteúdo padrão | Descrição | Onde preencher |
|---|---|---|---|---|
| GK_MGRURL | Caractere | `https://api.mgrnet.com.br` | URL base da API MGRNET | Empresa central |
| GK_MGRUSR | Caractere | (vazio) | Usuário na plataforma MGRNET | Empresa central |
| GK_MGRPSW | Caractere | (vazio) | Senha na plataforma MGRNET | Empresa central |
| GK_MGRVER | Caractere | (vazio) | Identificação do cliente na API (`Client.<código>.1`) | Empresa central |
| GK_MGRTENT | Numérico | `3` | Número de tentativas por chamada à API | Empresa central |
| GK_MGRTPRL | Caractere | `1,2` | Tipos de release que geram pedido (1=DELFOR, 2=DELJIT, 3=Atraso). Padrão: DELFOR e DELJIT. Tirar o `1` volta a descartar o DELFOR, sem alterar fonte | Empresa central |
| GK_MGROPER | Caractere | (vazio) | Tipo de operação da TES Inteligente usado nos pedidos EDI | Cada filial produtora (`0101`, `0102`, `0201`) |
| GK_MGRLOG | Caractere | `\mgr\logs\` | Diretório no servidor para os logs de exceção | Empresa central |
| GK_MGRIMP | Caractere | `\mgr\import\` | Diretório no servidor para a importação manual | Empresa central |

Os parâmetros são criados nas empresas `01` e `02`. Usuário e senha da MGRNET ficam **somente** nos parâmetros: nunca aparecem em fontes, logs ou mensagens.

## 11. Menus customizados

| Rotina | Módulo | Descrição | Opções |
|---|---|---|---|
| `custom.evog.integracaoMGR.monitor.u_monitorMGR` — Monitor da Integração MGR | SIGAFAT | Browse dos arquivos recebidos (ZZ0), com legenda por status | **Visualizar** (arquivo e pedidos gerados), **Reprocessar** (só status Erro) e **Importar arquivo** (contingência) |
| MATA410 — Pedidos de Venda (rotina-padrão) | SIGAFAT | Nova opção em **Outras Ações**, incluída pelo ponto de entrada `MA410MNU` | **Histórico de alterações** do pedido posicionado (seção 6.10). Aparece para quem tem acesso à MATA410, sem cadastro de menu |

A lista também tem **Pesquisar**, **Filtrar** (com filtros prontos por status) e a janela **Legenda**, aberta com duplo clique na coluna de cor. Protótipo de tela, com todos os campos e operações: seção 6.8.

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
| `Update/UPDMGR01.prw` | Update de dicionário (`U_UPDMGR01`): cria as tabelas ZZ0, ZZ1 e ZZ5, os campos da SA1 e da SC5, os índices, os parâmetros e os helps. Executado uma vez em cada empresa (`01` e `02`), com acesso exclusivo |
| `custom.evog.integracaoMGR.apiMGR.tlpp` | Comunicação com a API MGRNET (`GetFileInfo`, `GetFile`, `SetDocRead`), com novas tentativas e sem registrar credenciais em log |
| `custom.evog.integracaoMGR.tabelaZZ0.tlpp` | Gravação e atualização das tabelas ZZ0 e ZZ1 (inclusão do arquivo, status, resultado e pedidos gerados) |
| `custom.evog.integracaoMGR.layout51.tlpp` | Leitura e validação do layout 5.1 |
| `custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` | Etapa 1 — recepção dos arquivos (Job: `u_jBuscaArquivosMGR`; Schedule: `u_sBuscaArquivosMGR`) |
| `custom.evog.integracaoMGR.processaPedidos.tlpp` | Etapa 2 — leitura, filtros, agrupamento e roteamento dos pedidos (Job: `u_jProcessaPedidos`; Schedule: `u_sProcessaPedidos`; reprocessamento: `u_processaPedidos`) |
| `custom.evog.integracaoMGR.geraPedido.tlpp` | Geração e alteração do Pedido de Venda na empresa/filial produtora: cliente, duplicidade, produto, busca do pedido a alterar e da OP vinculada, preço, TES, alteração e inclusão pela MATA410 e gravação do histórico (ZZ5), tudo de uma vez por grupo (`u_geraPedido`). Se o ambiente não aceitar o nome com namespace, ganha o atalho `U_MGRGERPV` |
| `custom.evog.integracaoMGR.monitor.tlpp` | Monitor da integração (`u_monitorMGR`, `u_reprocessar`, `u_importarArquivo`) |
| `custom.evog.integracaoMGR.tabelaZZ5.tlpp` | Gravação e leitura do histórico de alterações (tabela ZZ5) |
| `custom.evog.integracaoMGR.historicoPedido.tlpp` | Tela de histórico de alterações do pedido, com `FWBrowse` (`u_historicoPedido`). Se o menu não aceitar o nome com namespace, ganha o atalho `U_MGRHISPV` |
| `MT410CPY.tlpp` | Ponto de entrada da cópia de pedido (seção 13) |
| `MA410MNU.tlpp` | Ponto de entrada que inclui o Histórico de alterações em Outras Ações da MATA410 (seção 13) |
| `custom.evog.integracaoMGR.historicoManual.tlpp` | Registro das alterações manuais de quantidade no histórico (ZZ5): guarda as quantidades antes da gravação do pedido e compara depois |
| `M410AGRV.tlpp` | Ponto de entrada antes da gravação do pedido: guarda as quantidades anteriores (seção 13) |
| `M410STTS.tlpp` | Ponto de entrada depois da gravação do pedido: registra no histórico as quantidades alteradas manualmente (seção 13) |

Todos os fontes são TLPP (o update é AdvPL), gravados em cp1252.

## 13. Pontos de entrada

| Ponto de entrada | Rotina-padrão | Momento | O que faz |
|---|---|---|---|
| `MT410CPY` | MATA410 — Pedidos de Venda (opção **Copiar**) | Depois de carregar cabeçalho e itens do pedido copiado | Limpa **ID EDI MGR** (`C5_ZIDZZ0`), **GUI EDI MGR** (`C5_ZGUI`), **Pedido EDI** (`C5_ZPEDIDO`) e **Tipo EDI** (`C5_ZTPARQ`), para que o pedido novo não pareça ter origem EDI |
| `MA410MNU` | MATA410 — Pedidos de Venda | Na montagem do menu da rotina | Inclui a opção **Histórico de alterações** em Outras Ações (seção 6.10) |
| `M410AGRV` | MATA410 — Pedidos de Venda (opção **Alterar**) | Antes de gravar o pedido | Num pedido gerado pela integração, guarda a quantidade de cada item antes da alteração (seção 6.10, Alterações manuais) |
| `M410STTS` | MATA410 — Pedidos de Venda (opção **Alterar**) | Depois de gravar o pedido | Compara as quantidades e grava no histórico (ZZ5) cada item com quantidade alterada, com o nome do usuário e origem Manual |

Se já existir algum desses pontos de entrada no ambiente da Evog, a limpeza, a nova opção ou o registro do histórico é acrescentado ao fonte existente, sem mudar o que ele já faz. Nas alterações feitas pela própria integração, `M410AGRV` e `M410STTS` não registram nada, porque a integração já grava o histórico (sem linha em dobro).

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
- [ ] PCP orientado: a Ordem de Produção gerada a partir do pedido fica vinculada a ele (`C2_PEDIDO` e `C2_ITEMPV`) e impede a alteração da quantidade do item pela integração; o monitor indica a OP.

**Servidor e ambiente**

- [ ] Saída HTTPS do servidor de aplicação para `api.mgrnet.com.br` (porta 443).
- [ ] Diretórios `\mgr\logs\` e `\mgr\import\` criados no servidor.
- [ ] Schedules (ou jobs) das duas etapas ativos na empresa `01`, filial `01`.
- [ ] Update executado nas empresas `01` e `02` (tabelas ZZ0, ZZ1 e ZZ5, campos e parâmetros).
- [ ] Monitor incluído no menu do SIGAFAT do grupo de usuários do EDI.
- [ ] Opção **Histórico de alterações** visível em Outras Ações da MATA410 (ponto de entrada `MA410MNU` no ambiente).
- [ ] Acesso ao Configurador restrito, porque a senha da MGRNET fica no parâmetro `GK_MGRPSW`.

## 15. Segurança

- Usuário e senha da MGRNET ficam só nos parâmetros `GK_MGRUSR` e `GK_MGRPSW`. Nunca aparecem em fontes, no log do servidor, em arquivos de log, no campo **Resultado** nem em coleções de teste versionadas.
- O conteúdo dos arquivos não é escrito no log do servidor; só identificador, nome e tamanho.
- A senha fica em texto no parâmetro. Por isso, o acesso ao Configurador deve ser restrito.

## 16. Riscos e pontos de atenção

| Ponto | Descrição | Situação |
|---|---|---|
| Demanda acumulada | A programação de entregas é substitutiva: cada release reapresenta o horizonte do item. A entrega que volta com o mesmo cliente, produto e data altera o pedido gerado pela integração, sem acumular demanda (seção 6.9). Continuam: a entrega cancelada pela montadora, que só deixa de vir no arquivo; a entrega que vem em data diferente (por exemplo, a necessidade do DELFOR que o DELJIT distribui em outras datas), que gera pedido novo e mantém o anterior; e o item que não pode ser alterado (OP vinculada, mais de um pedido para a mesma entrega, quantidade menor que a faturada ou item totalmente faturado). Eliminar resíduos de pedidos anteriores fica fora do escopo | Reduzido pela alteração de pedidos. Datas diferentes: aceito em 20/12/2026 (a Evog ajusta os pedidos substituídos pelo processo normal). Itens que não podem ser alterados: definidos em 20/12/2026 (seção 6.9). Cancelamento de entregas a confirmar (seção 18) |
| Reenvio de arquivo | Se a MGRNET reenviar o mesmo programa com outro identificador, o arquivo encontra os pedidos com as mesmas quantidades e não gera nem altera nada | Mitigado pela alteração de pedidos; a MGRNET garante o envio único |
| Ordem de Produção vinculada | Quando muda a quantidade de um item com OP, o grupo inteiro (cliente + pedido do cliente) fica com erro e nada dele é gravado, inclusive as outras datas. Enquanto a OP não for ajustada, os arquivos seguintes do mesmo pedido também ficam com erro | Verificação no pedido + item (definido em 20/12/2026): a OP de uma entrega não bloqueia as outras quando elas não mudam; a mensagem indica a OP; reprocessamento depois do ajuste |
| Arquivo antigo reprocessado | Reprocessar um arquivo com erro depois que um mais recente já foi integrado volta as quantidades antigas, porque a quantidade do arquivo substitui a do pedido | Mitigado: o Reprocessar avisa quando há arquivo mais recente do mesmo remetente já integrado (seção 6.8, Tela 3); conferir o histórico do pedido |
| Histórico das alterações manuais | O registro da alteração manual depende de pontos de entrada da MATA410. Se o registro falhar depois de o pedido ser gravado, o pedido fica alterado e a linha do histórico não é gravada | Baixo: o pedido não é afetado; conferido na homologação |
| Pedido em uso | Se um usuário estiver alterando o pedido na MATA410, a integração pode não conseguir alterá-lo; o grupo fica com erro, sem gravação parcial | Reprocessar depois que o usuário sair do pedido |
| Unidade de medida | A quantidade é considerada na unidade do produto. Produto com unidade diferente da usada pelo cliente gera quantidade errada | Aceito: orientar o cadastro de produtos |
| TES Inteligente | Regra faltando = arquivo com erro; regra errada = pedido com TES errada, que a integração não detecta | Mitigado: regras definidas e validadas pelo fiscal |
| Cadastro divergente entre empresas | O cliente precisa ter o mesmo **Cod.Cli EDI** na empresa central e na produtora | Mitigado: lista de conferência (seção 14) |
| Pedido com muitos itens | Acima de 99 itens, a numeração do item passa a alfanumérica (`9A`, `9B`...) | Pouco provável no DELJIT; possível no DELFOR (horizonte de meses, um item por data). Testado na homologação |
| Tempo de processamento | Cada pedido abre um processo na empresa produtora, o que leva alguns segundos | Aceitável para o volume de DELJIT e DELFOR |

## 17. Cenários de homologação

Os cenários completos (TEST-001 a TEST-051) estão na seção 6 do plano de implementação. Os principais, do ponto de vista funcional:

| Cenário | Resultado esperado |
|---|---|
| Arquivo DELJIT com duas datas de entrega para o mesmo item | Um pedido com dois itens, datas e quantidades do arquivo, Tipo EDI DELJIT; arquivo **Integrado**; pedido sem liberação |
| Arquivo com dois pedidos do cliente | Dois Pedidos de Venda, um por pedido do cliente |
| Arquivo DELFOR (como o `GM PEM.txt` de exemplo) | Um pedido com cinco itens, um por data de entrega (de 07/12/2026 a 17/05/2027), 1.040 peças cada, pedido do cliente `4D5V0020` e Tipo EDI DELFOR; arquivo **Integrado**, tipo DELFOR; pedido sem liberação |
| Arquivo de atraso | Arquivo **Desconsiderado**, tipo Atraso, sem pedido |
| Parâmetro `GK_MGRTPRL` sem o `1` e arquivo DELFOR | Arquivo **Desconsiderado**, sem pedido: o DELFOR pode ser desligado sem alterar fonte |
| DELFOR com mais de 99 linhas no mesmo pedido do cliente | Um pedido com todos os itens, com numeração alfanumérica depois do 99 |
| Arquivo DELJIT sem quantidade (como o `GM PED.txt` de exemplo) | Arquivo **Desconsiderado**, sem pedido |
| Cliente sem **Cod.Cli EDI**, item sem amarração, produto sem preço, sem regra de TES Inteligente | Arquivo com **Erro** e a mensagem correspondente; nenhum pedido do grupo |
| Correção do cadastro e **Reprocessar** | Só os pedidos que faltavam são gerados; arquivo **Integrado** |
| Cliente com **Emp/Fil Prod** `0201` e `0102` | Pedido gerado na empresa/filial informada; o registro na ZZ1 mostra empresa, filial e número |
| Cliente bloqueado na empresa central e ativo na produtora | Pedido gerado |
| Cliente bloqueado na empresa produtora | Arquivo com **Erro** ("bloqueado em ...") |
| Mesmo arquivo importado duas vezes | O segundo não gera pedido nem altera, porque as quantidades são iguais às dos pedidos; arquivo **Integrado**, com "Nenhum pedido gerado ou alterado" |
| Falha de download ou de gravação | Arquivo não é marcado como recebido na MGRNET e é baixado no próximo ciclo |
| Cópia, na MATA410, de um pedido gerado pela integração | Pedido novo com os campos de origem EDI em branco, inclusive Tipo EDI |
| Monitor conferido contra o protótipo (seção 6.8) | Colunas, legenda, filtros por status, pastas da visualização, grade de pedidos e mensagens de Reprocessar e Importar arquivo conforme o protótipo |
| DELFOR seguinte com quantidades diferentes em duas datas e uma data nova (exemplo da seção 6.9) | Dois itens do pedido alterados, com o histórico gravado; um pedido novo para a data nova; as outras entregas sem alteração; arquivo **Integrado** |
| O mesmo arquivo, com OP vinculada a um dos itens alterados | Arquivo com **Erro** e a mensagem com a OP; nada do grupo gravado. Depois de ajustar a OP, o Reprocessar grava as alterações |
| OP vinculada a outro item do pedido, ou a um item que veio com a mesma quantidade | Sem erro: a verificação é no pedido + item, e o item com a mesma quantidade não é alterado |
| Item com 400 de 1.040 peças faturadas e arquivo com 980 para a mesma data | Item alterado para 980, com 580 a entregar, e histórico com variação de -60 |
| O mesmo item com arquivo de 300 peças | Arquivo com **Erro**, com a quantidade faturada (400) na mensagem; nada do grupo gravado |
| Item eliminado por resíduo e a mesma data de novo no arquivo | O item eliminado não é alterado; a entrega gera pedido novo |
| Dois pedidos da integração para o mesmo cliente, produto e data | Arquivo com **Erro**, com os dois pedidos na mensagem |
| Pedido incluído manualmente com o mesmo cliente, produto e data | O pedido manual não é alterado; a linha gera pedido novo |
| DELJIT com outra quantidade para uma data de um pedido do DELFOR e outra data sem par | O item do pedido do DELFOR é alterado e continua com Tipo EDI DELFOR; nenhum pedido novo para essa data; a data sem par gera pedido novo, com Tipo EDI DELJIT |
| Falha na inclusão do pedido novo depois das alterações do grupo | Nenhuma alteração fica gravada; arquivo com **Erro** |
| Histórico na MATA410 (seção 6.10) | Tela conforme o protótipo, com as alterações do pedido; aviso para pedido manual e para pedido sem alteração |
| Alteração manual da quantidade de um item de pedido da integração, na MATA410 | Linha nova no histórico, com o nome do usuário em Responsável; alteração cancelada ou feita em pedido manual não gera linha; alteração da integração aparece uma vez só |
| Reprocessar arquivo com erro quando já há arquivo mais recente do mesmo remetente integrado | Aviso com o nome e a data do arquivo mais recente antes da confirmação; **Não** cancela; **Sim** segue para a confirmação e reprocessa |
| Alteração de pedido de cliente com **Emp/Fil Prod** `0201` | Alteração e histórico gravados na empresa `02`; histórico consultado na MATA410 dessa empresa |
| Data de entrega anterior à data do processamento | Pedido gerado com a data do arquivo |
| Busca da senha da MGRNET nos logs do servidor | Nenhuma ocorrência |

## 18. Pendências

**Respondidas em 20/12/2026** (já incorporadas a esta versão):

- **PEND-028** — Sobreposição entre DELFOR e DELJIT: mesma data, mesmo produto e mesmo cliente em arquivos diferentes altera o pedido; qualquer diferença gera pedido novo, seja qual for o arquivo (seções 4 e 6.9).
- **PEND-029** — Tipo de programação no pedido: novo campo **Tipo EDI** (DELFOR ou DELJIT), somente leitura (seções 6.3 e 9.4).
- **PEND-032** — Alcance da verificação de OP: pedido + item (seção 6.9).
- **PEND-034** — Alteração manual no histórico: registrada, com o nome do usuário (seção 6.10).
- **PEND-035** — Reprocessamento de arquivo antigo: aviso antes da confirmação (seção 6.8, Tela 3).
- **PEND-033** — Entregas que a integração não altera como as demais: dois pedidos para a mesma entrega dão erro, e a Evog ajusta o pedido manualmente; na entrega já faturada, a quantidade do arquivo é o total da entrega (no exemplo, o pedido passa a 980); a entrega com resíduo eliminado gera pedido novo (seção 6.9).

**Definições de negócio em aberto.** As PEND-030 e PEND-031 vieram da análise do cancelamento de entregas na documentação da MGR e nos exemplos da Evog:

| Ref. | Pendência | Proposta |
|---|---|---|
| PEND-030 | **Cancelamento de entrega pela montadora.** O layout 5.1 não tem campo nem código de cancelamento. Segundo a planilha de detalhamento do layout 5.3 da MGR, a entrega cancelada simplesmente deixa de vir no arquivo seguinte, sem nenhuma indicação. Como a integração só altera as entregas que vêm no arquivo, o pedido da entrega cancelada continua em aberto no Protheus (seção 16). Falta a MGR confirmar que a regra vale também para o layout 5.1. | Manter a regra atual: a integração não identifica nem cancela entregas, e a Evog elimina o pedido da entrega cancelada pelo processo normal. Se a MGR informar que o layout 5.1 traz alguma indicação de cancelamento, avaliar o tratamento na geração dos pedidos |
| PEND-031 | **Linha com quantidade zero no DELJIT da GM.** O exemplo `GM PED.txt` traz uma única linha, de 11/12/2026, com quantidade zero. A documentação da MGR não diz se a linha zerada significa o cancelamento de uma entrega pedida antes ou só que não há demanda naquela data. Hoje a linha zerada é ignorada, e o arquivo que só tem linhas zeradas fica **Desconsiderado**. Com a alteração de pedidos, a linha zerada também poderia ser lida como alteração da quantidade do pedido para zero; hoje ela continua ignorada, e o pedido fica com a quantidade anterior. | Manter a regra atual (linha zerada ignorada). Se a MGR ou a Evog confirmarem que a linha zerada é cancelamento, alternativa a avaliar: registrar no **Resultado** do arquivo os itens e as datas zerados, para a Evog eliminar esses pedidos manualmente. O cancelamento automático continua fora do escopo |

**Ações da Evog**, previstas depois da aprovação desta documentação:

- Usuário, senha e identificação (`version`) da MGRNET.
- Teste da API com o formato real das respostas, de preferência com um DELJIT e um DELFOR.
- Liberação da saída HTTPS do servidor para a MGRNET.
- Conferência, no dicionário da Evog, de que os nomes de tabelas e campos acima estão livres.

A consulta à MGRNET sobre receber só DELJIT deixou de ser necessária: o DELFOR também gera pedido, e os arquivos de atraso são descartados pela própria integração.

## 19. Principais decisões registradas

O histórico completo (DEF-001 a DEF-048) está no plano de implementação, seção "Revisões".

| Tema | Decisão | Ref. |
|---|---|---|
| Fluxo geral | Verificar novos arquivos → baixar → marcar como recebido → processar → gerar Pedido de Venda | DEF-001, DEF-028 |
| Tipo de programação | DELJIT e DELFOR geram pedido, com as mesmas regras e as mesmas posições do layout; atraso é desconsiderado | DEF-039 (substitui a DEF-016), DEF-026 |
| Quantidade | Coluna Quantidade (campo 29); linha zerada é ignorada | DEF-003, DEF-017 |
| Novo arquivo | Altera a quantidade do pedido gerado pela integração com o mesmo cliente, produto e data, salvo OP vinculada, seja o arquivo DELFOR ou DELJIT; qualquer diferença (outra data, por exemplo) gera pedido novo; pedidos manuais não são alterados | DEF-041 (substitui a DEF-004), DEF-043, DEF-036 |
| Ordem de Produção | Verificada no pedido + item que seria alterado, só quando a quantidade muda | DEF-041, DEF-045 |
| Cliente | COMCODE no campo **Cod.Cli EDI**; um cliente/loja por COMCODE | DEF-007, DEF-011, DEF-037 |
| Filial produtora | Empresa + filial no campo **Emp/Fil Prod**; um cliente, uma filial | DEF-008, DEF-013, DEF-032 |
| Produto | Amarração Produto x Cliente (SA7); ano do modelo desconsiderado | DEF-010, DEF-012 |
| Vários pedidos ou clientes no arquivo | Um grupo por cliente + pedido do cliente; as linhas sem pedido a alterar formam um Pedido de Venda novo | DEF-014, DEF-020 |
| Regras comerciais | Tabela e condição do cliente, tipo Normal, moeda 1, sem SIGAEEC | DEF-019, DEF-031 |
| TES | TES Inteligente para todos os clientes, uma operação por filial, sem TES reserva | DEF-021, DEF-030 |
| Data e hora de entrega | Data do arquivo, sem ajuste; hora não gravada | DEF-005, DEF-023, DEF-027 |
| Liberação | Pedido incluído sem liberação | DEF-024, DEF-034 |
| Campos de origem no pedido | ID do arquivo, GUI, pedido do cliente e Tipo EDI (DELFOR ou DELJIT do arquivo que gerou o pedido), somente leitura e limpos na cópia | DEF-002, DEF-015, DEF-025, DEF-044 |
| Empresas | Importação num grupo por vez, na `01`/`01`; tabelas da integração compartilhadas | DEF-018, DEF-022, DEF-029 |
| Erros | Só no monitor; reprocessamento manual; Schedules a cada 15 minutos; 3 tentativas por chamada | DEF-033, DEF-038 |
| Reprocessar arquivo antigo | Aviso antes da confirmação quando já há arquivo mais recente do mesmo remetente integrado; o usuário decide | DEF-047 |
| Entregas que não são alteradas como as demais | Dois pedidos para a mesma entrega: erro e ajuste manual; entrega faturada: a quantidade do arquivo é o total da entrega; resíduo eliminado: pedido novo | DEF-048 |
| Cadastros | Cadastros corretos são requisito; demais campos do pedido seguem o cadastro | DEF-030, DEF-035 |
| Monitor | Protótipo de tela em texto, com campos, operações e status (seção 6.8), para a próxima revisão da MIT044 | DEF-040 |
| Histórico de alterações | Opção em Outras Ações da MATA410, com `FWBrowse` e a tabela ZZ5; protótipo de tela na seção 6.10, para a próxima revisão da MIT044. Inclui as alterações manuais de quantidade, com o nome do usuário | DEF-042, DEF-046 |

## 20. Glossário

| Termo | Significado |
|---|---|
| MGRNET | Plataforma de EDI pela qual a Evog troca arquivos com os clientes |
| EDI | Troca eletrônica de documentos entre empresas |
| DELJIT | Delivery Just In Time: programação **diária** e firme de entregas (tipo de release `2`). Gera pedido |
| DELFOR | Delivery Forecast: programação **planejada** de entregas, normalmente mensal (tipo de release `1`). Gera pedido, com as mesmas regras do DELJIT |
| Forecast | O mesmo que DELFOR |
| Atraso | Programação de itens em atraso (tipo de release `3`). Não gera pedido |
| Release | Cada nova versão da programação enviada pelo cliente |
| COMCODE | Código do emitente (cliente) na MGRNET, enviado no campo 6 do layout (ex.: `MZ7`) |
| GUI | Identificador único do arquivo na MGRNET |
| Layout 5.1 | Layout Simplificado de Programação de Entregas da MGRNET: PEM001S (mensal, DELFOR) e PED001S (diária, DELJIT), com as mesmas posições |
| Empresa/filial central | Empresa/filial onde rodam os agendamentos e ficam as tabelas da integração (`01`/`01`) |
| Empresa/filial produtora | Empresa/filial onde o pedido do cliente é gerado (`A1_ZFILPRD`) |
| TES Inteligente | Recurso do Protheus que define a TES pelas regras cadastradas (operação, cliente e produto) |
| Pedido EDI | Pedido de Venda gerado pela integração (campo **ID EDI MGR** preenchido). Só ele pode ser alterado pelos arquivos seguintes |
| OP | Ordem de Produção (tabela SC2). A OP vinculada a um item do pedido impede a alteração da quantidade desse item pela integração |
| Histórico de alterações | Registro de cada alteração de quantidade num pedido da integração, feita pela integração ou manualmente na MATA410 (tabela ZZ5), consultado na MATA410 |
| Tipo EDI | Campo do pedido que mostra se ele foi gerado por um DELFOR ou por um DELJIT |

## 21. Referências

- `Docs/feature-integracao-mgr-1.md` — plano de implementação (v1.10), com requisitos, tarefas, testes e histórico de decisões.
- `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf` — contrato das APIs da MGRNET.
- `Docs/Layouts_Completo_Jun2026v1.pdf` — layouts da MGRNET (seção 5.1).
- `Docs/Layouts_Jan2024v1 - 5.3 - Planilha - Detalhamento - DELJIT^MDELFOR LIQ.xlsx` — detalhamento do layout 5.3 enviado pela MGR, com a orientação sobre cancelamento de entregas (aba "Estrutura - Detalhes"; PEND-030).
- `Docs/GM PED.txt` e `Docs/GM PEM.txt` — exemplos reais do layout 5.1 (DELJIT e DELFOR).
- `Docs/PED26344 - 72671.pdf` — visualização de uma programação diária na MGRNET.
- `Docs/Fluxo.drawio` e `Docs/Fluxo.drawio.png` — fluxo geral da integração.

## Controle de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 15/12/2026 | Versão inicial, a partir do plano de implementação v1.6 |
| 1.1 | 19/12/2026 | DELFOR (Forecast) passa a gerar pedido, com as mesmas regras e posições do DELJIT (DEF-039); protótipo de tela do monitor (seção 6.8, DEF-040); novas pendências PEND-028 e PEND-029; pendências PEND-030 e PEND-031 sobre cancelamento de entregas. Base: plano v1.7 |
| 1.2 | 19/12/2026 | Alteração dos pedidos gerados pela integração com o mesmo cliente, produto e data, salvo Ordem de Produção vinculada (seção 6.9, DEF-041); histórico de alterações do pedido na MATA410, com `FWBrowse` e a tabela ZZ5 (protótipo na seção 6.10, DEF-042); pendências PEND-032 a PEND-035; PEND-028 reduzida às datas diferentes entre DELFOR e DELJIT. Base: plano v1.8 |
| 1.3 | 20/12/2026 | Respostas de 20/12/2026: mesma data, produto e cliente em arquivos diferentes altera o pedido, e qualquer diferença gera pedido novo (PEND-028, DEF-043); novo campo Tipo EDI no pedido (PEND-029, DEF-044); OP verificada no pedido + item (PEND-032, DEF-045); alterações manuais de quantidade no histórico, com os pontos de entrada `M410AGRV` e `M410STTS` (PEND-034, DEF-046); aviso no Reprocessar de arquivo antigo (PEND-035, DEF-047). PEND-033 reescrita com exemplos. Base: plano v1.9 |
| 1.4 | 20/12/2026 | Resposta da PEND-033 (DEF-048): dois pedidos da integração para a mesma entrega dão erro, e a Evog ajusta manualmente; na entrega já faturada, a quantidade do arquivo é o total da entrega (premissa P-16); entrega com resíduo eliminado gera pedido novo. Novos cenários de teste e mensagem de quantidade menor que a faturada. Base: plano v1.10 |

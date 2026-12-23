# Documentação Funcional — Integração MGRNET (EDI) x Protheus

**Cliente:** Evog
**Processo:** Recepção da programação de entregas (EDI) e geração e alteração automática de Pedidos de Venda
**Versão do documento:** 1.15 — 23/12/2026
**Base:** plano de implementação `Docs/feature-integracao-mgr-1.md`, versão 1.21
**Situação:** especificação revisada com as respostas de 22/12/2026 (confirmadas a "OP nova", as regras da OP em aberto e a ordem no PCP; aceita a PEND-038: os arquivos com informação ao PCP ficam marcados no monitor, com a coluna **Inf. PCP** e o filtro **Informação ao PCP**, até o PCP escolher a nova opção **Informação tratada**; confirmadas as regras de OP com mais de uma OP no item e de perda e as da entrega faturada; definido o parâmetro `MV_ALTPED` = `S`, com que a entrega faturada por completo que volta com quantidade maior é alterada; definida a entrega com quantidade zero como cancelamento, informado no monitor com o pedido, a OP e a quantidade produzida, com as regras confirmadas — seção 6.11; aceita a opção **Desfazer informação tratada**, com as regras confirmadas; mantida a regra da entrega que deixa de vir no arquivo), aguardando aprovação do cliente. Não há definição de negócio pendente; as ações da Evog estão na seção 18 (dados de acesso à MGRNET recebidos e validados em 23/12/2026). Os objetos descritos aqui ainda não foram desenvolvidos.

---

## 1. Descrição

A Evog recebe dos clientes (montadoras) a programação de entregas por EDI, pela plataforma **MGRNET**. Hoje esses arquivos são consultados na plataforma e os pedidos são digitados no Protheus.

Esta integração automatiza o processo em duas etapas, executadas pelo Schedule do Protheus:

1. **Recepção dos arquivos:** o Protheus consulta a MGRNET, baixa os arquivos novos, guarda cada um numa tabela própria (ZZ0) e confirma à MGRNET que o arquivo foi recebido.
2. **Geração dos pedidos:** o Protheus lê os arquivos recebidos, interpreta o **layout 5.1 (Simplificado de Programação de Entregas)** e, para as programações **diária (DELJIT)** e **mensal (DELFOR, também chamada Forecast)**, inclui os Pedidos de Venda (MATA410) na empresa/filial que produz para cada cliente. Se já existir pedido gerado pela integração com o mesmo cliente, produto e data de entrega, a integração altera a quantidade desse pedido, em vez de gerar outro, desde que não haja Ordem de Produção em aberto vinculada a ele. Se houver, o pedido não é alterado, e o monitor orienta o PCP a excluir a OP, ou a encerrá-la quando ela já tem produção, antes do reprocessamento. A entrega que vem com quantidade zero é entendida como cancelamento: a integração não altera o pedido e informa no monitor o pedido, a OP vinculada e a quantidade produzida.

Um monitor mostra cada arquivo recebido, o resultado do processamento e os pedidos gerados, e permite reprocessar os arquivos com erro. Na rotina de Pedidos de Venda (MATA410), a opção **Histórico de alterações** mostra as alterações de quantidade feitas em cada pedido, pela integração ou pelos usuários.

## 2. Objetivo

- Eliminar a digitação manual dos pedidos das programações diária (DELJIT) e mensal (DELFOR).
- Garantir que todo arquivo recebido fique registrado no Protheus, com o conteúdo original, antes de ser marcado como lido na MGRNET.
- Gerar o pedido na empresa/filial correta, com cliente, produto, preço, condição de pagamento e TES vindos dos cadastros do Protheus.
- Dar rastreabilidade entre o arquivo EDI e o Pedido de Venda: cada pedido guarda o arquivo de origem, o tipo do arquivo (DELFOR ou DELJIT) e o pedido do cliente.
- Concentrar o acompanhamento e o tratamento de erros num único monitor.
- Manter um único pedido por cliente, produto e data de entrega: a programação seguinte altera a quantidade do pedido gerado pela integração, em vez de gerar outro.
- Registrar cada alteração de quantidade e mostrá-la no próprio Pedido de Venda.
- Avisar no monitor as entregas canceladas pelo cliente (quantidade zero), com o pedido, a OP e a produção, para a Evog tratar o pedido e a OP.

## 3. Escopo

**Dentro do escopo**

- Consulta, download e confirmação de leitura dos arquivos na API de recepção da MGRNET (`GetFileInfo`, `GetFile` e `SetDocRead`).
- Interpretação do layout 5.1, versão `02`, para todos os clientes.
- Geração de Pedido de Venda a partir das programações **diária (DELJIT)** e **mensal (DELFOR)**, com as mesmas regras.
- Monitor com visualização, reprocessamento e importação manual de arquivo, e com a marcação dos arquivos que têm informação ao PCP: coluna **Inf. PCP**, filtro **Informação ao PCP** e opções **Informação tratada** e **Desfazer informação tratada** (protótipo de tela na seção 6.8).
- Alteração da quantidade dos pedidos gerados pela integração com o mesmo cliente, produto e data de entrega, salvo Ordem de Produção em aberto vinculada, caso em que o monitor mostra a OP a excluir ou encerrar, as quantidades e a ação do PCP (seção 6.9).
- Histórico de alterações do pedido, na MATA410, com as alterações feitas pela integração e as alterações manuais de quantidade nos pedidos da integração (protótipo de tela na seção 6.10).
- Identificação das entregas canceladas (quantidade zero) e informação, no monitor, do pedido, da OP vinculada e da quantidade produzida (seção 6.11).

**Fora do escopo**

- Envio de arquivos para a MGRNET (`UpLoadFile`: aviso de embarque, ASN/DESADV).
- Layouts 5.2, 5.3, 5.4 e 5.5.
- Geração de pedido a partir da programação de atraso (tipo de release `3`).
- Previsão de Vendas (SC4) a partir do DELFOR: o DELFOR gera Pedido de Venda, como o DELJIT.
- Alteração de pedidos incluídos manualmente ou copiados na MATA410.
- Abertura, exclusão e encerramento de Ordens de Produção: são feitos manualmente pelo PCP da Evog; a integração só consulta as OPs e orienta o PCP no monitor (definição de 21/12/2026).
- Eliminação ou cancelamento automático de pedidos cujas entregas deixam de vir no arquivo (regra mantida em 22/12/2026, seção 6.11) ou vêm com quantidade zero (a integração só informa, seção 6.11) e consolidação de pedidos.
- Liberação automática do pedido, gravação da hora de entrega e aviso de erro por e-mail.

## 4. Premissas

| Nº | Premissa |
|---|---|
| P-01 | O layout usado é o 5.1 (Simplificado de Programação de Entregas), igual para todos os clientes. |
| P-02 | As programações **diária (DELJIT)** e **mensal (DELFOR)** geram pedido, com as mesmas regras e as mesmas posições do layout. Arquivos de atraso são recebidos, registrados e descartados (status `D`). |
| P-03 | Antes de gerar pedido, a integração procura **pedido gerado via EDI** com o mesmo cliente, o mesmo produto e a mesma data de entrega. Se encontrar, altera a quantidade desse pedido (a quantidade do arquivo substitui a anterior), desde que não haja Ordem de Produção em aberto vinculada ao item; se não encontrar, gera pedido novo. Vale também entre DELFOR e DELJIT, em qualquer ordem: mesma data, mesmo produto e mesmo cliente altera; qualquer diferença (outra data, por exemplo) gera pedido novo, seja qual for o arquivo. Pedidos incluídos manualmente não são verificados nem alterados (seção 6.9). |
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
| P-15 | A Ordem de Produção gerada a partir do pedido guarda o número e o item do pedido (`C2_PEDIDO` e `C2_ITEMPV`). É por esses campos que a integração identifica a OP vinculada. A OP **em aberto** é a que não foi excluída nem encerrada; no Protheus, a OP é encerrada no apontamento de toda a produção ou pela opção de encerramento. A OP sem produção apontada pode ser excluída; a que já tem produção só pode ser encerrada. |
| P-16 | A quantidade de cada entrega no arquivo é o **total da entrega** naquela data, incluído o que já foi faturado, e não um acréscimo (definição de 20/12/2026). |
| P-17 | O parâmetro-padrão `MV_ALTPED` fica com `S` nas empresas/filiais produtoras: o Pedido de Venda já faturado pode ser alterado, pela integração e pelos usuários. Assim, a entrega faturada por completo que volta com quantidade maior altera o pedido (definição de 22/12/2026). |
| P-18 | A entrega com quantidade zero no arquivo é o **cancelamento** dessa entrega pelo cliente (definição de 22/12/2026). A integração não altera nem elimina o pedido: informa no monitor o pedido, a OP vinculada e a quantidade produzida, e a Evog trata o pedido e a OP pelo processo normal (seção 6.11). |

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
4. **Quantidade zero:** a linha com quantidade zero é o **cancelamento** da entrega (definição de 22/12/2026). Ela não gera nem altera pedido: segue com as demais linhas até a empresa/filial produtora só para a busca do pedido da entrega, e o resultado vai para o campo **Resultado** (seção 6.11). O arquivo só com linhas zeradas é processado como os demais e não fica mais **Desconsiderado**.

**b) Agrupamento**

5. As linhas são agrupadas por **cliente (COMCODE, campo 6) + pedido do cliente (campo 11)**. As linhas do grupo com quantidade que não alteram pedido existente (item d) formam **um Pedido de Venda novo**; as linhas zeradas (entregas canceladas) nunca entram no pedido novo, com um item por linha. Um arquivo pode gerar vários pedidos. O layout traz uma linha por data de entrega: no DELFOR, com horizonte de meses, o pedido pode ter muitos itens (seção 16).
6. Se o grupo já tiver pedido registrado na ZZ1 (reprocessamento), ele é pulado.

**c) Roteamento para a empresa/filial produtora**

7. Na empresa central, localiza o cliente pelo **Cod.Cli EDI** (`A1_ZIDEDI`) e lê a **Emp/Fil Prod** (`A1_ZFILPRD`). Nessa busca, o cadastro serve só de DE-PARA, e o bloqueio do cliente não é considerado.
8. Confere se a empresa/filial informada existe. Se não existir ou estiver em branco, o grupo fica com erro.

**d) Geração na empresa/filial produtora**

9. Na empresa/filial produtora, a integração:
   - localiza o cliente pelo mesmo **Cod.Cli EDI** e confere se ele **não está bloqueado** nessa empresa;
   - verifica se o pedido do grupo **já existe** (proteção contra duplicidade em caso de queda no meio do processo). Se existir, devolve esse pedido sem gerar outro;
   - para cada linha, encontra o **produto** pela amarração Produto x Cliente (SA7);
   - para cada linha, procura **item de pedido gerado via EDI** com o mesmo cliente, produto e data de entrega (seção 6.9): com a mesma quantidade, nada muda; com quantidade diferente, o item será alterado, desde que **não haja Ordem de Produção em aberto** vinculada a ele; com OP em aberto, o grupo fica com erro, e a mensagem informa a OP a excluir ou encerrar, as quantidades e a ação do PCP; com OP só encerrada, o item é alterado, e o Resultado recebe a ação do PCP como informação;
   - para cada linha com quantidade zero (entrega cancelada), procura o pedido da entrega e as OPs vinculadas, sem alterar nada, e prepara a informação ou a observação para o Resultado (seção 6.11);
   - para as linhas sem pedido a alterar, valida a condição de pagamento e a tabela de preço do cliente e o parâmetro de tipo de operação, e encontra o **preço** na tabela de preço do cliente e a **TES** pela TES Inteligente;
   - acumula todas as inconsistências do grupo. Se houver alguma, nada do grupo é gravado e o grupo fica com erro;
   - sem inconsistências, altera os pedidos existentes e inclui o **Pedido de Venda** novo pela rotina-padrão (MATA410), tudo de uma vez: se uma das gravações falhar, nenhuma fica gravada. Cada alteração é registrada no histórico do pedido (ZZ5).
10. Cada pedido gerado é registrado na **ZZ1** (empresa, filial e número do pedido). As alterações ficam no campo **Resultado** do arquivo e no histórico do pedido.

**e) Resultado do arquivo**

11. Todos os grupos processados (pedido gerado, pedido alterado, inclusive com informação ao PCP de OP encerrada, entrega cancelada informada ou nada a alterar): o arquivo fica **Integrado** (`I`). O arquivo com informação ao PCP, em qualquer status, também fica marcado no monitor (coluna **Inf. PCP** = Sim), para o PCP encontrá-lo pelo filtro **Informação ao PCP**, até marcar a informação como tratada (seção 6.8).
12. Algum grupo com erro, inclusive Ordem de Produção em aberto que impede a alteração: o arquivo fica com **Erro** (`E`). Os outros grupos continuam gravados. No reprocessamento, os grupos que ainda não têm pedido registrado são processados de novo, sem gerar nem alterar duas vezes.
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
| 29 | Quantidade da entrega | 295-311 | Quantidade do item (4 decimais); na alteração, substitui a quantidade do pedido; zero = entrega cancelada (seção 6.11) |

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
| `I` — Integrado | Verde | Todos os grupos do arquivo processados: pedidos gerados e alterados, entregas canceladas informadas, ou nada a alterar | Nenhuma |
| `E` — Erro | Vermelho | Erro de layout, de cadastro ou Ordem de Produção em aberto que impede a alteração, em algum grupo | Corrigir o cadastro, ou excluir ou encerrar a OP, e **Reprocessar** pelo monitor |
| `D` — Desconsiderado | Azul | Arquivo que, por regra, não gera pedido (atraso) | Nenhuma (não é reprocessável) |

A coluna **Inf. PCP** do monitor não é um status: marca com **Sim** o arquivo cujo processamento registrou informação ao PCP de OP já encerrada (seção 6.9) ou de entrega cancelada com pedido (seção 6.11), seja qual for o status. Próxima ação: o PCP segue a ação indicada no Resultado e escolhe **Informação tratada** no monitor, que troca a marcação por **Tratada**. Se a opção for usada por engano, **Desfazer informação tratada** volta o arquivo para **Sim**.

### 6.6 Mensagens de processamento

| Mensagem (campo **Resultado**) | Status | Como tratar |
|---|---|---|
| Conteúdo base64 vazio ou inválido | E | Verificar o arquivo na MGRNET; importar manualmente, se necessário |
| Layout não reconhecido: linha `<n>` com `<x>` posições | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Layout não reconhecido: tipo de release `<x>` na linha `<n>` | E | Arquivo fora do layout 5.1; verificar com a MGRNET |
| Inconsistência de layout na data de entrega | E | Verificar o arquivo com a MGRNET |
| Layout não reconhecido: arquivo sem linhas | E | Arquivo sem nenhuma linha de programação; verificar com a MGRNET |
| Tipo de release `<x>` não configurado para gerar pedido (GK_MGRTPRL) | D | Nenhuma: arquivo de atraso (ou tipo retirado do parâmetro) |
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
| Pedido `<pedido>`/item `<item>` (produto `<produto>`, entrega `<data>`) não alterado: OP em aberto. É necessário `<excluir ou encerrar>` a OP no PCP e reprocessar o arquivo. Em seguida, uma linha para cada informação: OP para exclusão ou OP para encerramento, Qtd. da OP, Qtd. no novo EDI, Qtd. produzida e Ação do PCP | E | O PCP exclui a OP sem produção ou encerra a OP que já tem produção; depois, **Reprocessar** (seção 6.9). A OP nova, quando a ação pedir, é aberta só depois do reprocessamento |
| Mais de um pedido EDI com o produto `<produto>` e entrega `<data>`: `<pedido>`/`<item>`, ... | E | Ajustar o pedido manualmente, deixando um único pedido EDI para o produto e a data |
| Pedido `<pedido>`/item `<item>` já tem `<quantidade>` faturada(s), mais que a quantidade do arquivo (`<quantidade>`) | E | Conferir a entrega com o cliente: o pedido não pode ficar com menos que o faturado, e o erro se repete enquanto os arquivos trouxerem essa quantidade (seção 16) |
| Texto de erro da rotina de Pedido de Venda (MATA410), na inclusão ou na alteração | E | Tratar conforme a mensagem (ex.: TES bloqueada, campo obrigatório sem valor, pedido aberto por outro usuário) |
| Falha na thread de geração do pedido em `<empresa>`/`<filial>` | E | Reprocessar; se persistir, verificar o log do servidor |
| Pedido do grupo `<cliente>`/`<pedido>` já gerado anteriormente | — | Informativa (reprocessamento) |
| Pedido já existente | — | Informativa: pedido gerado numa execução interrompida, agora registrado |
| Pedido `<número>` gerado em `<empresa>`/`<filial>` com `<n>` item(ns) | — | Informativa (sucesso) |
| Pedido `<pedido>` alterado em `<empresa>`/`<filial>`: item `<item>` (produto `<produto>`, entrega `<data>`) de `<atual>` para `<nova>` | — | Informativa (alteração; também no histórico do pedido) |
| Informação ao PCP: pedido `<pedido>`/item `<item>` (produto `<produto>`, entrega `<data>`) alterado com OP já encerrada. Em seguida, uma linha para cada informação: OP encerrada, Qtd. da OP, Qtd. no novo EDI, Qtd. produzida e Ação do PCP | — | Informativa: o pedido foi alterado; o PCP segue a ação indicada (seção 6.9). Não muda o status do arquivo, que fica marcado na coluna Inf. PCP até o PCP escolher Informação tratada |
| Informação ao PCP: entrega cancelada no arquivo (quantidade zero) para o pedido `<pedido>`/item `<item>` (produto `<produto>`, entrega `<data>`). O pedido não foi alterado. Em seguida, uma linha para cada informação: Qtd. do pedido, Qtd. faturada, OP em aberto, OP encerrada (ou OP vinculada: nenhuma), Qtd. da OP e Qtd. produzida | — | Informativa: o pedido não foi alterado. A Evog confere o cancelamento, elimina o saldo do pedido e, se houver OP em aberto, o PCP a exclui ou encerra; depois, **Informação tratada** (seção 6.11). Não muda o status do arquivo, que fica marcado na coluna Inf. PCP |
| Observação: entrega cancelada no arquivo (quantidade zero) sem pedido: produto `<produto>`, entrega `<data>`. Linha ignorada. | — | Informativa: nenhuma ação |
| Observação: entrega cancelada no arquivo (quantidade zero) para o pedido `<pedido>`/item `<item>` (produto `<produto>`, entrega `<data>`), já faturado por completo. Nada a cancelar. | — | Informativa: nenhuma ação |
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
+-----------------------------------------------------------------------------------------------------------+
| Monitor da Integração MGR                                                                                 |
+-----------------------------------------------------------------------------------------------------------+
| [Visualizar] [Reprocessar] [Importar arquivo] [Informação tratada] [Outras Ações v]                       |
| Pesquisar: [Filial + Status + Data Msg  v] [______________________] [>]                    [Filtrar v]    |
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|    |Status        |Inf. PCP|Tipo Arquivo|Data Msg  |Arquivo         |GUI          |Dt Inclusao|Hr Inclusao|
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|[AZ]|Desconsiderado|        |Atraso      |17/12/2026|PED26398.TXT    |0000000100231|17/12/2026 |16:30:01   |
|[VM]|Erro          |        |            |16/12/2026|PED26390.TXT    |0000000100224|16/12/2026 |11:00:02   |
|[VM]|Erro          |        |DELJIT      |18/12/2026|PED26405.TXT    |0000000100238|18/12/2026 |14:15:02   |
|[VD]|Integrado     |        |DELJIT      |17/12/2026|GM PED.txt      |             |17/12/2026 |10:12:40   |
|[VD]|Integrado     |        |DELFOR      |18/12/2026|PEM26402.TXT    |0000000100235|18/12/2026 |08:15:05   |
|[VD]|Integrado     |        |DELJIT      |19/12/2026|PED26411.TXT    |0000000100244|19/12/2026 |08:45:03   |
|[AM]|Pendente      |        |DELFOR      |19/12/2026|PEM26412.TXT    |0000000100245|19/12/2026 |09:00:04   |
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
```

- Colunas: cor do status (legenda), Status, Inf. PCP, Tipo Arquivo, Data Msg, Arquivo, GUI, Dt Inclusao e Hr Inclusao.
- **Inf. PCP** mostra **Sim** quando o processamento do arquivo registrou informação ao PCP de OP já encerrada (seção 6.9) ou de entrega cancelada com pedido (seção 6.11); passa a **Tratada** quando o PCP escolhe **Informação tratada** (Tela 5) e volta a **Sim** com **Desfazer informação tratada** (Tela 6); fica em branco nos demais arquivos. Nenhum arquivo do exemplo tem informação ao PCP; os arquivos com Sim aparecem no exemplo do filtro **Informação ao PCP**, logo abaixo.
- A ordem da lista acompanha a chave escolhida em **Pesquisar**: Filial + ID, Filial + GUI ou Filial + Status + Data Msg. No exemplo, Filial + Status + Data Msg, que agrupa os arquivos por status.
- As linhas do exemplo mostram os casos possíveis: arquivo de atraso, arquivo com conteúdo inválido (Tipo Arquivo em branco), arquivo com erro de cadastro, DELFOR e DELJIT integrados e um DELFOR aguardando a Etapa 2. Entre os integrados, o `GM PED.txt` foi importado manualmente (GUI em branco) e só tem uma entrega cancelada, sem pedido (seção 6.11).

**Legenda e filtros**

```text
 Legenda (duplo clique na coluna de cor)     Filtrar (filtros prontos)
+--------------------------------------+    +--------------------------------------+
| Legenda                              |    | Filtros                              |
+--------------------------------------+    +--------------------------------------+
|  [AM]  Pendente                      |    |  [ ] Pendente                        |
|  [VD]  Integrado                     |    |  [ ] Integrado                       |
|  [VM]  Erro                          |    |  [x] Erro                            |
|  [AZ]  Desconsiderado                |    |  [ ] Desconsiderado                  |
|                                      |    |  [ ] Informação ao PCP               |
|                                      |    |  ----------------------------------  |
|                           [Fechar]   |    |  Criar filtro (qualquer campo)...    |
+--------------------------------------+    +--------------------------------------+
```

- O duplo clique na coluna de cor abre a janela **Legenda**.
- Cada status também vira um filtro pronto em **Filtrar**. Na rotina diária, o usuário marca **Erro** para ver só os arquivos que precisam de tratamento. Também é possível criar filtros por qualquer campo, por exemplo, Tipo Arquivo = DELFOR.
- O filtro pronto **Informação ao PCP** mostra só os arquivos com **Sim** na coluna Inf. PCP, em qualquer status. Na rotina diária, o PCP marca esse filtro para ver as ações que deve seguir, como abrir uma OP nova ou tratar uma entrega cancelada (seção 7).

Lista com o filtro **Informação ao PCP** marcado. O `PED26415.TXT`, terceiro exemplo da pasta Resultado (Tela 2), chegou depois da lista acima e alterou um pedido cuja OP já estava encerrada: o arquivo está **Integrado** e marcado com **Sim**. O `PED26420.TXT`, que chegou em seguida, cancelou uma entrega que tem pedido e OP (pasta Resultado — entrega cancelada, na Tela 2): também está **Integrado** e marcado com **Sim**.

```text
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|    |Status        |Inf. PCP|Tipo Arquivo|Data Msg  |Arquivo         |GUI          |Dt Inclusao|Hr Inclusao|
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|[VD]|Integrado     |Sim     |DELJIT      |20/12/2026|PED26415.TXT    |0000000100248|20/12/2026 |08:30:02   |
|[VD]|Integrado     |Sim     |DELJIT      |21/12/2026|PED26420.TXT    |0000000100252|21/12/2026 |08:30:03   |
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
```

- Depois de seguir a ação, o PCP escolhe **Informação tratada** (Tela 5): a coluna Inf. PCP passa a **Tratada**, e o arquivo sai do filtro. Assim, o filtro mostra só as informações que ainda estão pendentes. Se a opção for usada por engano, **Desfazer informação tratada** (Tela 6) devolve o arquivo ao filtro.
- Um novo processamento não retira a marcação. Só os arquivos com **Erro** podem ser reprocessados; se o reprocessamento registrar informação nova, o arquivo é marcado de novo, mesmo que a informação anterior já tenha sido tratada.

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
|  |  Inf. PCP     [   ]                                                                       |   |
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

**Pasta Resultado — alteração de pedido e OP em aberto**

Exemplos de arquivos que encontram pedidos já gerados pela integração (seção 6.9). No primeiro, o DELJIT `PED26411.TXT` da lista alterou o item 02 do pedido 000119, gerou um pedido novo para a única data sem pedido e não mexeu nas outras três entregas, que vieram com a mesma quantidade. No segundo, o `PED26405.TXT` (status Erro) não foi gravado, porque o item 01 do mesmo pedido tem OP em aberto: como a OP já tem produção, o Resultado informa a OP a encerrar, a quantidade da OP, a do novo EDI, a já produzida e a ação do PCP, com os números da primeira linha do quadro da seção 6.9. No terceiro, o DELJIT `PED26415.TXT`, que chegou depois da lista da Tela 1, alterou o item 01 do pedido 000127, cuja OP já estava encerrada com as 1.000 peças produzidas: o arquivo ficou **Integrado**, e o Resultado registra a ação do PCP como informação:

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
|  Pedido 000119/item 01 (produto PRODUTO A, entrega 21/12/2026) não alterado: OP em        |
|  aberto. É necessário encerrar a OP no PCP e reprocessar o arquivo.                       |
|    OP para encerramento: 00045601001                                                      |
|    Qtd. da OP: 1.000                                                                      |
|    Qtd. no novo EDI: 800                                                                  |
|    Qtd. produzida: 300                                                                    |
|    Ação do PCP: Encerrar a OP e produzir mais 500 em OP nova                              |
+-------------------------------------------------------------------------------------------+

+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  20/12/2026 08:45:10                                                                      |
|  Pedido 000127 alterado em 01/01: item 01 (produto PRODUTO C, entrega 23/12/2026)         |
|  de 1.000 para 1.200                                                                      |
|  Informação ao PCP: pedido 000127/item 01 (produto PRODUTO C, entrega 23/12/2026)         |
|  alterado com OP já encerrada.                                                            |
|    OP encerrada: 00045801001                                                              |
|    Qtd. da OP: 1.000                                                                      |
|    Qtd. no novo EDI: 1.200                                                                |
|    Qtd. produzida: 1.000                                                                  |
|    Ação do PCP: Produzir mais 200 em OP nova                                              |
+-------------------------------------------------------------------------------------------+
```

- A grade **Pedidos gerados** mostra só os pedidos novos (ZZ1). As alterações ficam na pasta **Resultado** e no histórico de cada pedido (seção 6.10).
- No segundo exemplo, nada do grupo foi gravado, nem as outras entregas: o grupo é gravado inteiro ou não é gravado. Como a OP já tem 300 peças produzidas, o Protheus não permite excluí-la, e o monitor orienta encerrá-la. Depois do encerramento, o usuário reprocessa o arquivo, o pedido passa a 800, e o Resultado acrescenta, como informação, a ação que falta: produzir mais 500 em OP nova (seção 6.9).
- No terceiro exemplo, a informação ao PCP não muda o status: o arquivo continua **Integrado** e não aparece no filtro **Erro**. Ele fica marcado com **Sim** na coluna Inf. PCP e aparece no filtro **Informação ao PCP** (Tela 1), que o PCP confere na rotina diária (seção 7). Depois de abrir a OP nova de 200, o PCP escolhe **Informação tratada** (Tela 5).

**Pasta Resultado — entrega cancelada (quantidade zero)**

Exemplos de arquivos com entrega cancelada (seção 6.11). No primeiro, o `GM PED.txt` da lista só traz a entrega de 11/12/2026 com quantidade zero, e não há pedido da integração para ela: a linha é ignorada, com uma observação, e o arquivo fica **Integrado**, sem marcação. No segundo, o DELJIT `PED26420.TXT` traz quantidade zero para a entrega de 22/12/2026 do item 02 do pedido 000119, que o `PED26411.TXT` tinha alterado para 480; depois disso, o PCP abriu a OP 00045701001, de 480 peças, que já tem 150 produzidas. As outras quatro entregas do arquivo vieram com a mesma quantidade:

```text
+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  17/12/2026 10:15:03                                                                      |
|  Observação: entrega cancelada no arquivo (quantidade zero) sem pedido: produto           |
|  PRODUTO D, entrega 11/12/2026. Linha ignorada.                                           |
+-------------------------------------------------------------------------------------------+

+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  21/12/2026 08:45:12                                                                      |
|  Nenhum pedido gerado ou alterado: 4 entrega(s) com quantidade igual à do pedido          |
|  Informação ao PCP: entrega cancelada no arquivo (quantidade zero) para o pedido          |
|  000119/item 02 (produto PRODUTO A, entrega 22/12/2026). O pedido não foi alterado.       |
|    Qtd. do pedido: 480                                                                    |
|    Qtd. faturada: 0                                                                       |
|    OP em aberto: 00045701001                                                              |
|    Qtd. da OP: 480                                                                        |
|    Qtd. produzida: 150                                                                    |
+-------------------------------------------------------------------------------------------+
```

- No segundo exemplo, o pedido continua com 480 peças e a OP continua em aberto: a integração não altera o pedido nem mexe na OP, e a OP em aberto não deixa o arquivo com erro. O arquivo fica **Integrado**, com **Sim** na coluna Inf. PCP, e aparece no filtro **Informação ao PCP** (Tela 1).
- Depois de conferir o cancelamento, a Evog elimina o saldo do pedido, o PCP encerra a OP (que já tem produção) e escolhe **Informação tratada** (Tela 5). As 150 peças produzidas ficam em estoque.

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

**Tela 5 — Informação tratada**

Disponível só para arquivos com **Sim** na coluna Inf. PCP, em qualquer status. O PCP usa esta opção depois de seguir a ação indicada no Resultado (seção 6.9) ou de tratar a entrega cancelada (seção 6.11).

```text
1. Confirmação

+------------------------------------------------------------+
| Informação tratada                                         |
+------------------------------------------------------------+
| Confirma que a informação ao PCP do arquivo PED26415.TXT   |
| foi tratada? Último processamento: 20/12/2026 08:45:10.    |
| O arquivo sai do filtro Informação ao PCP.                 |
|                                               [Sim]  [Não] |
+------------------------------------------------------------+

2. Resultado

+------------------------------------------------------------+
| Informação tratada                                         |
+------------------------------------------------------------+
| Informação ao PCP do arquivo PED26415.TXT marcada como     |
| tratada.                                                   |
|                                                       [OK] |
+------------------------------------------------------------+

3. Arquivo sem informação ao PCP

+------------------------------------------------------------+
| Não permitido                                              |
+------------------------------------------------------------+
| Somente arquivos com informação ao PCP podem ser marcados  |
| como tratados                                              |
|                                                       [OK] |
+------------------------------------------------------------+

4. Arquivo processado de novo enquanto a confirmação estava aberta

+------------------------------------------------------------+
| Informação tratada                                         |
+------------------------------------------------------------+
| O arquivo foi processado de novo enquanto a confirmação    |
| estava aberta. Confira a pasta Resultado antes de marcar   |
| a informação como tratada.                                 |
|                                                       [OK] |
+------------------------------------------------------------+
```

Pasta **Resultado** do `PED26415.TXT` depois da opção:

```text
+---------+-----------+----------+--------+
| Arquivo | Resultado | Conteúdo | Base64 |
+---------+           +----------+--------+-------------------------------------------------+
|  20/12/2026 08:45:10                                                                      |
|  Pedido 000127 alterado em 01/01: item 01 (produto PRODUTO C, entrega 23/12/2026)         |
|  de 1.000 para 1.200                                                                      |
|  Informação ao PCP: pedido 000127/item 01 (produto PRODUTO C, entrega 23/12/2026)         |
|  alterado com OP já encerrada.                                                            |
|    OP encerrada: 00045801001                                                              |
|    Qtd. da OP: 1.000                                                                      |
|    Qtd. no novo EDI: 1.200                                                                |
|    Qtd. produzida: 1.000                                                                  |
|    Ação do PCP: Produzir mais 200 em OP nova                                              |
|  20/12/2026 14:02:33                                                                      |
|  Informação ao PCP tratada por Ana                                                        |
+-------------------------------------------------------------------------------------------+
```

Na lista sem filtro, o `PED26415.TXT` passa a mostrar **Tratada** na coluna Inf. PCP e sai do filtro **Informação ao PCP**:

```text
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|    |Status        |Inf. PCP|Tipo Arquivo|Data Msg  |Arquivo         |GUI          |Dt Inclusao|Hr Inclusao|
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
|[VD]|Integrado     |Tratada |DELJIT      |20/12/2026|PED26415.TXT    |0000000100248|20/12/2026 |08:30:02   |
+----+--------------+--------+------------+----------+----------------+-------------+-----------+-----------+
```

- A opção não muda o status do arquivo nem a data e a hora do último processamento. A informação continua no Resultado, para consulta em **Visualizar**.
- O item 4 só acontece com arquivo com **Erro** reprocessado por outro usuário enquanto a confirmação estava aberta: nada é gravado, e o PCP confere o Resultado antes de repetir a operação.
- Se a informação foi marcada como tratada por engano, **Desfazer informação tratada** (Tela 6) devolve o arquivo ao filtro.

**Tela 6 — Desfazer informação tratada**

Disponível só para arquivos com **Tratada** na coluna Inf. PCP, em qualquer status. Serve para corrigir a opção Informação tratada usada por engano, por exemplo, antes de o PCP abrir a OP nova. Fica em **Outras Ações** quando não cabe na barra de botões, conforme o padrão do FWMBrowse.

```text
1. Confirmação

+------------------------------------------------------------+
| Desfazer informação tratada                                |
+------------------------------------------------------------+
| Confirma desfazer a informação tratada do arquivo          |
| PED26415.TXT?                                              |
| O arquivo volta para o filtro Informação ao PCP.           |
|                                               [Sim]  [Não] |
+------------------------------------------------------------+

2. Resultado

+------------------------------------------------------------+
| Desfazer informação tratada                                |
+------------------------------------------------------------+
| Informação ao PCP do arquivo PED26415.TXT de volta ao      |
| filtro Informação ao PCP.                                  |
|                                                       [OK] |
+------------------------------------------------------------+

3. Arquivo sem informação tratada (Inf. PCP com Sim ou em branco)

+------------------------------------------------------------+
| Não permitido                                              |
+------------------------------------------------------------+
| Somente informações ao PCP já tratadas podem ser           |
| desfeitas                                                  |
|                                                       [OK] |
+------------------------------------------------------------+

4. Marcação alterada enquanto a confirmação estava aberta

+------------------------------------------------------------+
| Desfazer informação tratada                                |
+------------------------------------------------------------+
| A marcação do arquivo mudou enquanto a confirmação estava  |
| aberta. Confira a pasta Resultado.                         |
|                                                       [OK] |
+------------------------------------------------------------+
```

- Depois da opção, a coluna Inf. PCP volta a **Sim**, e o arquivo volta ao filtro **Informação ao PCP**. O status e a data e a hora do último processamento não mudam.
- No Resultado, depois da linha "Informação ao PCP tratada por Ana", fica registrado, com data e hora, "Informação tratada desfeita por `<usuário>`". Quando o PCP seguir a ação, escolhe **Informação tratada** de novo, e o Resultado registra mais uma linha.
- O item 4 acontece quando outro usuário desfez a marcação, ou um reprocessamento registrou informação nova, enquanto a confirmação estava aberta: nada é gravado.

**Operações**

| Operação | Onde | Disponível para | O que faz |
|---|---|---|---|
| Pesquisar | Barra da lista | Todos os arquivos | Localiza um arquivo pela chave escolhida (Filial + ID, Filial + GUI ou Filial + Status + Data Msg). A lista passa a seguir a ordem dessa chave |
| Filtrar | Barra da lista | Todos os arquivos | Filtros prontos por status (Pendente, Integrado, Erro e Desconsiderado), filtro pronto **Informação ao PCP** (arquivos com Sim na coluna Inf. PCP) e filtros por qualquer campo |
| Legenda | Duplo clique na coluna de cor | Todos os arquivos | Mostra a cor de cada status |
| Visualizar | Botão | Todos os status | Mostra as pastas Arquivo, Resultado, Conteúdo e Base64 e a grade Pedidos gerados. As alterações de pedido aparecem na pasta Resultado. Só consulta |
| Reprocessar | Botão | Só status Erro | Avisa se já houver arquivo mais recente do mesmo remetente integrado, pede confirmação, reprocessa o arquivo e mostra o status final. Pedidos já gerados ou alterados não se repetem (seção 6.7). Nos demais status, mostra "Somente registros com erro podem ser reprocessados" |
| Importar arquivo | Botão | Não depende do arquivo posicionado | Seleciona um `.txt` no layout 5.1 (DELJIT ou DELFOR), copia para o servidor e grava como Pendente, com remetente MANUAL e sem GUI. Mostra o ID gravado. A Etapa 2 processa o arquivo no próximo ciclo |
| Informação tratada | Botão | Só arquivos com Sim na coluna Inf. PCP, em qualquer status | Pede confirmação, com a data e a hora do último processamento, troca a marcação por Tratada e registra no Resultado quem tratou. O arquivo sai do filtro Informação ao PCP, e o status não muda. Nos demais arquivos, mostra "Somente arquivos com informação ao PCP podem ser marcados como tratados" |
| Desfazer informação tratada | Botão ou Outras Ações | Só arquivos com Tratada na coluna Inf. PCP, em qualquer status | Pede confirmação, volta a marcação para Sim e registra no Resultado quem desfez. O arquivo volta ao filtro Informação ao PCP, e o status não muda. Nos demais arquivos, mostra "Somente informações ao PCP já tratadas podem ser desfeitas" |
| Outras Ações | Botão | — | Recursos-padrão do Protheus para a lista. A divisão entre botões e Outras Ações segue o padrão do FWMBrowse |

**Status e operações**

| Status | Cor | Visualizar | Reprocessar |
|---|---|---|---|
| `P` — Pendente | Amarelo | Sim | Não: a Etapa 2 processa no próximo ciclo |
| `I` — Integrado | Verde | Sim | Não |
| `E` — Erro | Vermelho | Sim | Sim, depois da correção do cadastro ou da exclusão ou do encerramento da OP |
| `D` — Desconsiderado | Azul | Sim | Não: por regra, o arquivo não gera pedido (atraso) |

O significado de cada status está na seção 6.5.

**Campos na tela**

| Tabela | Campo | Título | Lista | Visualizar |
|---|---|---|---|---|
| ZZ0 | ZZ0_STATUS | Status | Sim (texto e cor da legenda) | Pasta Arquivo |
| ZZ0 | ZZ0_INFPCP | Inf. PCP | Sim (Sim, Tratada ou em branco) | Pasta Arquivo |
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

Definição de 19/12/2026: o Pedido de Venda gerado pela integração pode ser alterado pelo arquivo seguinte, desde que não exista Ordem de Produção em aberto vinculada a ele (definição de 21/12/2026). Como a programação é substitutiva (cada arquivo reapresenta o horizonte do item), a integração deixa de gerar um pedido novo para a entrega que já tem pedido.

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
| Pedido com quantidade diferente e só OP encerrada vinculada ao item | Altera a quantidade, como acima, e acrescenta ao Resultado, como informação, a OP encerrada, as quantidades e a ação do PCP |
| Pedido com quantidade diferente e OP em aberto vinculada ao item | Erro do grupo; nada do grupo é gravado, e o monitor mostra a OP a excluir ou encerrar, as quantidades e a ação do PCP |
| Mais de um pedido da integração para o cliente, o produto e a data | Erro do grupo, com os pedidos na mensagem; a Evog ajusta o pedido manualmente |
| Item com faturamento parcial e quantidade diferente, igual ou maior que a faturada | Altera a quantidade do item para a do arquivo, que é o total da entrega, incluído o já faturado (salvo OP em aberto) |
| Item com faturamento e quantidade do arquivo menor que a faturada | Erro do grupo, com a quantidade faturada; a Evog confere a entrega com o cliente |
| Item totalmente faturado e quantidade do arquivo maior que a faturada | Altera a quantidade do item para a do arquivo, e o item volta a ter saldo a entregar (parâmetro `MV_ALTPED` = `S`, premissa P-17), salvo OP em aberto |
| Item eliminado por resíduo | Não é considerado; a linha vai para o pedido novo |

**Ordem de Produção em aberto** (definições de 21/12/2026)

A OP vinculada é a que tem o número e o item do pedido (`C2_PEDIDO` e `C2_ITEMPV`, premissa P-15). Só a OP **em aberto** impede a alteração: OP excluída ou encerrada não conta. Até a definição de 21/12/2026, a OP encerrada também impedia. A verificação é feita no **pedido + item** que seria alterado (definição de 20/12/2026) e só quando a quantidade muda: a OP de outro item do mesmo pedido, ou de um item que veio com a mesma quantidade, não impede o processamento.

Com OP em aberto, nada do grupo é gravado: o pedido não é alterado, e o arquivo fica com **Erro**. A pasta **Resultado** do monitor traz o que o PCP precisa para fazer o procedimento manualmente (exemplo na seção 6.8). A OP sem produção é **excluída**. A OP que já tem produção, que o Protheus não permite excluir, é **encerrada**, e a OP encerrada libera o reprocessamento, como a excluída:

| Informação | Conteúdo |
|---|---|
| OP para exclusão | OP em aberto sem produção apontada |
| OP para encerramento | OP em aberto que já tem produção (ou perda) apontada |
| Qtd. da OP | Quantidade atual da OP gerada para o pedido, com as alterações feitas pelo PCP; na OP encerrada, a quantidade que ela produziu |
| Qtd. no novo EDI | Quantidade da entrega no arquivo novo |
| Qtd. produzida | Peças boas já produzidas; a perda apontada não conta; 0 quando nada foi produzido |
| Ação do PCP | Orientação conforme a quantidade nova e a produzida, pelo quadro abaixo |

**Ação do PCP.** Quadro recebido em 21/12/2026, com uma OP de 1.000 peças, e o texto que o monitor mostra, conforme as respostas de 21/12/2026 à PEND-036:

| OP original | Novo EDI | Produzido | Quadro recebido | Ação do PCP no monitor |
|---|---|---|---|---|
| 1.000 | 800 | 300 | Produzir mais 500 | Encerrar a OP e produzir mais 500 em OP nova |
| 1.000 | 800 | 800 | Encerrar a OP | Encerrar a OP |
| 1.000 | 800 | 900 | Encerrar e manter 100 em estoque | Encerrar e manter 100 em estoque |
| 1.000 | 800 | 1.000 | Manter 200 em estoque excedente | Manter 200 em estoque excedente |
| 1.000 | 1.200 | 600 | Produzir mais 600, sendo 200 em OP complementar | Encerrar a OP e produzir mais 600 em OP nova |
| 1.000 | 800 | 0 | (caso fora do quadro) | Produzir 800 (a OP, sem produção, é excluída) |

Regra geral, para quaisquer quantidades:

- **Nada produzido:** o PCP exclui a OP, e a ação é "Produzir" a quantidade nova, em OP nova.
- Produzido **menor** que a quantidade nova: "Encerrar a OP e produzir mais" a diferença, em OP nova (800 − 300 = 500; 1.200 − 600 = 600). A OP atual não continua, porque, em aberto, ela impede o reprocessamento.
- Produzido **igual** à quantidade nova: "Encerrar a OP".
- Produzido **maior** que a quantidade nova, com a OP ainda não concluída: "Encerrar e manter" a sobra em estoque (900 − 800 = 100).
- OP **concluída** (produzido igual ou maior que a quantidade da OP) e produzido maior que a quantidade nova: "Manter" a sobra em estoque excedente (1.000 − 800 = 200).

A perda apontada não conta como produzida, porque essas peças não vão para o cliente. Exemplo: OP de 1.000 com 280 peças boas e 20 de perda e arquivo de 800 → Qtd. produzida 280 e "Encerrar a OP e produzir mais 520 em OP nova" (definição de 22/12/2026).

Se o item do pedido tiver mais de uma OP (por exemplo, uma encerrada e outra em aberto), o monitor lista as OPs em aberto, separadas em exclusão e encerramento, e calcula a ação com os totais do item: a quantidade das OPs, em que a encerrada conta pelo que produziu, e o total produzido (definição de 22/12/2026). Exemplo: a OP de 1.000 foi encerrada com 300, o pedido passou a 800, e o PCP abriu a OP nova de 500, que já tem 200 produzidas; chega um arquivo com 900 → o monitor lista só a OP de 500, para encerramento, com Qtd. da OP 800 (300 da encerrada + 500), Qtd. produzida 500 (300 + 200) e "Encerrar a OP e produzir mais 400 em OP nova". Se a conta olhasse só a OP de 500, a ação mandaria produzir mais 700, e sobrariam 300 peças. Quando a OP em aberto não tem produção, mas uma OP já encerrada do item tem, a ação começa por "Excluir", e não por "Encerrar" (por exemplo, "Excluir a OP e produzir mais 600 em OP nova").

**Sequência no PCP.** (1) O PCP exclui ou encerra a OP indicada; (2) o usuário reprocessa o arquivo pelo monitor, e o pedido é alterado; (3) só depois, se a ação pedir, o PCP abre a OP nova. A OP nova vinculada ao pedido, aberta antes do reprocessamento, também está em aberto e impede a alteração de novo. A abertura, a exclusão e o encerramento de OPs são de responsabilidade do PCP da Evog e são feitos manualmente: a integração só consulta as OPs (definição de 21/12/2026).

**OP já encerrada** (definição de 21/12/2026). Quando a quantidade muda e o item só tem OP encerrada, o pedido é alterado, sem erro, e o Resultado acrescenta, como informação, a OP encerrada, as quantidades e a ação do PCP. Isso acontece quando toda a produção foi apontada antes de o arquivo chegar e também no reprocessamento, depois que o PCP encerra a OP. Exemplos:

| Situação | Ação do PCP (informação) |
|---|---|
| OP de 1.000 encerrada com as 1.000 peças produzidas; arquivo com 800 | Manter 200 em estoque excedente |
| A mesma OP; arquivo com 1.200 | Produzir mais 200 em OP nova |
| OP de 1.000 encerrada pelo PCP com 300 produzidas; o arquivo de 800 é reprocessado | Produzir mais 500 em OP nova |
| OP encerrada com a produção igual à quantidade do arquivo novo | Nenhuma: nada é registrado |

No reprocessamento do segundo exemplo da seção 6.8 (`PED26405.TXT`), depois que o PCP encerra a OP, o Resultado acrescenta, abaixo do erro anterior:

```text
Pedido 000119 alterado em 01/01: item 01 (produto PRODUTO A, entrega 21/12/2026) de 1.000 para 800
Informação ao PCP: pedido 000119/item 01 (produto PRODUTO A, entrega 21/12/2026) alterado com OP já encerrada.
  OP encerrada: 00045601001
  Qtd. da OP: 300
  Qtd. no novo EDI: 800
  Qtd. produzida: 300
  Ação do PCP: Produzir mais 500 em OP nova
```

A informação não muda o status: o arquivo fica **Integrado**. Para o PCP não depender do filtro **Erro**, o arquivo fica marcado com **Sim** na coluna **Inf. PCP** do monitor e aparece no filtro pronto **Informação ao PCP** (definição de 22/12/2026, seção 6.8). A marcação vale em qualquer status: um arquivo com **Erro** em um grupo também é marcado quando outro grupo do mesmo arquivo altera pedido com OP já encerrada. Depois de seguir a ação, o PCP escolhe **Informação tratada** no monitor: a coluna Inf. PCP passa a **Tratada**, e o arquivo sai do filtro. Um novo processamento não retira a marcação; se o reprocessamento de um arquivo com **Erro** registrar informação nova, o arquivo é marcado de novo (seção 6.8, Tela 5).

**O que muda no pedido**

Só a quantidade do item (`C6_QTDVEN`): a quantidade do arquivo é o total da entrega e substitui a anterior, sem somar, inclusive no item já faturado em parte (P-16). Preço, TES, data de entrega, campos de origem (ID EDI MGR, GUI EDI MGR, Pedido EDI e Tipo EDI) e demais campos do pedido ficam como estão. Os valores que a MATA410 calcula pela quantidade, como o valor total do item, são recalculados pela própria rotina.

**Tudo ou nada por grupo**

As alterações e a inclusão do pedido novo de um grupo (cliente + pedido do cliente) são gravadas de uma vez. Se qualquer uma falhar (OP em aberto, cadastro, recusa da MATA410 ou pedido aberto por outro usuário), nenhuma fica gravada, e o arquivo fica com **Erro**. Os outros grupos do mesmo arquivo seguem normalmente.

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
- **Entrega já faturada que volta com outra quantidade.** A quantidade do arquivo é sempre o total da entrega. Exemplo: o item 02, entrega 15/03, tem 1.040 peças, das quais 400 já faturadas; o arquivo novo traz 980 para 15/03 → o item passa a 980, com 580 a entregar, e o histórico registra a variação de -60. Se o arquivo trouxer 400, o item fica sem saldo a entregar. Se trouxer menos do que o faturado (por exemplo, 300), o pedido não pode ficar com essa quantidade: o arquivo fica com **Erro**, com a quantidade faturada na mensagem, e a Evog confere a entrega com o cliente. Enquanto os arquivos trouxerem menos que o faturado, o erro se repete, e as outras datas do mesmo pedido do cliente também ficam paradas (seção 16). A entrega com faturamento também passa pela verificação de OP, como as demais: com OP em aberto, o grupo fica com erro (definição de 22/12/2026).
- **Entrega com saldo eliminado (resíduo).** Exemplo: o saldo do item 03, entrega 05/04, foi eliminado, e a GM manda 05/04 de novo com 500 peças → o item eliminado é ignorado, e a entrega gera um pedido novo com as 500 peças.

Item **totalmente** faturado que volta com quantidade maior: o item é alterado e volta a ter saldo a entregar, porque o parâmetro `MV_ALTPED` fica com `S` (premissa P-17, definição de 22/12/2026). Exemplo: o item 02 tem 1.040 peças, todas faturadas; o arquivo novo traz 1.200 para 15/03 → o item passa a 1.200, com 160 a entregar, e o histórico registra a variação de 160. Se o arquivo trouxer menos do que o faturado, vale a regra acima, e o arquivo fica com **Erro**. Se o parâmetro estiver com `N` em alguma empresa/filial produtora, a MATA410 recusa a alteração, e o arquivo fica com **Erro**, com a mensagem da rotina (lista de conferência na seção 14).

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

### 6.11 Entrega cancelada (quantidade zero)

Definição de 22/12/2026: a entrega que vem no arquivo com quantidade zero é entendida como **cancelamento** dessa entrega pelo cliente. A integração verifica se existe Pedido de Venda para a entrega, a Ordem de Produção vinculada e a quantidade já produzida, se houver, e informa no monitor. Se não existir pedido, a linha é ignorada, com uma observação no monitor. Até esta definição, a linha zerada era ignorada sem nenhum registro (PEND-031, seção 18). As regras desta seção foram confirmadas pela Evog em 22/12/2026.

A entrega que simplesmente deixa de vir no arquivo não é tratada pela integração: a Evog elimina o pedido da entrega cancelada pelo processo normal (regra mantida em 22/12/2026, PEND-030, seção 18).

**Como a entrega cancelada é verificada**

A integração procura o pedido como na alteração (seção 6.9): pedido gerado pela integração, com o mesmo cliente, o mesmo produto e a mesma data de entrega. Pedidos incluídos manualmente, cópias de pedido e itens com o saldo eliminado (resíduo) não são considerados. Para cada item encontrado, a integração lê as OPs vinculadas ao pedido + item (premissa P-15).

| Situação encontrada | O que a integração faz | Marca a coluna Inf. PCP |
|---|---|---|
| Nenhum pedido da integração para o cliente, o produto e a data | Ignora a linha e registra uma observação no Resultado | Não |
| Pedido com saldo a entregar | Não altera o pedido e registra no Resultado a informação do cancelamento: pedido, quantidades, OPs e produção | Sim |
| Pedido já faturado por completo | Não altera o pedido e registra uma observação: não há saldo a cancelar | Não |
| Mais de um pedido da integração para a mesma entrega | Uma informação ou observação para cada pedido, sem erro | Conforme cada pedido |

**O que a integração não faz.** Não altera, não elimina nem bloqueia o pedido, e não mexe na OP. O pedido continua com o saldo, e a OP continua como está, até a Evog tratá-los pelo processo normal: eliminar o saldo do pedido e, no PCP, excluir a OP sem produção ou encerrar a OP com produção. A abertura, a exclusão e o encerramento de OPs continuam com o PCP (seção 3).

**Informação no monitor**

| Informação | Conteúdo |
|---|---|
| Qtd. do pedido | Quantidade atual do item do pedido |
| Qtd. faturada | Quantidade já faturada do item; 0 quando nada foi faturado |
| OP em aberto | OPs vinculadas ao item que não foram excluídas nem encerradas |
| OP encerrada | OPs vinculadas ao item que já foram encerradas |
| Qtd. da OP | Como na seção 6.9: quantidade atual das OPs em aberto mais o que as OPs encerradas produziram |
| Qtd. produzida | Peças boas já produzidas nas OPs do item; a perda apontada não conta; 0 quando nada foi produzido |

Cada linha de OP só aparece quando há OP desse tipo. Sem OP vinculada, a informação traz "OP vinculada: nenhuma", sem as quantidades da OP. A informação não traz uma "Ação do PCP" calculada, como a da seção 6.9: a decisão sobre o saldo do pedido e as peças já produzidas fica com a Evog. O exemplo completo está na seção 6.8 (pasta Resultado — entrega cancelada).

| Situação | O que o Resultado mostra |
|---|---|
| `GM PED.txt`: entrega de 11/12/2026 com quantidade zero, sem pedido | Observação "entrega cancelada ... sem pedido ... Linha ignorada"; arquivo **Integrado**, sem marcação |
| Item 02 do pedido 000119, com 480 peças, sem faturamento e sem OP | Informação com Qtd. do pedido 480, Qtd. faturada 0 e "OP vinculada: nenhuma"; arquivo marcado |
| O mesmo item, com a OP de 480 em aberto e 150 peças produzidas | Informação com a OP em aberto, Qtd. da OP 480 e Qtd. produzida 150; arquivo marcado, sem erro |
| Item com 1.040 peças, das quais 400 já faturadas | Informação com Qtd. faturada 400; a Evog elimina o saldo de 640 |
| Item com as 1.040 peças faturadas | Observação "já faturado por completo. Nada a cancelar"; sem marcação |

**Arquivo e grupo.** A linha zerada não gera nem altera pedido, mas precisa do cliente e da amarração Produto x Cliente para procurar o pedido: sem amarração, o grupo fica com **Erro**, como nas outras linhas. A entrega cancelada não gera erro de OP em aberto, de mais de um pedido nem de quantidade faturada, e as outras entregas do grupo seguem normalmente. O arquivo só com entregas zeradas, como o `GM PED.txt`, é processado como os demais e fica **Integrado**; o status **Desconsiderado** fica só para o arquivo de atraso (ou de tipo retirado do parâmetro `GK_MGRTPRL`, seção 6.6). A informação é registrada quando o grupo é gravado sem erro, como a da OP encerrada; se outra linha do mesmo grupo tiver erro, a informação aparece no reprocessamento.

**Depois da informação.** Com o arquivo marcado (coluna Inf. PCP = Sim), a Evog confere o cancelamento e elimina o saldo do pedido, o PCP exclui ou encerra a OP, e quem tratou escolhe **Informação tratada** no monitor (seção 6.8, Tela 5). Enquanto o pedido tiver saldo, cada arquivo que trouxer a mesma entrega com quantidade zero registra a informação de novo e também fica marcado. Depois que o saldo é eliminado, os arquivos seguintes só registram a observação "sem pedido", porque o item com saldo eliminado não é considerado. Se o cliente voltar a mandar quantidade para essa data, a entrega gera pedido novo (seção 6.9).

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
     -> atraso (tipo fora do GK_MGRTPRL)? -sim-> Desconsiderado
     -> DELJIT ou DELFOR: agrupa por cliente + pedido do cliente
     -> para cada grupo: já tem pedido na ZZ1? -sim-> próximo grupo
        -> cliente na empresa central (Cod.Cli EDI) -> Emp/Fil Prod
        -> na empresa/filial produtora:
             cliente desbloqueado -> pedido já existe? -> produto (SA7)
             -> pedido EDI com o mesmo cliente, produto e data?
                  sim, quantidade diferente: OP em aberto? -sim-> erro do grupo (OP a excluir ou encerrar e ação do PCP)
                                                           -não-> altera a quantidade + histórico (ZZ5) (+ informação ao PCP se houver OP encerrada)
                  não: preço (tabela do cliente) -> TES Inteligente -> pedido novo
             -> entrega com quantidade zero (cancelada): pedido EDI com saldo?
                  sim: informação ao PCP (pedido, OP, produzido) | não: observação; nada é alterado
             -> grava alterações e pedido novo de uma vez
        -> sucesso: registra o pedido novo na ZZ1 | erro: acumula a mensagem
  -> todos os grupos processados: Integrado | algum erro: Erro
  -> informação ao PCP em algum grupo: marca Inf. PCP = Sim (o status não muda)
```

**Papéis no processo**

| Quem | O que faz | Quando |
|---|---|---|
| Sistema (Schedule) | Recebe os arquivos, gera e altera os pedidos | A cada 15 minutos |
| Usuário responsável pelo EDI | Acompanha o monitor; trata os arquivos com erro e reprocessa | Diariamente |
| Cadastro / comercial | Mantém clientes (Cod.Cli EDI, Emp/Fil Prod, condição, tabela), amarrações Produto x Cliente e tabelas de preço | Antes da entrada em produção e a cada cliente ou item novo |
| Fiscal | Define o tipo de operação e mantém as regras de TES Inteligente das filiais | Antes da entrada em produção e quando as regras mudarem |
| PCP | Exclui a Ordem de Produção em aberto sem produção, ou encerra a que já tem produção, quando ela impede a alteração de um pedido; depois do reprocessamento, segue a ação indicada no monitor (abrir OP nova com o que falta ou manter a sobra em estoque) e marca a informação como tratada. Na entrega cancelada, exclui ou encerra a OP informada. Abertura, exclusão e encerramento de OPs são sempre manuais | Quando o monitor indicar OP em aberto ou trouxer informação ao PCP (diariamente, pelo filtro **Informação ao PCP**) |
| Comercial / faturamento | Libera e fatura os pedidos pelo processo normal; elimina o saldo do pedido da entrega cancelada informada no monitor (seção 6.11) | Conforme a rotina da Evog |
| TI / infraestrutura | Mantém o Schedule, a saída HTTPS para a MGRNET e os diretórios no servidor | Contínuo |

**Rotina diária do usuário**

1. Abrir o monitor e, em **Filtrar**, marcar o filtro **Erro** (vermelho). As telas estão na seção 6.8.
2. Ler o campo **Resultado** e corrigir o cadastro indicado (tabela da seção 6.6). Se a mensagem for de OP em aberto, acionar o PCP para excluir ou encerrar a OP, conforme indicado; a OP nova, se a ação pedir, só é aberta depois do reprocessamento (passo 3).
3. Selecionar o arquivo e escolher **Reprocessar**.
4. Conferir que o status passou para **Integrado** e, em **Visualizar**, os pedidos gerados e, na pasta **Resultado**, os pedidos alterados e, se houver, a informação ao PCP, que o PCP deve seguir (por exemplo, abrir a OP nova). O histórico de cada pedido fica na MATA410 (seção 6.10).
5. PCP: em **Filtrar**, marcar o filtro **Informação ao PCP**. Para cada arquivo da lista, ler na pasta **Resultado** os blocos "Informação ao PCP", seguir a ação indicada (por exemplo, abrir a OP nova com o que falta) e escolher **Informação tratada**. Na entrega cancelada, a Evog confere o cancelamento, o comercial elimina o saldo do pedido, e o PCP exclui ou encerra a OP informada antes da opção (seção 6.11). O arquivo sai do filtro, que fica só com o que ainda está pendente. Se a opção for usada por engano, **Desfazer informação tratada** devolve o arquivo ao filtro.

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
| ZZ0_INFPCP | Caractere | 1 | Inf. PCP | `S`=Sim quando o processamento registrou informação ao PCP de OP já encerrada ou de entrega cancelada com pedido; `T`=Tratada depois da opção **Informação tratada** do monitor; em branco nos demais casos. Não é limpo num novo processamento; a opção **Desfazer informação tratada** volta de Tratada para Sim |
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
| GK_MGRVER | Caractere | (vazio) | Identificação do cliente na API (`Client.<código>.1`); na Evog, `Client.3566.1` | Empresa central |
| GK_MGRTENT | Numérico | `3` | Número de tentativas por chamada à API | Empresa central |
| GK_MGRTPRL | Caractere | `1,2` | Tipos de release que geram pedido (1=DELFOR, 2=DELJIT, 3=Atraso). Padrão: DELFOR e DELJIT. Tirar o `1` volta a descartar o DELFOR, sem alterar fonte | Empresa central |
| GK_MGROPER | Caractere | (vazio) | Tipo de operação da TES Inteligente usado nos pedidos EDI | Cada filial produtora (`0101`, `0102`, `0201`) |
| GK_MGRLOG | Caractere | `\mgr\logs\` | Diretório no servidor para os logs de exceção | Empresa central |
| GK_MGRIMP | Caractere | `\mgr\import\` | Diretório no servidor para a importação manual | Empresa central |

Os parâmetros são criados nas empresas `01` e `02`. Usuário e senha da MGRNET ficam **somente** nos parâmetros: nunca aparecem em fontes, logs ou mensagens.

## 11. Menus customizados

| Rotina | Módulo | Descrição | Opções |
|---|---|---|---|
| `custom.evog.integracaoMGR.monitor.u_monitorMGR` — Monitor da Integração MGR | SIGAFAT | Browse dos arquivos recebidos (ZZ0), com legenda por status | **Visualizar** (arquivo e pedidos gerados), **Reprocessar** (só status Erro), **Importar arquivo** (contingência), **Informação tratada** (só arquivos com Sim em Inf. PCP) e **Desfazer informação tratada** (só arquivos com Tratada em Inf. PCP) |
| MATA410 — Pedidos de Venda (rotina-padrão) | SIGAFAT | Nova opção em **Outras Ações**, incluída pelo ponto de entrada `MA410MNU` | **Histórico de alterações** do pedido posicionado (seção 6.10). Aparece para quem tem acesso à MATA410, sem cadastro de menu |

A lista também tem **Pesquisar**, **Filtrar** (com filtros prontos por status e o filtro **Informação ao PCP**) e a janela **Legenda**, aberta com duplo clique na coluna de cor. Protótipo de tela, com todos os campos e operações: seção 6.8.

O monitor é incluído no menu do SIGAFAT (Configurador > Menus), no grupo de usuários responsável pelo EDI e no grupo do PCP, que confere o filtro **Informação ao PCP** (seção 7), definidos na implantação.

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
| `custom.evog.integracaoMGR.geraPedido.tlpp` | Geração e alteração do Pedido de Venda na empresa/filial produtora: cliente, duplicidade, produto, busca do pedido a alterar e da OP em aberto, com a orientação ao PCP, preço, TES, alteração e inclusão pela MATA410 e gravação do histórico (ZZ5), tudo de uma vez por grupo (`u_geraPedido`). Se o ambiente não aceitar o nome com namespace, ganha o atalho `U_MGRGERPV` |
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

- [ ] Parâmetros `GK_MGRUSR`, `GK_MGRPSW` e `GK_MGRVER` preenchidos com os dados de acesso da MGRNET, recebidos em 23/12/2026 (`GK_MGRVER` = `Client.3566.1`; usuário e senha com o responsável pela implantação, fora desta documentação).
- [ ] Todo cliente EDI cadastrado com **Cod.Cli EDI** (`A1_ZIDEDI`) e **Emp/Fil Prod** (`A1_ZFILPRD`), inclusive os atendidos só pela empresa `02`. Nessa empresa, o cadastro serve só de DE-PARA e pode estar bloqueado.

**Cada empresa/filial produtora (`0101`, `0102`, `0201`)**

- [ ] Cliente com o mesmo **Cod.Cli EDI**, desbloqueado, com condição de pagamento e tabela de preço. Um único cliente/loja por COMCODE.
- [ ] Amarração Produto x Cliente (SA7): um produto para cada código de item do cliente (ex.: `26306724`, `52032530`, `52168102`, `52178761`, `52178762`).
- [ ] Produtos ativos, com a unidade de medida em que o cliente programa (não há conversão).
- [ ] Tabela de preço do cliente com os produtos e preços vigentes.
- [ ] Tipo de operação (`GK_MGROPER`) definido pelo fiscal e regras de TES Inteligente cadastradas para clientes nacionais e de exportação.
- [ ] Parâmetro-padrão `MV_ALTPED` com `S` (premissa P-17), para a integração alterar a entrega faturada por completo que volta com quantidade maior.
- [ ] Campos obrigatórios do pedido com inicializador ou gatilho.
- [ ] PCP orientado: a Ordem de Produção gerada a partir do pedido fica vinculada a ele (`C2_PEDIDO` e `C2_ITEMPV`) e, em aberto, impede a alteração da quantidade do item pela integração; o monitor indica a OP a excluir (sem produção) ou a encerrar (com produção), as quantidades e a ação do PCP; o arquivo é reprocessado depois, e a OP nova, quando a ação pedir, só é aberta depois do reprocessamento. Abertura, exclusão e encerramento de OPs são manuais, de responsabilidade do PCP, que também confere diariamente o filtro **Informação ao PCP** do monitor e marca cada informação como tratada depois de seguir a ação (seção 7).

**Servidor e ambiente**

- [ ] Saída HTTPS do servidor de aplicação para `api.mgrnet.com.br` (porta 443).
- [ ] Diretórios `\mgr\logs\` e `\mgr\import\` criados no servidor.
- [ ] Schedules (ou jobs) das duas etapas ativos na empresa `01`, filial `01`.
- [ ] Update executado nas empresas `01` e `02` (tabelas ZZ0, ZZ1 e ZZ5, campos e parâmetros).
- [ ] Monitor incluído no menu do SIGAFAT do grupo de usuários do EDI e do grupo do PCP.
- [ ] Opção **Histórico de alterações** visível em Outras Ações da MATA410 (ponto de entrada `MA410MNU` no ambiente).
- [ ] Acesso ao Configurador restrito, porque a senha da MGRNET fica no parâmetro `GK_MGRPSW`.

## 15. Segurança

- Usuário e senha da MGRNET ficam só nos parâmetros `GK_MGRUSR` e `GK_MGRPSW`. Nunca aparecem em fontes, no log do servidor, em arquivos de log, no campo **Resultado** nem em coleções de teste versionadas.
- O conteúdo dos arquivos não é escrito no log do servidor; só identificador, nome e tamanho.
- A senha fica em texto no parâmetro. Por isso, o acesso ao Configurador deve ser restrito.

## 16. Riscos e pontos de atenção

| Ponto | Descrição | Situação |
|---|---|---|
| Demanda acumulada | A programação de entregas é substitutiva: cada release reapresenta o horizonte do item. A entrega que volta com o mesmo cliente, produto e data altera o pedido gerado pela integração, sem acumular demanda (seção 6.9). Continuam: a entrega cancelada pela montadora, que só deixa de vir no arquivo; a entrega que vem em data diferente (por exemplo, a necessidade do DELFOR que o DELJIT distribui em outras datas), que gera pedido novo e mantém o anterior; e o item que não pode ser alterado (OP em aberto, mais de um pedido para a mesma entrega ou quantidade menor que a faturada). Eliminar resíduos de pedidos anteriores fica fora do escopo | Reduzido pela alteração de pedidos. Datas diferentes: aceito em 20/12/2026 (a Evog ajusta os pedidos substituídos pelo processo normal). Itens que não podem ser alterados: definidos em 20/12/2026 (seção 6.9). Entrega com quantidade zero: informada no monitor (definido em 22/12/2026, seção 6.11). Entrega que deixa de vir no arquivo: aceito em 22/12/2026 (a Evog elimina o pedido pelo processo normal, seção 6.11) |
| Reenvio de arquivo | Se a MGRNET reenviar o mesmo programa com outro identificador, o arquivo encontra os pedidos com as mesmas quantidades e não gera nem altera nada | Mitigado pela alteração de pedidos; a MGRNET garante o envio único |
| Ordem de Produção em aberto | Quando muda a quantidade de um item com OP em aberto, o grupo inteiro (cliente + pedido do cliente) fica com erro e nada dele é gravado, inclusive as outras datas. Enquanto a OP não for excluída ou encerrada, os arquivos seguintes do mesmo pedido também ficam com erro | Verificação no pedido + item (definido em 20/12/2026): a OP de uma entrega não bloqueia as outras quando elas não mudam. O monitor indica a OP a excluir ou encerrar, as quantidades e a ação do PCP (definido em 21/12/2026); reprocessamento depois da exclusão ou do encerramento |
| OP com produção | O Protheus só exclui OP sem produção apontada; a OP com produção só pode ser encerrada | Resolvido em 21/12/2026: a OP com produção é encerrada, e a OP encerrada libera o reprocessamento; a OP já encerrada quando o arquivo chega não impede a alteração e gera informação ao PCP (seção 6.9) |
| OP nova antes do reprocessamento | A OP nova vinculada ao pedido, aberta pelo PCP antes de o arquivo ser reprocessado, está em aberto e impede a alteração de novo | Orientação ao PCP: abrir a OP nova só depois do reprocessamento (seções 6.9 e 7) |
| Informação ao PCP em arquivo integrado | A informação de OP encerrada fica no Resultado de um arquivo **Integrado**, que a rotina diária não filtra; uma falta de produção ("Produzir mais 200 em OP nova") pode só aparecer na entrega | Mitigado em 22/12/2026: o arquivo fica marcado na coluna **Inf. PCP**, e o PCP confere diariamente o filtro **Informação ao PCP** e marca cada informação como tratada depois de seguir a ação (seções 6.8 e 7) |
| Informação marcada como tratada por engano | O PCP escolhe **Informação tratada** antes de seguir a ação, e o arquivo sai do filtro | Baixo: a confirmação mostra a data e a hora do último processamento; o Resultado registra quem tratou, e a informação continua lá para consulta. A opção **Desfazer informação tratada** devolve o arquivo ao filtro (seção 6.8, Tela 6) |
| Entrega com menos que o faturado | O cliente manda uma entrega com quantidade menor que a já faturada (ex.: 300 com 400 faturadas). O pedido não pode ficar abaixo do faturado: o grupo inteiro fica com erro, inclusive as outras datas do mesmo pedido do cliente, e o erro se repete em cada arquivo enquanto o cliente mandar essa quantidade | Aceito em 22/12/2026: a mensagem traz a quantidade faturada, e a Evog confere a entrega com o cliente; se o caso for frequente, reavaliar a regra |
| Pedido faturado alterado | Com o parâmetro `MV_ALTPED` = `S`, a integração e os usuários podem alterar pedido já faturado. Se o parâmetro estiver com `N` em alguma empresa/filial produtora, a entrega faturada por completo que volta com quantidade maior fica com erro | Definido em 22/12/2026 (premissa P-17); parâmetro na lista de conferência (seção 14), conferido na homologação |
| Entrega cancelada com pedido | A integração só informa: o pedido continua com o saldo, e a OP como está, até a Evog tratá-los. Enquanto isso, o pedido continua na carteira e pode ser liberado e faturado. Cada arquivo que trouxer a entrega zerada registra a informação de novo e fica marcado | Definido em 22/12/2026 (seção 6.11): o PCP confere o filtro **Informação ao PCP** na rotina diária (seção 7); depois da eliminação do saldo, os arquivos seguintes só registram observação, sem marcação |
| Arquivo antigo reprocessado | Reprocessar um arquivo com erro depois que um mais recente já foi integrado volta as quantidades antigas, porque a quantidade do arquivo substitui a do pedido | Mitigado: o Reprocessar avisa quando há arquivo mais recente do mesmo remetente já integrado (seção 6.8, Tela 3); conferir o histórico do pedido |
| Histórico das alterações manuais | O registro da alteração manual depende de pontos de entrada da MATA410. Se o registro falhar depois de o pedido ser gravado, o pedido fica alterado e a linha do histórico não é gravada | Baixo: o pedido não é afetado; conferido na homologação |
| Pedido em uso | Se um usuário estiver alterando o pedido na MATA410, a integração pode não conseguir alterá-lo; o grupo fica com erro, sem gravação parcial | Reprocessar depois que o usuário sair do pedido |
| Unidade de medida | A quantidade é considerada na unidade do produto. Produto com unidade diferente da usada pelo cliente gera quantidade errada | Aceito: orientar o cadastro de produtos |
| TES Inteligente | Regra faltando = arquivo com erro; regra errada = pedido com TES errada, que a integração não detecta | Mitigado: regras definidas e validadas pelo fiscal |
| Cadastro divergente entre empresas | O cliente precisa ter o mesmo **Cod.Cli EDI** na empresa central e na produtora | Mitigado: lista de conferência (seção 14) |
| Pedido com muitos itens | Acima de 99 itens, a numeração do item passa a alfanumérica (`9A`, `9B`...) | Pouco provável no DELJIT; possível no DELFOR (horizonte de meses, um item por data). Testado na homologação |
| Tempo de processamento | Cada pedido abre um processo na empresa produtora, o que leva alguns segundos | Aceitável para o volume de DELJIT e DELFOR |

## 17. Cenários de homologação

Os cenários completos (TEST-001 a TEST-059) estão na seção 6 do plano de implementação. Os principais, do ponto de vista funcional:

| Cenário | Resultado esperado |
|---|---|
| Arquivo DELJIT com duas datas de entrega para o mesmo item | Um pedido com dois itens, datas e quantidades do arquivo, Tipo EDI DELJIT; arquivo **Integrado**; pedido sem liberação |
| Arquivo com dois pedidos do cliente | Dois Pedidos de Venda, um por pedido do cliente |
| Arquivo DELFOR (como o `GM PEM.txt` de exemplo) | Um pedido com cinco itens, um por data de entrega (de 07/12/2026 a 17/05/2027), 1.040 peças cada, pedido do cliente `4D5V0020` e Tipo EDI DELFOR; arquivo **Integrado**, tipo DELFOR; pedido sem liberação |
| Arquivo de atraso | Arquivo **Desconsiderado**, tipo Atraso, sem pedido |
| Parâmetro `GK_MGRTPRL` sem o `1` e arquivo DELFOR | Arquivo **Desconsiderado**, sem pedido: o DELFOR pode ser desligado sem alterar fonte |
| DELFOR com mais de 99 linhas no mesmo pedido do cliente | Um pedido com todos os itens, com numeração alfanumérica depois do 99 |
| Arquivo DELJIT só com uma entrega zerada e sem pedido para ela (como o `GM PED.txt` de exemplo) | Arquivo **Integrado**, sem pedido e sem marcação, com a observação "entrega cancelada ... sem pedido ... Linha ignorada" |
| Cliente sem **Cod.Cli EDI**, item sem amarração, produto sem preço, sem regra de TES Inteligente | Arquivo com **Erro** e a mensagem correspondente; nenhum pedido do grupo |
| Correção do cadastro e **Reprocessar** | Só os pedidos que faltavam são gerados; arquivo **Integrado** |
| Cliente com **Emp/Fil Prod** `0201` e `0102` | Pedido gerado na empresa/filial informada; o registro na ZZ1 mostra empresa, filial e número |
| Cliente bloqueado na empresa central e ativo na produtora | Pedido gerado |
| Cliente bloqueado na empresa produtora | Arquivo com **Erro** ("bloqueado em ...") |
| Mesmo arquivo importado duas vezes | O segundo não gera pedido nem altera, porque as quantidades são iguais às dos pedidos; arquivo **Integrado**, com "Nenhum pedido gerado ou alterado" |
| Falha de download ou de gravação | Arquivo não é marcado como recebido na MGRNET e é baixado no próximo ciclo |
| Cópia, na MATA410, de um pedido gerado pela integração | Pedido novo com os campos de origem EDI em branco, inclusive Tipo EDI |
| Monitor conferido contra o protótipo (seção 6.8) | Colunas, inclusive Inf. PCP, legenda, filtros por status e Informação ao PCP, pastas da visualização, grade de pedidos e mensagens de Reprocessar, Importar arquivo e Informação tratada conforme o protótipo |
| DELFOR seguinte com quantidades diferentes em duas datas e uma data nova (exemplo da seção 6.9) | Dois itens do pedido alterados, com o histórico gravado; um pedido novo para a data nova; as outras entregas sem alteração; arquivo **Integrado** |
| O mesmo arquivo, com OP em aberto vinculada a um dos itens alterados | Arquivo com **Erro**; no Resultado, a OP a excluir ou encerrar, a quantidade da OP, a do novo EDI, a produzida e a ação do PCP; nada do grupo gravado. Depois de excluir ou encerrar a OP, o Reprocessar grava as alterações |
| OP em aberto vinculada a outro item do pedido, ou a um item que veio com a mesma quantidade | Sem erro: a verificação é no pedido + item, e o item com a mesma quantidade não é alterado |
| Ação do PCP: OP de 1.000 em aberto e novo EDI de 800, com 300, 800, 900 e 1.000 produzidas; novo EDI de 1.200 com 600 produzidas | Arquivo com **Erro**, a OP para encerramento e, no Resultado, a ação da seção 6.9: encerrar a OP e produzir mais 500 em OP nova; encerrar a OP; encerrar e manter 100 em estoque; manter 200 em estoque excedente; encerrar a OP e produzir mais 600 em OP nova |
| OP sem produção e arquivo com 800 | Arquivo com **Erro**, a OP para exclusão e a ação "Produzir 800"; depois da exclusão, o Reprocessar altera o pedido |
| OP de 1.000 encerrada pelo PCP com 300 produzidas e arquivo de 800 reprocessado | Pedido alterado para 800; arquivo **Integrado**; no Resultado, como informação, a OP encerrada e a ação "Produzir mais 500 em OP nova" |
| OP já encerrada quando o arquivo chega (1.000 produzidas), arquivo com 800 e depois com 1.200 | Pedido alterado, sem erro; no Resultado, como informação, "Manter 200 em estoque excedente" e, depois, "Produzir mais 200 em OP nova" |
| OP nova aberta antes do reprocessamento | Arquivo com **Erro** de novo, com a OP nova para exclusão |
| Arquivo com informação ao PCP | **Sim** na coluna Inf. PCP, e o arquivo aparece no filtro **Informação ao PCP**, também quando está com **Erro** por outro grupo; arquivo sem informação ao PCP fica em branco e fora do filtro; a marcação continua depois de um novo processamento |
| Informação tratada | A coluna Inf. PCP passa a **Tratada**, o arquivo sai do filtro **Informação ao PCP**, o status não muda, e o Resultado registra quem tratou; num arquivo sem informação ao PCP, a opção mostra "Somente arquivos com informação ao PCP podem ser marcados como tratados"; o reprocessamento que registra informação nova marca o arquivo de novo |
| Desfazer informação tratada | No arquivo tratado, a coluna Inf. PCP volta a **Sim**, o arquivo volta ao filtro **Informação ao PCP**, o status não muda, e o Resultado registra quem desfez; o arquivo pode ser tratado de novo; num arquivo que não está com **Tratada**, a opção mostra "Somente informações ao PCP já tratadas podem ser desfeitas"; também com um usuário do grupo do EDI |
| OP com 280 peças boas e 20 de perda e arquivo de 800 | Arquivo com **Erro**, Qtd. produzida 280 e a ação "Encerrar a OP e produzir mais 520 em OP nova" |
| Item com uma OP encerrada com 300 e a OP nova de 500 em aberto, com 200 produzidas, e arquivo com 900 | O Resultado lista só a OP de 500, para encerramento, com Qtd. da OP 800, Qtd. produzida 500 e a ação "Encerrar a OP e produzir mais 400 em OP nova" (seção 6.9) |
| Item com 400 de 1.040 peças faturadas e arquivo com 980 para a mesma data | Item alterado para 980, com 580 a entregar, e histórico com variação de -60 |
| O mesmo item com arquivo de 300 peças | Arquivo com **Erro**, com a quantidade faturada (400) na mensagem; nada do grupo gravado |
| Item com as 1.040 peças faturadas e arquivo com 1.200 para a mesma data | Item alterado para 1.200, com 160 a entregar, e histórico com variação de 160 (`MV_ALTPED` = `S`) |
| Item eliminado por resíduo e a mesma data de novo no arquivo | O item eliminado não é alterado; a entrega gera pedido novo |
| Entrega zerada de um item de pedido com saldo, sem OP | Pedido sem alteração; arquivo **Integrado**, com a informação do cancelamento ("OP vinculada: nenhuma"), **Sim** na coluna Inf. PCP e no filtro **Informação ao PCP** |
| A mesma entrega zerada, com a OP em aberto (300 produzidas) e depois encerrada | Sem erro; a informação traz a OP em aberto e, depois, a OP encerrada, com a quantidade da OP e a produzida; a OP não muda |
| Entrega zerada e outra entrega com quantidade diferente no mesmo arquivo | A outra entrega altera o pedido normalmente; a informação do cancelamento vem depois da alteração |
| Entrega zerada de item sem amarração Produto x Cliente | Arquivo com **Erro**, sem a informação do cancelamento; depois da correção, o Reprocessar grava a informação |
| Entrega zerada de item com 400 de 1.040 peças faturadas / com as 1.040 faturadas | Informação com Qtd. faturada 400 e marcação / observação "já faturado por completo", sem marcação |
| A mesma entrega zerada em dois arquivos seguidos, com o saldo ainda não eliminado | Os dois arquivos registram a informação e ficam marcados |
| Entrega zerada depois da eliminação do saldo do item | Observação "sem pedido", sem marcação |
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

**Definição de 21/12/2026** (já incorporada a esta versão): com Ordem de Produção em aberto vinculada ao item alterado, o arquivo não é processado, o pedido não é alterado, e o monitor informa que é necessário excluir a OP, com a quantidade da OP, a do novo EDI, a já produzida e a ação do PCP, conforme o quadro recebido (seção 6.9). Depois da exclusão, o arquivo é reprocessado. Essa definição abriu as PEND-036 e PEND-037, respondidas no mesmo dia.

**Respondidas em 21/12/2026** (já incorporadas a esta versão):

- **PEND-036** — OP que já tem produção: a OP encerrada libera o reprocessamento, como a excluída. Sem produção, o PCP exclui a OP, e a ação é "Produzir" a quantidade nova (no exemplo, "Produzir 800"). Com produção menor que a quantidade nova, o PCP encerra a OP, o arquivo é reprocessado, e o PCP abre uma OP nova com o que falta ("Encerrar a OP e produzir mais 500 em OP nova"). A abertura, a exclusão e o encerramento de OPs são de responsabilidade do PCP da Evog e não são feitos automaticamente pela integração (seções 3 e 6.9).
- **PEND-037** — OP já encerrada quando o arquivo chega: o pedido é alterado, sem erro, e o Resultado registra, como informação, a OP encerrada, as quantidades e a ação do PCP (seção 6.9). Para manter as mesmas palavras do erro, a falta de produção aparece como "Produzir mais 200 em OP nova"; a proposta aceita dizia "em OP complementar" (troca confirmada em 22/12/2026).

**Respondidas em 22/12/2026** (já incorporadas a esta versão):

- **PEND-038** — Como o PCP fica sabendo da informação de OP encerrada: aceita a marcação no monitor. O arquivo com informação ao PCP fica com **Sim** na coluna **Inf. PCP** e aparece no filtro pronto **Informação ao PCP**; o status não muda (seções 6.8 e 6.9). O PCP confere esse filtro na rotina diária (seção 7).
- **Confirmações** — a produção que falta aparece sempre como "OP nova"; a OP em aberto sem produção apontada vai para exclusão, e a com produção, para encerramento; quando a OP em aberto não tem produção, a ação começa por "Excluir", mesmo que outra OP do item, já encerrada, tenha produção; OP encerrada com a produção igual à quantidade nova não gera informação; e a ordem no PCP: excluir ou encerrar a OP, reprocessar o arquivo e só depois abrir a OP nova (seção 6.9).

- **Marcação no monitor** — aceita a opção **Informação tratada**: depois de seguir a ação, o PCP marca a informação como tratada, e o arquivo sai do filtro **Informação ao PCP**; o Resultado registra quem tratou, com data e hora. Se um reprocessamento registrar informação nova, o arquivo é marcado de novo. Confirmado também que a marcação vale em qualquer status: o arquivo com **Erro** em um grupo e informação ao PCP em outro aparece nos filtros **Erro** e **Informação ao PCP**. Só os arquivos com **Erro** podem ser reprocessados; o arquivo **Integrado** não é processado de novo (seções 6.8, 6.9 e 7).

- **Regras da OP e da entrega faturada** — confirmadas: com mais de uma OP no item, a ação usa os totais do item (a OP encerrada conta pelo que produziu); a OP em aberto impede só o grupo (cliente + pedido do cliente) que a tem, e os outros grupos do arquivo seguem; a quantidade da OP é a atual, e a perda não conta como produzida; o arquivo com menos do que o faturado deixa o grupo com erro, e a Evog confere a entrega com o cliente; a entrega com faturamento também passa pela verificação de OP. Definido o parâmetro `MV_ALTPED` = `S`: a entrega faturada por completo que volta com quantidade maior altera o item, que volta a ter saldo a entregar (seções 4, 6.9, 14 e 16).

- **PEND-031** — Linha com quantidade zero: é o cancelamento da entrega. A integração verifica se existe Pedido de Venda, a OP vinculada e a quantidade produzida, se houver, e informa no monitor; sem pedido, ignora a linha e registra uma observação (seção 6.11).

- **Regras da entrega cancelada** — confirmadas as seis regras (seção 6.11). No exemplo do item 02 do pedido 000119, com 480 peças e a OP de 480 em aberto com 150 produzidas:
  - a integração só informa: o pedido continua com 480 peças, e a OP continua em aberto, até a Evog eliminar o saldo e o PCP encerrar a OP;
  - a informação mostra a quantidade do pedido (480), a faturada (0), a OP, a quantidade da OP (480) e a produzida (150), sem uma ação calculada;
  - só a entrega com pedido com saldo a entregar marca o arquivo na coluna **Inf. PCP**; sem pedido ou com o item já faturado por completo, só uma observação;
  - o arquivo só com entregas zeradas, como o `GM PED.txt`, fica **Integrado**, e o **Desconsiderado** fica só para o arquivo de atraso;
  - a entrega zerada sem amarração Produto x Cliente deixa o grupo com **Erro**; dois pedidos ou OP em aberto não geram erro, e cada pedido recebe a sua informação;
  - a informação se repete em cada arquivo que trouxer a entrega zerada enquanto o pedido tiver saldo; depois da eliminação do saldo, só a observação.

- **Opção Informação tratada** — confirmado que todos os usuários do monitor (grupo do EDI e grupo do PCP) podem usar a opção, com o nome de quem tratou no Resultado, e que a informação tratada continua no Resultado, para consulta em **Visualizar**. Deve ser possível desfazer: nova opção **Desfazer informação tratada**, que devolve o arquivo ao filtro **Informação ao PCP** (seção 6.8, Tela 6).

- **PEND-030** — Entrega cancelada pela montadora que só deixa de vir no arquivo: mantida a regra. A integração não identifica nem cancela essas entregas, e a Evog elimina o pedido da entrega cancelada pelo processo normal (seções 6.11 e 16). A decisão não depende mais da confirmação da MGR sobre o layout 5.1.

- **Regras do Desfazer informação tratada** — confirmadas: o arquivo tratado mostra **Tratada** na coluna Inf. PCP, e o filtro **Informação ao PCP** continua só com os arquivos com **Sim**; o desfazer fica disponível para todos os usuários do monitor (grupo do EDI e grupo do PCP), a qualquer momento e em qualquer status, só nos arquivos com **Tratada**; o arquivo volta para **Sim** e para o filtro, o status não muda, e o Resultado registra quem desfez, com data e hora. No exemplo, o `PED26415.TXT`, marcado como tratado por engano antes de abrir a OP nova de 200 peças, volta ao filtro, e o PCP o marca como tratado de novo depois de abrir a OP (seção 6.8, Tela 6).

**Ações da Evog** (PEND-010, em aberto), previstas depois da aprovação desta documentação:

- ~~Usuário, senha e identificação (`version`) da MGRNET.~~ Recebidos em 23/12/2026: código da Evog na MGRNET `3566`, identificação `Client.3566.1`. O acesso foi validado com a consulta de arquivos disponíveis, que respondeu com sucesso e listou um arquivo de 21/12/2026.
- Teste da API com o formato real das respostas, de preferência com um DELJIT e um DELFOR. Parcial: a consulta de arquivos confirmou o formato da lista; faltam o download de um arquivo e a resposta com a conta sem arquivos.
- Liberação da saída HTTPS do servidor para a MGRNET.
- Conferência, no dicionário da Evog, de que os nomes de tabelas e campos acima estão livres.

A consulta à MGRNET sobre receber só DELJIT deixou de ser necessária: o DELFOR também gera pedido, e os arquivos de atraso são descartados pela própria integração.

## 19. Principais decisões registradas

O histórico completo (DEF-001 a DEF-061) está no plano de implementação, seção "Revisões".

| Tema | Decisão | Ref. |
|---|---|---|
| Fluxo geral | Verificar novos arquivos → baixar → marcar como recebido → processar → gerar Pedido de Venda | DEF-001, DEF-028 |
| Tipo de programação | DELJIT e DELFOR geram pedido, com as mesmas regras e as mesmas posições do layout; atraso é desconsiderado | DEF-039 (substitui a DEF-016), DEF-026 |
| Quantidade | Coluna Quantidade (campo 29) | DEF-003 |
| Entrega cancelada | A linha com quantidade zero é o cancelamento da entrega: a integração não altera o pedido e informa no monitor o pedido, a OP vinculada e a quantidade produzida, marcando o arquivo (Inf. PCP), até a Evog eliminar o saldo e o PCP tratar a OP; sem pedido ou com o item já faturado por completo, só uma observação. O arquivo só com entregas zeradas fica Integrado | DEF-056 (substitui a DEF-017), DEF-057 |
| Entrega que deixa de vir no arquivo | A integração não identifica nem cancela a entrega que o cliente deixa de mandar, sem indicação; a Evog elimina o pedido pelo processo normal | DEF-059 |
| Novo arquivo | Altera a quantidade do pedido gerado pela integração com o mesmo cliente, produto e data, salvo OP em aberto, seja o arquivo DELFOR ou DELJIT; qualquer diferença (outra data, por exemplo) gera pedido novo; pedidos manuais não são alterados | DEF-041 (substitui a DEF-004), DEF-043, DEF-036 |
| Ordem de Produção | Verificada no pedido + item que seria alterado, só quando a quantidade muda. Só a OP em aberto impede a alteração: o pedido não é alterado, e o monitor mostra a OP a excluir (sem produção) ou a encerrar (com produção), a quantidade da OP, a do novo EDI, a produzida e a ação do PCP; o arquivo é reprocessado depois, e a OP nova é aberta pelo PCP depois do reprocessamento. OP já encerrada: o pedido é alterado, a ação vai como informação no Resultado, e o arquivo fica marcado no monitor (Inf. PCP). A ação usa os totais do item, a quantidade atual da OP e as peças boas, sem a perda. A integração não mexe nas OPs | DEF-041, DEF-045, DEF-049 a DEF-053, DEF-055 |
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
| Entregas que não são alteradas como as demais | Dois pedidos para a mesma entrega: erro e ajuste manual; entrega faturada: a quantidade do arquivo é o total da entrega, menos que o faturado dá erro, e a entrega faturada por completo volta a ter saldo (`MV_ALTPED` = `S`); resíduo eliminado: pedido novo | DEF-048, DEF-055 |
| Cadastros | Cadastros corretos são requisito; demais campos do pedido seguem o cadastro | DEF-030, DEF-035 |
| Monitor | Protótipo de tela em texto, com campos, operações e status (seção 6.8), para a próxima revisão da MIT044; coluna **Inf. PCP** e filtro pronto **Informação ao PCP** para os arquivos com informação ao PCP, até o PCP escolher **Informação tratada**, que pode ser desfeita (**Desfazer informação tratada**); o arquivo tratado mostra **Tratada** na coluna Inf. PCP | DEF-040, DEF-053, DEF-054, DEF-058, DEF-060 |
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
| OP | Ordem de Produção (tabela SC2). A OP em aberto vinculada a um item do pedido impede a alteração da quantidade desse item pela integração |
| OP em aberto | OP que não foi excluída nem encerrada. No Protheus, a OP é encerrada no apontamento de toda a produção ou pela opção de encerramento; a OP que já tem produção não pode ser excluída, só encerrada |
| OP complementar | Termo do quadro recebido: OP adicional para a quantidade que passa da OP original. No monitor, a produção que falta vai sempre para uma OP nova |
| OP nova | OP aberta manualmente pelo PCP, depois do reprocessamento, para a quantidade que falta produzir |
| Ação do PCP | Orientação mostrada no monitor quando a OP em aberto impede a alteração do pedido, ou como informação quando o item só tem OP encerrada: produzir em OP nova, encerrar a OP ou manter a sobra em estoque (seção 6.9) |
| Informação ao PCP | Bloco do Resultado com a OP encerrada, as quantidades e a ação do PCP, registrado quando o pedido é alterado e o item só tem OP encerrada, ou com o pedido, as OPs e a produção da entrega cancelada (seção 6.11); não muda o status do arquivo, que fica marcado na coluna Inf. PCP até a informação ser tratada |
| Entrega cancelada | Entrega que vem no arquivo com quantidade zero. A integração não altera o pedido: informa no monitor o pedido, a OP vinculada e a quantidade produzida, ou só registra uma observação quando não há pedido com saldo (seção 6.11) |
| Inf. PCP | Coluna da lista do monitor: **Sim** no arquivo que tem informação ao PCP ainda não tratada e **Tratada** depois da opção Informação tratada, em qualquer status; o filtro pronto **Informação ao PCP** mostra só os arquivos com Sim |
| Informação tratada | Opção do monitor com que o PCP indica que seguiu a ação da informação ao PCP: troca a marcação Inf. PCP por Tratada e registra no Resultado quem tratou |
| Desfazer informação tratada | Opção do monitor que volta a marcação Inf. PCP de Tratada para Sim, quando a informação foi marcada como tratada por engano; registra no Resultado quem desfez |
| Histórico de alterações | Registro de cada alteração de quantidade num pedido da integração, feita pela integração ou manualmente na MATA410 (tabela ZZ5), consultado na MATA410 |
| Tipo EDI | Campo do pedido que mostra se ele foi gerado por um DELFOR ou por um DELJIT |

## 21. Referências

- `Docs/feature-integracao-mgr-1.md` — plano de implementação (v1.21), com requisitos, tarefas, testes e histórico de decisões.
- `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf` — contrato das APIs da MGRNET.
- `Docs/Layouts_Completo_Jun2026v1.pdf` — layouts da MGRNET (seção 5.1).
- `Docs/Layouts_Jan2024v1 - 5.3 - Planilha - Detalhamento - DELJIT^MDELFOR LIQ.xlsx` — detalhamento do layout 5.3 enviado pela MGR, com a orientação sobre cancelamento de entregas (aba "Estrutura - Detalhes"; PEND-030, respondida em 22/12/2026).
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
| 1.5 | 21/12/2026 | Alteração de pedido com OP em aberto (DEF-049): o arquivo não é processado, o pedido não é alterado, e o monitor informa que é necessário excluir a OP, com a OP, a quantidade da OP, a do novo EDI, a já produzida e a ação do PCP, conforme o quadro recebido (seção 6.9; protótipo na seção 6.8). Só a OP em aberto impede a alteração: a OP encerrada deixa de impedir. Novas pendências PEND-036 (OP que já tem produção não pode ser excluída) e PEND-037 (OP já encerrada quando o arquivo chega). Base: plano v1.11 |
| 1.6 | 21/12/2026 | Respostas de 21/12/2026: a OP que já tem produção é encerrada, e não excluída, e a OP encerrada libera o reprocessamento; sem produção, a ação é "Produzir" a quantidade nova; com produção menor que a nova, o PCP encerra a OP, reprocessa o arquivo e abre uma OP nova com o que falta (PEND-036, DEF-050); a OP já encerrada quando o arquivo chega gera informação ao PCP no Resultado, sem erro (PEND-037, DEF-051). Abertura, exclusão e encerramento de OPs ficam com o PCP, sem automação. Protótipo da seção 6.8 com a OP para encerramento e um exemplo de informação ao PCP. Nova pendência PEND-038 (informação ao PCP em arquivo integrado). Base: plano v1.12 |
| 1.7 | 22/12/2026 | Respostas de 22/12/2026: confirmadas a "OP nova", as regras de exclusão e encerramento da OP em aberto e a ordem no PCP (DEF-052); aceita a PEND-038 (DEF-053): novo campo **Inf. PCP** (`ZZ0_INFPCP`), coluna na lista e filtro pronto **Informação ao PCP** no monitor, sem mudar o status. Protótipo da seção 6.8 com a nova coluna, o novo filtro, a lista filtrada e o campo na pasta Arquivo; rotina diária do PCP (seção 7); monitor no menu do PCP (seções 11 e 14). Novas regras a confirmar na seção 18 (marcação não retirada; marcação em qualquer status). Base: plano v1.13 |
| 1.8 | 22/12/2026 | Resposta de 22/12/2026 às regras da marcação (DEF-054): nova opção **Informação tratada** no monitor, com que o PCP retira a marcação depois de seguir a ação; o Resultado registra quem tratou, e o reprocessamento com informação nova marca o arquivo de novo; confirmada a marcação em qualquer status. Protótipo da seção 6.8 com o novo botão, a Tela 5 e o Resultado depois da opção; rotina diária do PCP (seção 7) sem conferência por data. Novas regras a confirmar na seção 18 (quem pode usar a opção; sem desfazer). Base: plano v1.14 |
| 1.9 | 22/12/2026 | Respostas de 22/12/2026 (DEF-055): confirmadas as regras de OP com mais de uma OP no item (totais do item), do bloqueio só do grupo com OP em aberto e da quantidade da OP (atual, sem contar a perda como produzida), com exemplos na seção 6.9; confirmados o erro da entrega com menos que o faturado, em que a Evog confere a entrega com o cliente, e a verificação de OP na entrega com faturamento; definido o parâmetro `MV_ALTPED` = `S` (nova premissa P-17): a entrega faturada por completo que volta com quantidade maior altera o item. Atualizadas as seções 6.6, 6.9, 14 (conferência do parâmetro), 16 (dois pontos novos), 17, 18 e 19. Base: plano v1.15 |
| 1.10 | 22/12/2026 | Resposta da PEND-031 (DEF-056): a entrega com quantidade zero é o cancelamento da entrega; a integração não altera o pedido e informa no monitor o pedido, a OP vinculada e a quantidade produzida, marcando o arquivo na coluna Inf. PCP; sem pedido, ignora a linha e registra uma observação (nova seção 6.11 e premissa P-18). O arquivo só com entregas zeradas, como o `GM PED.txt`, fica **Integrado**, e o **Desconsiderado** fica só para o atraso. Protótipo da seção 6.8 com o `GM PED.txt` integrado, um segundo arquivo no filtro Informação ao PCP e os exemplos de entrega cancelada na pasta Resultado. Atualizadas as seções 1 a 4, 6.2, 6.4 a 6.6, 7, 9.1, 16, 17, 19 e 20. Novas regras a confirmar na seção 18. Base: plano v1.16 |
| 1.11 | 22/12/2026 | Confirmadas em 22/12/2026 as seis regras da entrega cancelada (DEF-057): a integração só informa, sem ação calculada; só a entrega com pedido com saldo marca o arquivo; o arquivo só com entregas zeradas fica **Integrado**; a falta de amarração Produto x Cliente é erro do grupo; a informação se repete enquanto o pedido tiver saldo. Atualizadas as seções 6.11, 18 (regras passadas para as respondidas) e 19. Base: plano v1.17 |
| 1.12 | 22/12/2026 | Respostas de 22/12/2026: confirmado que todos os usuários do monitor podem usar a opção **Informação tratada**, e aceita uma opção para desfazer (DEF-058): nova opção **Desfazer informação tratada**, e a coluna Inf. PCP passa a mostrar **Tratada** no arquivo tratado. Mantida a regra da entrega que deixa de vir no arquivo: a integração não a trata, e a Evog elimina o pedido pelo processo normal (PEND-030, DEF-059). Protótipo da seção 6.8 com a lista mostrando Tratada e a nova Tela 6. Atualizadas as seções 3, 6.5, 6.11, 7, 9.1, 11 e 16 a 21. Novas regras a confirmar na seção 18. Base: plano v1.18 |
| 1.13 | 22/12/2026 | Confirmadas em 22/12/2026 as duas regras do **Desfazer informação tratada** (DEF-060): o arquivo tratado mostra **Tratada** na coluna Inf. PCP, e o filtro continua só com os arquivos com Sim; o desfazer fica com todos os usuários do monitor, a qualquer momento e em qualquer status, e o Resultado registra quem desfez. Sem definição de negócio pendente; continuam as ações da Evog (seção 18). Atualizadas as seções 18 e 19. Base: plano v1.19 |
| 1.14 | 23/12/2026 | Correção de consistência, sem definição nova: no ponto "Demanda acumulada" (seção 16), o item totalmente faturado saiu da lista de itens que não podem ser alterados. Desde a DEF-055 (`MV_ALTPED` = `S`, premissa P-17), esse item é alterado quando volta com quantidade maior (seção 6.9; ex.: 1.040 faturadas e arquivo com 1.200 → item com 1.200, 160 a entregar). Atualizada a seção 16. Base: plano v1.20 |
| 1.15 | 23/12/2026 | Dados de acesso à MGRNET recebidos e validados (PEND-010, DEF-061): código da Evog `3566` e identificação `Client.3566.1` (seções 10, 14 e 18); usuário e senha não são registrados nesta documentação (seção 15). Continuam as demais ações da Evog. Base: plano v1.21 |

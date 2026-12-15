---
goal: Integração MGRNET x Protheus (Evog) — recepção de arquivos EDI via API e geração automática de Pedido de Venda (MATA410) a partir da programação diária (DELJIT) no layout 5.1
version: 1.6
date_created: 2026-12-12
last_updated: 2026-12-15
owner: Desenvolvimento Protheus — projeto Evog
status: 'Planned'
tags: [feature, integracao, edi, mgrnet, deljit, tlpp, job, schedule, startjob, mata410, execauto, tes-inteligente, multiempresa]
---

# Introduction

![Status: Planned](https://img.shields.io/badge/status-Planned-blue)

Este plano descreve a integração entre a API de recepção de arquivos da plataforma **MGRNET** e o ERP **Protheus** da Evog. A integração é composta por duas rotinas automáticas (Job + Schedule), desacopladas pela tabela customizada **ZZ0**. As duas rodam numa empresa/filial central (inicialmente empresa `01`, filial `01`), com ZZ0 e ZZ1 compartilhadas (DEF-018):

1. **Etapa 1 — `custom.evog.integracaoMGR.buscaArquivosMGR`**: lista os arquivos disponíveis (`GetFileInfo`), baixa cada arquivo (`GetFile`), grava o conteúdo base64 na ZZ0 com `ZZ0_STATUS = 'P'` e, somente após gravação confirmada, marca o arquivo como lido na MGR (`SetDocRead`).
2. **Etapa 2 — `custom.evog.integracaoMGR.processaPedidos`**: lê os registros pendentes da ZZ0, decodifica o base64 para texto (`ZZ0_TEXTO`) e interpreta o **layout 5.1 – Simplificado de Programação de Entregas**. Só a programação **diária (DELJIT, tipo de release 2)** gera pedido (DEF-016). As linhas são agrupadas por cliente (campo 6) e pedido do cliente (campo 11), e cada grupo vira um Pedido de Venda (DEF-014). O cliente é localizado por `A1_ZIDEDI`, e o pedido é incluído via `MSExecAuto` da `MATA410` numa thread aberta com `StartJob` na **empresa e filial produtora do cliente** (`A1_ZFILPRD`), com os produtos localizados pela amarração Produto x Cliente (SA7). Cada pedido gerado é registrado na tabela **ZZ1**. Resultado no arquivo: todos os grupos gerados → `ZZ0_STATUS = 'I'`; algum grupo com erro → `'E'`, com log em `ZZ0_RESULT`; arquivo que não gera pedido por regra (DELFOR, atraso ou sem quantidade) → `'D'`.

Fluxo resumido (equivalente ao diagrama `Docs/Fluxo.drawio`, exportado em `Docs/Fluxo.drawio.png`):

```text
[Schedule Etapa 1] -> GetFileInfo -> (há arquivos?) -não-> Fim
                                       |sim
                                       v
        para cada GUI: GUI já existe na ZZ0? -sim-> SetDocRead (recuperação) -> próxima GUI
                                       |não
                                       v
                       GetFile -> rc = "00"? -não-> log, NÃO chama SetDocRead -> próxima GUI
                                       |sim
                                       v
                       grava ZZ0 (STATUS=P) -> gravação confirmada? -não-> log, NÃO chama SetDocRead
                                       |sim
                                       v
                                   SetDocRead

[Schedule Etapa 2] -> ZZ0 com STATUS=P -> Decode64 -> ZZ0_TEXTO -> parse layout 5.1
 (empresa/filial    -> não é DELJIT ou não tem quantidade? -sim-> STATUS=D
  central)          -> agrupa as linhas por cliente (campo 6) + pedido do cliente (campo 11)
                    -> para cada grupo: já está na ZZ1? -sim-> próximo grupo
                       -> SA1 (central) por A1_ZIDEDI -> A1_ZFILPRD = empresa + filial
                       -> StartJob na empresa/filial produtora:
                            cliente (A1_ZIDEDI) -> pedido já existe na SC5? -> produtos (SA7)
                            -> preço/TES -> MSExecAuto MATA410 (op. 3) -> devolve JSON
                       -> sucesso: grava ZZ1 (empresa, filial, C5_NUM) | erro: acumula log
                    -> todos os grupos OK: STATUS=I | algum erro: STATUS=E, ZZ0_RESULT=log
```

Correspondência com o diagrama: "Verifica novos arquivos" / "Arquivos pendentes de download?" = `GetFileInfo` (sem arquivos, a execução termina e o Schedule tenta de novo no próximo ciclo); "Faz o download" / "Download correto?" = `GetFile` com até `GK_MGRTENT` tentativas e gravação confirmada na ZZ0 (se a falha persistir, o arquivo fica pendente na MGR para o próximo ciclo); "Marca arquivo como recebido" = `SetDocRead`; "Processa arquivo" / "Gera Pedido de Venda" = Etapa 2. No diagrama corrigido, a caixa da API ligada a "Faz o download" é o `GetFile`, e a ligada a "Marca arquivo como recebido" é o `SetDocRead` (DEF-028).

Fora do escopo deste plano: API de transmissão `UpLoadFile` (envio de ASN/DESADV), layouts 5.2/5.3/5.4/5.5, geração de pedido a partir de DELFOR (programação mensal) e de atraso (DEF-016) e substituição/eliminação de pedidos de programações anteriores (por definição, cada arquivo gera pedidos novos — DEF-004 e RISK-001).

## Revisões — definições recebidas da Evog

### Revisão 1.1 (14/12/2026)

| ID | Definição | Onde entrou no plano |
|---|---|---|
| DEF-001 | Fluxo geral conforme `Docs/Fluxo.drawio.png`: verificar novos arquivos → baixar → marcar como recebido → processar → gerar Pedido de Venda. | Introdução; REQ-001 a REQ-007 |
| DEF-002 | Campos de origem no pedido: `C5_ZIDZZ0` (= `ZZ0_ID`), `C5_ZGUI` (= `ZZ0_GUI`) e `C5_ZPEDIDO` (= campo 11 do layout, posições 076-087). O usuário não pode alterá-los. | DIC-003, REQ-016, seção 1.5, TASK-027, TASK-040 |
| DEF-003 | A quantidade do pedido é a coluna **Quantidade** da programação (campo 29). A Quantidade Acumulada (campo 23) não é usada. | REQ-018, seções 1.5 e 1.6 |
| DEF-004 | Um novo arquivo com o mesmo produto e a mesma data gera um **novo** Pedido de Venda, com a quantidade desse arquivo (campo 29). Pedidos anteriores não são alterados, consolidados nem eliminados. | REQ-017, RISK-001 |
| DEF-005 | `C6_ENTREG` = **Data** da programação (campo 27). | Seção 1.5 |
| DEF-006 | O layout 5.1 vale para todos os clientes. | CON-007 |
| DEF-007 | Cliente identificado pelo campo customizado `A1_ZIDEDI`, comparado com o Emitente da programação. Substitui `A1_ZMGRCLI` + `A1_ZMGRFAB` da v1.0. | DIC-003, seção 1.5 (valor definido pela DEF-011) |
| DEF-008 | O pedido é gerado (a `MATA410` é executada) na filial do campo customizado `A1_ZFILPRD` do cliente. | REQ-015 (ampliada pela DEF-013: empresa + filial) |
| DEF-009 | Produto identificado pelos campos customizados `B1_ZCODITE` (Código do Item) e `B1_ZANOITE` (Ano do Modelo). | **Substituída** pelas DEF-010 e DEF-012 |

### Revisão 1.2 (14/12/2026)

| ID | Definição | Responde | Onde entrou no plano |
|---|---|---|---|
| DEF-010 | O ano do modelo é desconsiderado: o produto é identificado só pelo código do item do cliente (campo 24). | PEND-001 | Seção 1.5, LAY-004 |
| DEF-011 | `A1_ZIDEDI` recebe o COMCODE do emitente, que vem no campo 6 do layout (ex.: `MZ7`). | PEND-002 | DIC-003, seção 1.5 |
| DEF-012 | O DE-PARA de produto é feito pela SA7 (Amarração Produto x Cliente, `A7_CODCLI` = campo 24). `B1_ZCODITE` e `B1_ZANOITE` não serão criados. | PEND-003 | Seção 1.5, TASK-026, ALT-006 |
| DEF-013 | `A1_ZFILPRD` grava **empresa e filial** onde o pedido é gerado. O compartilhamento das tabelas (SA1, SB1, SA7, DA0/DA1, SF4, SC5...) será definido durante a implantação do ERP. | PEND-004 | REQ-015, DIC-003, PAT-008, TASK-025 a TASK-028, DEP-008 |
| DEF-014 | Arquivo com mais de um pedido do cliente (campo 11) gera um Pedido de Venda para cada pedido. | PEND-005 | REQ-008, REQ-011, tabela ZZ1 |
| DEF-015 | Aceito o ponto de entrada `MT410CPY` para limpar os campos de origem na cópia de pedido. | PEND-006 | REQ-016, TASK-040 |
| DEF-016 | Só entram na integração arquivos de programação **diária (DELJIT)**, como `Docs/GM PED.txt` (campo 5 = `2`). | (nova) | REQ-010, CON-004, seção 1.4 (`GK_MGRTPRL`) |

### Revisão 1.3 (15/12/2026)

| ID | Definição | Responde | Onde entrou no plano |
|---|---|---|---|
| DEF-017 | Linha com quantidade zero é ignorada (confirma a REQ-009). Ainda não há DELJIT real com quantidades: vale o mapeamento do layout, e os testes usam as cópias da seção 6. | PEND-011 | REQ-009, seção 6 |
| DEF-018 | A importação via API pode rodar em qualquer empresa; inicialmente, empresa `01`, filial `01`. ZZ0 e ZZ1 são **compartilhadas**. Antes de virar pedido, o processamento abre a empresa/filial do `A1_ZFILPRD`. | PEND-012 | Introdução, seção 1.3 (SX2), REQ-006, REQ-015, CON-006, TASK-008, TASK-010, TASK-016, TASK-020, TASK-036, TEST-015, TEST-031 |
| DEF-019 | Regras comerciais: preço pela tabela do cliente (`A1_TABELA`), condição de pagamento do cliente (`A1_COND`), `C5_TIPO = "N"`, TES por parâmetro (`GK_MGRTES`) e quantidade na unidade de medida do produto (`B1_UM`), sem conversão da unidade do arquivo. | PEND-007 | Seção 1.5, RISK-008, ASSUMPTION-004, ASSUMPTION-005. A TES por parâmetro foi **substituída** pela DEF-021 |
| DEF-020 | Arquivo com mais de um cliente (campo 6) gera um pedido por cliente + pedido do cliente. | PEND-013 | REQ-008 |

### Revisão 1.4 (15/12/2026)

| ID | Definição | Responde | Onde entrou no plano |
|---|---|---|---|
| DEF-021 | TES pela **TES Inteligente** do Protheus (`MaTesInt`, regras da SFM) para todos os clientes, nacionais e de exportação. Substitui a TES por parâmetro da DEF-019: o `GK_MGRTES` deixa de existir. | PEND-016 | Seções 1.4 e 1.5, TASK-011, TASK-026, TASK-027, RISK-015, RISK-016, ALT-012, ALT-013, TEST-008, TEST-033, TEST-034 |
| DEF-022 | A importação roda num grupo de empresas por vez, hoje o `01`. SIGAMAT: empresa `01` — filiais `01` (EVOG MATRIZ, CNPJ 33.530.849/0001-26) e `02` (EVOG FILIAL, 33.530.849/0002-07); empresa `02` — filial `01` (EVOG INDUSTRIAL, 17.194.056/0001-27). `A1_ZFILPRD` recebe `0101`, `0102` ou `0201`. | PEND-017 | Seção 1.3, CON-008, DIC-003, TASK-010, TASK-038, TEST-022, TEST-035, ASSUMPTION-009 |
| DEF-023 | A data de entrega é a do arquivo, mesmo quando anterior à data do processamento. | PEND-018 | Seção 1.5, ASSUMPTION-010, TEST-032 |
| DEF-024 | O pedido é incluído **sem liberação**; a liberação segue o processo normal da Evog. | PEND-019 | Seção 1.5, TASK-027, TASK-028, RISK-017, TEST-003 |
| DEF-025 | O pedido do cliente (campo 11) também é gravado em `C6_PEDCLI`. | PEND-014 | Seção 1.5 |
| DEF-026 | Se a MGR não puder enviar só DELJIT, os DELFOR e os arquivos de atraso continuam sendo baixados e descartados com status `D`. A ZZ0 ganha um campo com o tipo do arquivo (DELJIT ou DELFOR). | PEND-015 | Seção 1.3 (`ZZ0_TPARQ`), DIC-001, REQ-010, TASK-001, TASK-008, TASK-013, TEST-003, TEST-017 |
| DEF-027 | A hora de entrega não é gravada. | PEND-008 | Seção 1.5, ASSUMPTION-006 |
| DEF-028 | Rótulo do diagrama corrigido em `Docs/Fluxo.drawio`: a caixa ligada a "Marca arquivo como recebido" é o `SetDocRead`. | PEND-009 | Introdução |
| DEF-029 | Aceitas as decisões técnicas da v1.3: trava global nas duas etapas (`lockByName` sem empresa e sem filial) e `ZZ0_FILIAL`/`ZZ1_FILIAL` em branco. | (v1.3) | Seção 1.3, CON-006, TASK-016, TASK-020 |

### Revisão 1.5 (15/12/2026)

| ID | Definição | Responde | Onde entrou no plano |
|---|---|---|---|
| DEF-030 | TES Inteligente com **uma única operação** para todos os pedidos EDI, configurável por filial (`GK_MGROPER`). Sem TES reserva: sem regra na SFM, o pedido não é gerado e o arquivo vai para erro. O código da operação e as regras de `0101`, `0102` e `0201` são definidos pelo fiscal, e **cadastros corretamente preenchidos são requisito** da Evog. | PEND-020 | CON-009, RISK-016 |
| DEF-031 | Pedido em real (moeda 1), também para clientes de exportação. A Evog **não usará o SIGAEEC**: os pedidos de exportação também são gerados pela integração. | PEND-021 | Seção 1.5 (`C5_MOEDA`), TASK-027, ALT-016 |
| DEF-032 | Um cliente, uma empresa/filial produtora (`A1_ZFILPRD`). Na empresa central, a SA1 serve só de DE-PARA; o cadastro do cliente (inclusive o bloqueio) é verificado na empresa que produz. | PEND-022 | Seção 1.5, TASK-025, TASK-026, ALT-015, TEST-036, TEST-037 |
| DEF-033 | Erros acompanhados **só pelo monitor**, sem aviso por e-mail. | PEND-023 | REQ-014, ALT-014 |
| DEF-034 | Aceitas as decisões técnicas da v1.4: campo `ZZ0_TPARQ` (`1=DELFOR;2=DELJIT;3=Atraso`, gravado na inclusão) e pergunta `MTA410` MV_PAR01 forçada para `2`, com `C6_QTDLIB = 0`, no ExecAuto. | (v1.4) | Seção 1.3, TASK-013, TASK-027, TASK-028, RISK-017 |

### Revisão 1.6 (15/12/2026)

| ID | Definição | Responde | Onde entrou no plano |
|---|---|---|---|
| DEF-035 | Os campos do pedido que a integração não envia seguem o padrão do cadastro: inicializadores e gatilhos do dicionário, a partir do cliente e do produto. | PEND-024 | Seção 1.5, CON-009 |
| DEF-036 | Arquivo reenviado gera pedidos mesmo assim: a MGR garante que cada pedido seja enviado uma única vez. | PEND-025 | REQ-017, RISK-018, ALT-017 |
| DEF-037 | Um cliente/loja por COMCODE. | PEND-026 | ASSUMPTION-003 |
| DEF-038 | Mantidos: Schedules a cada 15 minutos, 3 tentativas por chamada à API (`GK_MGRTENT`) e reprocessamento de erro só manual, pelo monitor. | PEND-027 | Seção 1.4, TASK-036, ALT-007, ASSUMPTION-008 |

As pendências que continuam abertas estão na **seção 9**.

## 1. Requirements & Constraints

### 1.1 Requisitos funcionais

- **REQ-001**: A Etapa 1 deve ser implementada no fonte `custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` e ser executável por Job (`u_jBuscaArquivosMGR`) e por Schedule (`u_sBuscaArquivosMGR`).
- **REQ-002**: A Etapa 1 chama `GetFileInfo` uma vez por execução. Para cada item do array `body` chama `GetFile` com o `gui` do item, grava a ZZ0 e, em caso de sucesso, chama `SetDocRead` com o mesmo `gui`.
- **REQ-003**: `SetDocRead` só pode ser chamada quando as três condições forem verdadeiras: (a) `GetFile` retornou `rc = "00"`; (b) o `body` do `GetFile` não está vazio; (c) a gravação na ZZ0 foi confirmada pela releitura do registro (TASK-015). Em qualquer outro caso, `SetDocRead` não é chamada e o arquivo continua pendente na MGR para novo download.
- **REQ-004**: Antes de chamar `GetFile`, a Etapa 1 verifica se o `gui` já existe na ZZ0 (índice 2: `ZZ0_FILIAL+ZZ0_GUI`). Se existir, não baixa nem inclui de novo e chama apenas `SetDocRead`. Isso recupera o caso "gravação OK + `SetDocRead` falhou" da execução anterior.
- **REQ-005**: A Etapa 2 deve ser implementada no fonte `custom.evog.integracaoMGR.processaPedidos.tlpp` e ser executável por Job (`u_jProcessaPedidos`), por Schedule (`u_sProcessaPedidos`) e por chamada direta `u_processaPedidos( cIdZZ0 )` (reprocessamento pelo monitor).
- **REQ-006**: A Etapa 2 seleciona os registros com `ZZ0_STATUS = 'P'` (`ZZ0_FILIAL = FWxFilial( "ZZ0" )`, em branco porque a ZZ0 é compartilhada — DEF-018), ordenados por `ZZ0_DATA, ZZ0_DATINC, ZZ0_HRINC, R_E_C_N_O_` (programações mais antigas primeiro). Se `cIdZZ0` for informado, processa somente o registro com `ZZ0_ID = cIdZZ0` e `ZZ0_STATUS IN ('P','E')`.
- **REQ-007**: Para cada registro, a Etapa 2 executa, nesta ordem: (1) `Decode64( ZZ0_BASE64 )` gravado em `ZZ0_TEXTO`; (2) parse do layout 5.1 e filtros (REQ-009, REQ-010); (3) agrupamento por cliente + pedido do cliente (REQ-008); (4) para cada grupo, idempotência (REQ-011), roteamento para a empresa/filial produtora e, numa thread aberta nessa empresa/filial, validações, DE-PARA e `MSExecAuto` da `MATA410` com opção 3 (inclusão) (REQ-015); (5) gravação do resultado na ZZ1 e na ZZ0.
- **REQ-008**: Granularidade (DEF-014, DEF-020): as linhas válidas de um arquivo são agrupadas por código do cliente (campo 6) + pedido do cliente (campo 11), e **cada grupo gera um Pedido de Venda** (1 SC5), com 1 item SC6 por linha do grupo. Um registro ZZ0 pode gerar vários pedidos, e cada um é registrado na ZZ1. Arquivo com mais de um cliente segue a mesma regra: um pedido por cliente + pedido do cliente (DEF-020).
- **REQ-009**: Linhas com quantidade de entrega (campo 29) menor ou igual a zero são ignoradas (DEF-017). Arquivo sem nenhuma linha válida termina com `ZZ0_STATUS = 'D'` e `ZZ0_RESULT = "Arquivo sem quantidades a programar"` — é o caso do próprio `GM PED.txt`.
- **REQ-010**: Só a programação diária gera pedido (DEF-016): o tipo de release (campo 5) é filtrado pelo parâmetro `GK_MGRTPRL`, com default `"2"` (DELJIT). Arquivo com tipo de release fora do parâmetro (`1` = DELFOR, `3` = Atraso) termina com `ZZ0_STATUS = 'D'` e `ZZ0_RESULT = "Tipo de release <x> não configurado para gerar pedido (GK_MGRTPRL)"`. O tipo do arquivo fica gravado em `ZZ0_TPARQ` desde a inclusão e aparece no monitor (DEF-026).
- **REQ-011**: Idempotência por grupo, em duas camadas. (1) Na empresa/filial central, antes de abrir a thread, a Etapa 2 procura o grupo na ZZ1 (`ZZ1_IDZZ0 + ZZ1_CODCLI + ZZ1_PEDCLI`); se existir, o grupo já foi gerado. (2) Na thread da empresa produtora, antes do ExecAuto, procura na SC5 de todas as filiais dessa empresa um pedido com `C5_ZIDZZ0 = ZZ0_ID`, `C5_ZPEDIDO` = pedido do cliente, `C5_CLIENTE`/`C5_LOJACLI` do cliente e `D_E_L_E_T_ = ' '`; se existir, devolve esse pedido sem novo ExecAuto, e a central grava a ZZ1. A camada 2 cobre a queda entre o commit da `MATA410` e a gravação da ZZ1.
- **REQ-012**: As inconsistências de validação são acumuladas por grupo (cliente, empresa/filial produtora, produtos, preços, TES) e gravadas juntas em `ZZ0_RESULT`. O ExecAuto de um grupo só é executado se o grupo não tiver nenhuma inconsistência, e um grupo com erro não impede os demais. Erros de layout (LAY-001/LAY-003) impedem o arquivo inteiro. O `ZZ0_STATUS` final é `I` se todos os grupos tiverem pedido (gerado agora ou antes) e `E` se algum falhar; no reprocessamento, só os grupos sem pedido são gerados (REQ-011).
- **REQ-013**: Toda mensagem gravada em `ZZ0_RESULT` é acrescentada ao conteúdo anterior no formato `fwTimeStamp( 2 ) + CRLF + mensagem + CRLF` (histórico preservado), e toda finalização de processamento atualiza `ZZ0_DTPROC = Date()` e `ZZ0_HRPROC = Time()`.
- **REQ-014** (recomendado, fora da especificação original): monitor `custom.evog.integracaoMGR.monitor.tlpp` (FWMBrowse da ZZ0 com legendas P/I/E/D, visualização com os pedidos da ZZ1, Reprocessar registros `E` e Importar arquivo manualmente para contingência e testes). O monitor é o único canal de acompanhamento dos erros: não há aviso por e-mail nem outra notificação (DEF-033).
- **REQ-015**: Cada pedido é incluído na **empresa e filial** gravadas em `A1_ZFILPRD` do cliente (DEF-013). A Etapa 2 roda na empresa/filial central (CON-006; inicialmente `01`/`01` — DEF-018), onde ficam ZZ0 e ZZ1, e não troca `cEmpAnt`/`cFilAnt` na própria thread: para cada grupo, chama `StartJob` com espera (`lWait = .T.`) de uma função que abre o ambiente da empresa/filial produtora (`RpcSetType( 3 )` + `RpcSetEnv`), valida, executa o ExecAuto e devolve o resultado em JSON (PAT-008). `A1_ZFILPRD` vazio ou que não exista no SIGAMAT (`FWFilExist( <empresa>, <filial> )`) = inconsistência `Cliente <cod>/<loja> sem empresa/filial produtora válida (A1_ZFILPRD)`.
- **REQ-016**: `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` são somente leitura para o usuário (`X3_VISUAL = 'V'`) e preenchidos apenas pela Etapa 2, no `aCabec` do ExecAuto (DEF-002). A cópia de pedido da `MATA410` não leva esses valores para o pedido novo (DEF-015, TASK-040).
- **REQ-017**: Cada arquivo processado gera pedidos novos, mesmo que já exista pedido com o mesmo cliente, produto e data de entrega (DEF-004). A Etapa 2 não consulta, altera nem elimina pedidos de arquivos anteriores; a única checagem contra a SC5 é a de idempotência do próprio arquivo (REQ-011). Não há checagem de arquivo reenviado: a MGR garante que cada programa seja enviado uma única vez (DEF-036).
- **REQ-018**: Quantidade do item = campo 29 (Quantidade da entrega). O campo 23 (Quantidade acumulada) é lido pelo parser e não é usado (DEF-003).
- **REQ-019**: Status da ZZ0: `P` = Pendente; `I` = Integrado (todos os pedidos do arquivo gerados); `E` = Erro (reprocessável pelo monitor); `D` = Desconsiderado (arquivo que, por regra, não gera pedido — REQ-009 e REQ-010 —, não reprocessável).

### 1.2 Contrato da API MGRNET

Fonte: `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf`.

| Método | URL | Request body (JSON) | Response OK | Response erro |
|---|---|---|---|---|
| GetFileInfo | `https://api.mgrnet.com.br/getfileinfo` | `{"usr","psw","version"}` | `{"rc":"00","body":[{date,dll,empresa,filename,gui,sender,size,subject}, ...]}` | `{"rc":"99","body":"<descrição>"}` |
| GetFile | `https://api.mgrnet.com.br/getfile` | `{"usr","psw","gui","version"}` | `{"rc":"00","body":"<arquivo em base64>"}` | `{"rc":"99","body":"<descrição>"}` |
| SetDocRead | `https://api.mgrnet.com.br/setdocread` | `{"usr","psw","gui","version"}` | `{"rc":"00","body":"OK"}` | `{"rc":"99","body":"<descrição>"}` |

- **API-001**: Todas as chamadas são `POST` com header `Content-Type: application/json`.
- **API-002**: `version` = conteúdo do parâmetro `GK_MGRVER`, no formato `Client.<CODI>.1`, em que `<CODI>` é o código da empresa Evog na MGRNET. O PDF grafa ora `Client.COD.1`, ora `Client.CODI.1`; o valor exato é confirmado na TASK-002.
- **API-003**: `rc = "00"` indica sucesso. `rc = "99"` indica erro, com a descrição em `body`. Em erro de transporte (HTTP fora de 2xx) ou `rc = "99"`, a chamada é repetida até `GK_MGRTENT` vezes no total (default 3); persistindo o erro, registra no console e segue o fluxo de erro definido em REQ-003.
- **API-004**: O PDF mostra as respostas com aspas simples (`{'rc':'00', ...}`), o que não é JSON válido. O parser deve: (1) tentar `JsonObject():fromJson( cResult )`; (2) se o retorno não for `Nil`, tentar de novo com `StrTran( cResult, "'", '"' )`; (3) se falhar outra vez, tratar como erro `Resposta inválida da API`. O formato real é confirmado na TASK-002.
- **API-005**: Campos do `GetFileInfo` usados: `date` (C8 AAAAMMDD), `empresa` (C4), `filename` (C128), `gui` (C13), `sender` (C80), `size` (inteiro, até 10 dígitos), `subject` (C128). O campo `dll` está descontinuado e é ignorado.

### 1.3 Dicionário — tabelas ZZ0 e ZZ1 (novas) e campos em tabelas-padrão

SX2: alias `ZZ0`, descrição `Arquivos EDI MGRNET`, modo de compartilhamento **Compartilhado** (`X2_MODO`, `X2_MODOUN` e `X2_MODOEMP` = `C` — DEF-018; `ZZ0_FILIAL` fica em branco), `X2_UNICO = ZZ0_FILIAL+ZZ0_ID`. O compartilhamento vale para as filiais do grupo de empresas onde a importação roda — hoje, as filiais `01` e `02` da empresa `01` (DEF-022, CON-008).

| Campo | Tipo | Tam | Dec | Título (≤12) | Descrição (≤25) | Conteúdo / origem |
|---|---|---|---|---|---|---|
| ZZ0_FILIAL | C | SXG 033 | 0 | Filial | Filial do Sistema | `FWxFilial( "ZZ0" )` (em branco: tabela compartilhada) |
| ZZ0_ID | C | 36 | 0 | ID | ID do registro | `FWUUIDV4()` na inclusão |
| ZZ0_DATA | D | 8 | 0 | Data Msg | Data da mensagem MGR | `date` do GetFileInfo, via `SToD()` |
| ZZ0_EMPMGR | C | 4 | 0 | Empresa MGR | Cod. empresa MGRNET | `empresa` |
| ZZ0_ARQUIV | C | 128 | 0 | Arquivo | Nome do arquivo | `filename` |
| ZZ0_GUI | C | 13 | 0 | GUI | ID do arquivo MGRNET | `gui` |
| ZZ0_SENDER | C | 80 | 0 | Remetente | Originador MGRNET | `sender` |
| ZZ0_TAMANH | N | 10 | 0 | Tamanho | Tamanho em bytes | `size` |
| ZZ0_ASSUNT | C | 128 | 0 | Assunto | Assunto da mensagem | `subject` (ver ASSUMPTION-007) |
| ZZ0_BASE64 | M | 10 | 0 | Base64 | Conteudo em base64 | `body` do GetFile |
| ZZ0_DATINC | D | 8 | 0 | Dt Inclusao | Data de inclusao | `Date()` |
| ZZ0_HRINC | C | 8 | 0 | Hr Inclusao | Hora de inclusao | `Time()` (HH:MM:SS) |
| ZZ0_DTPROC | D | 8 | 0 | Dt Process. | Data de processamento | `Date()` (REQ-013) |
| ZZ0_HRPROC | C | 8 | 0 | Hr Process. | Hora de processamento | `Time()` (REQ-013) |
| ZZ0_STATUS | C | 1 | 0 | Status | Status processamento | Combo `P=Pendente;I=Integrado;E=Erro;D=Desconsiderado`, inicializador `"P"` (REQ-019) |
| ZZ0_TPARQ | C | 1 | 0 | Tipo Arquivo | Tipo do arquivo EDI | Combo `1=DELFOR;2=DELJIT;3=Atraso` — campo 5 (tipo de release) da primeira linha do conteúdo, gravado na inclusão (TASK-013); em branco se o conteúdo não trouxer tipo válido (DEF-026) |
| ZZ0_TEXTO | M | 10 | 0 | Conteudo | Conteudo em texto | `Decode64( ZZ0_BASE64 )` |
| ZZ0_RESULT | M | 10 | 0 | Resultado | Log de processamento | Mensagens de erro/sucesso (REQ-013) |

`ZZ0_PEDIDO` e `ZZ0_FILPED` (v1.0/v1.1) saem da ZZ0: um arquivo pode gerar vários pedidos (DEF-014), registrados na ZZ1.

SX2: alias `ZZ1`, descrição `Pedidos gerados EDI MGR`, modo de compartilhamento **Compartilhado** (como a ZZ0 — DEF-018), `X2_UNICO = ZZ1_FILIAL+ZZ1_IDZZ0+ZZ1_CODCLI+ZZ1_PEDCLI`. Uma linha por pedido gerado, no mesmo grupo de empresas da ZZ0.

| Campo | Tipo | Tam | Dec | Título (≤12) | Descrição (≤25) | Conteúdo / origem |
|---|---|---|---|---|---|---|
| ZZ1_FILIAL | C | SXG 033 | 0 | Filial | Filial do Sistema | `FWxFilial( "ZZ1" )` (em branco: tabela compartilhada) |
| ZZ1_IDZZ0 | C | 36 | 0 | ID Arquivo | ID do registro ZZ0 | `ZZ0_ID` |
| ZZ1_CODCLI | C | 14 | 0 | Cod.Cli EDI | Cod. cliente no EDI | Campo 6 do grupo |
| ZZ1_PEDCLI | C | 12 | 0 | Pedido EDI | Pedido do cliente no EDI | Campo 11 do grupo (pode ser vazio) |
| ZZ1_EMPPED | C | 2 | 0 | Emp. Pedido | Empresa do pedido gerado | Empresa de `A1_ZFILPRD` |
| ZZ1_FILPED | C | SXG 033 | 0 | Fil. Pedido | Filial do pedido gerado | `C5_FILIAL` devolvido pela thread |
| ZZ1_PEDIDO | C | 6 | 0 | Pedido | Pedido de venda gerado | `C5_NUM` devolvido pela thread |
| ZZ1_DATINC | D | 8 | 0 | Dt Inclusao | Data de inclusao | `Date()` |
| ZZ1_HRINC | C | 8 | 0 | Hr Inclusao | Hora de inclusao | `Time()` (HH:MM:SS) |

- **DIC-001**: Campos em browse (`X3_BROWSE = 'S'`): na ZZ0, `ZZ0_STATUS`, `ZZ0_TPARQ`, `ZZ0_DATA`, `ZZ0_ARQUIV`, `ZZ0_GUI`, `ZZ0_DATINC` e `ZZ0_HRINC`; na ZZ1, `ZZ1_PEDCLI`, `ZZ1_EMPPED`, `ZZ1_FILPED` e `ZZ1_PEDIDO`. Todos os campos das duas tabelas são visualizados (`X3_VISUAL = 'V'`), porque elas só são alimentadas por rotina.
- **DIC-002**: Índices (SIX):

| Tabela | Ordem | Chave | Descrição |
|---|---|---|---|
| ZZ0 | 1 | `ZZ0_FILIAL+ZZ0_ID` | Filial + ID |
| ZZ0 | 2 | `ZZ0_FILIAL+ZZ0_GUI` | Filial + GUI |
| ZZ0 | 3 | `ZZ0_FILIAL+ZZ0_STATUS+DTOS(ZZ0_DATA)` | Filial + Status + Data Msg |
| ZZ1 | 1 | `ZZ1_FILIAL+ZZ1_IDZZ0+ZZ1_CODCLI+ZZ1_PEDCLI` | Filial + ID Arquivo + Cliente + Pedido EDI |
| ZZ1 | 2 | `ZZ1_FILIAL+ZZ1_EMPPED+ZZ1_FILPED+ZZ1_PEDIDO` | Filial + Empresa + Filial + Pedido |

- **DIC-003**: Campos novos em tabelas-padrão (revisão 1.2 — `B1_ZCODITE` e `B1_ZANOITE` da v1.1 não serão criados: DEF-010 e DEF-012):

| Campo | Tipo | Tam | Título (≤12) | Descrição (≤25) | Visual | Finalidade |
|---|---|---|---|---|---|---|
| A1_ZIDEDI | C | 14 | Cod.Cli EDI | Cod. cliente no EDI MGR | A | DE-PARA do cliente: COMCODE do emitente, comparado com o campo 6 do layout 5.1 (ex.: `MZ7`) — DEF-011 |
| A1_ZFILPRD | C | 2 + tamanho da filial (4 na Evog) | Emp/Fil Prod | Emp/filial geracao pedido | A | Empresa (`M0_CODIGO`, 2 posições) + filial (`M0_CODFIL`) onde o pedido é gerado (DEF-013, REQ-015): `0101`, `0102` ou `0201` (DEF-022). O update calcula o tamanho com `Len( cEmpAnt ) + FWSizeFilial()`. Validação `Vazio() .Or. FWFilExist( Left( M->A1_ZFILPRD, Len( cEmpAnt ) ), SubStr( M->A1_ZFILPRD, Len( cEmpAnt ) + 1 ) )` |
| C5_ZIDZZ0 | C | 36 | ID EDI MGR | ID registro ZZ0 origem | V | Rastreabilidade e idempotência (REQ-011) |
| C5_ZGUI | C | 13 | GUI EDI MGR | ID arquivo EDI na MGR | V | `ZZ0_GUI` do arquivo de origem; vazio na importação manual (TASK-034) |
| C5_ZPEDIDO | C | 12 | Pedido EDI | Pedido do cliente no EDI | V | Campo 11 do layout 5.1 (posições 076-087); vazio quando o arquivo não traz pedido |

Os campos da SC5 ficam com `X3_VISUAL = 'V'` (REQ-016). Na build de referência do framework (`Framework\Lib912\PROTHEUS\msautopr.prw`, função `EnchAuto`), o ExecAuto avalia apenas `X3_VALID`/`X3_VLDUSER` de cada campo informado, e não `X3_VISUAL` nem `X3_WHEN`; por isso o preenchimento pelo `aCabec` deve funcionar mesmo com o campo bloqueado na tela. Confirmar na build da Evog com o TEST-023.

Os campos da SA1 e da SC5 precisam existir em todas as empresas envolvidas: na empresa central (SA1, para localizar o cliente e ler `A1_ZFILPRD`) e em cada empresa produtora (SA1 e SC5, onde o pedido é gravado). Por isso o `UPDMGR01` é executado em todas elas (TASK-010).

- **DIC-004**: Nenhum índice novo nas tabelas-padrão. As buscas por `A1_ZIDEDI` e `C5_ZIDZZ0` são feitas por SQL (`FWExecStatement`); a SA7 usa o índice-padrão 3 (`A7_FILIAL+A7_CLIENTE+A7_LOJA+A7_CODCLI`, o mesmo usado pela `MATA411`). Se a SC5 for grande, avaliar na homologação um índice SIX customizado (com `NICKNAME`) contendo `C5_ZIDZZ0`.

### 1.4 Parâmetros (SX6)

| Parâmetro | Tipo | Default | Descrição |
|---|---|---|---|
| GK_MGRURL | C | `https://api.mgrnet.com.br` | URL base da API MGRNET (permite apontar para mock em testes) |
| GK_MGRUSR | C | (vazio) | Usuário na plataforma MGRNET |
| GK_MGRPSW | C | (vazio) | Senha na plataforma MGRNET (ver SEC-001 e RISK-003) |
| GK_MGRVER | C | (vazio) | Valor do atributo `version` (`Client.<CODI>.1`) |
| GK_MGRTENT | N | 3 | Total de tentativas por chamada de API (API-003, DEF-038) |
| GK_MGRTPRL | C | `2` | Tipos de release que geram pedido (1=DELFOR, 2=DELJIT, 3=Atraso). Default só DELJIT (DEF-016) |
| GK_MGROPER | C | (vazio) | Tipo de operação da TES Inteligente (consulta `DJ`, a mesma do `FM_TIPO`), gravado em `C6_OPER` e usado na `MaTesInt` para obter a `C6_TES` (DEF-021). Lido na empresa/filial produtora pela thread da PAT-008, o que permite operação diferente por empresa e por filial (`X6_FIL`); vazio = inconsistência de validação |
| GK_MGRLOG | C | `\mgr\logs\` | Diretório no servidor para logs de exceção (errorHandling) |
| GK_MGRIMP | C | `\mgr\import\` | Diretório no servidor para importação manual (monitor) |

O prefixo `GK_` segue o padrão dos projetos de referência (`GK_RDSTTKN`, `GK_ONSUPTE`). Os parâmetros são lidos na empresa/filial central, exceto `GK_MGROPER`, lido na produtora. Como o SX6 é por empresa, o update cria os parâmetros em todas as empresas (TASK-010).

### 1.5 Mapeamento layout 5.1 → Pedido de Venda

| Origem (layout 5.1) | Destino Protheus | Regra |
|---|---|---|
| Campo 6 (022-035) + campo 11 (076-087) | Agrupamento | Um Pedido de Venda por par cliente + pedido do cliente (REQ-008, DEF-014) |
| Campo 6 (022-035) | Roteamento (empresa/filial central) | SA1 da central com `A1_ZIDEDI = PadR( AllTrim( campo6 ), 14 )`, sem filtro de bloqueio: na central, a SA1 serve só de DE-PARA (DEF-011, DEF-032). Zero ou mais de um registro = inconsistência `Cliente não encontrado/ambíguo para o código EDI <campo6> (A1_ZIDEDI)`. O `A1_ZFILPRD` desse registro define a empresa/filial do pedido (REQ-015) |
| Campo 6 (022-035) | `C5_CLIENTE`, `C5_LOJACLI` | Na thread da empresa/filial produtora, a mesma busca por `A1_ZIDEDI` na SA1 dessa empresa (o código do cliente pode ser diferente entre empresas). Zero ou mais de um = a mesma inconsistência, indicando a empresa/filial (RISK-014). Cliente bloqueado nessa empresa (`A1_MSBLQL = '1'`) = inconsistência `Cliente <cod>/<loja> bloqueado em <empresa>/<filial>` (DEF-032) |
| (SA1 da produtora) | `C5_TIPO` | Fixo `"N"` (DEF-019) |
| (SA1 da produtora) | `C5_CONDPAG` | `SA1->A1_COND` (DEF-019); vazio = inconsistência `Cliente sem condição de pagamento` |
| (SA1 da produtora) | `C5_TABELA` | `SA1->A1_TABELA` (DEF-019); vazio = inconsistência `Cliente sem tabela de preço` |
| — | `C5_EMISSAO` | `dDataBase` da thread |
| — | `C5_MOEDA` | `1` (real), também para clientes de exportação; preço da `MaTabPrVen` na moeda 1 (DEF-031) |
| `ZZ0_ID` | `C5_ZIDZZ0` | REQ-011 |
| `ZZ0_GUI` | `C5_ZGUI` | DEF-002 |
| Campo 11 (076-087) | `C5_ZPEDIDO` | `AllTrim( campo11 )` do grupo; vazio quando o arquivo não traz pedido (ex.: `GM PED.txt`) — DEF-002, DEF-014 |
| Campo 24 (224-253) | `C6_PRODUTO` | SA7 da empresa/filial produtora, índice 3 (`A7_FILIAL+A7_CLIENTE+A7_LOJA+A7_CODCLI`), com `A7_CODCLI = PadR( AllTrim( campo24 ), GetSX3Cache( "A7_CODCLI", "X3_TAMANHO" ) )` → `A7_PRODUTO`, que precisa existir na SB1 com `B1_MSBLQL <> '1'` (DEF-012). Ano modelo desconsiderado (DEF-010). Nenhuma amarração = inconsistência `Item cliente <campo24> sem amarração Produto x Cliente (SA7)`; mais de uma para o mesmo cliente/loja = `Item cliente <campo24> ambíguo na SA7: <produtos>`; código maior que `A7_CODCLI` = inconsistência de layout |
| Campo 29 (295-311) | `C6_QTDVEN` | `Val( campo29 ) / 10000` (4 decimais implícitos; `00000000010400000` = 1040) — coluna Quantidade da programação (DEF-003) |
| (DA1 da produtora) | `C6_PRCVEN`, `C6_PRUNIT` | `MaTabPrVen( C5_TABELA, C6_PRODUTO, C6_QTDVEN, C5_CLIENTE, C5_LOJACLI, 1, dDataBase )` na thread; resultado `<= 0` = inconsistência `Produto <cod> sem preço na tabela <tab>` |
| `GK_MGROPER` (produtora) | `C6_OPER` | Tipo de operação da TES Inteligente (DEF-021). Parâmetro vazio = inconsistência `Parâmetro GK_MGROPER não preenchido em <empresa>/<filial>` |
| TES Inteligente (SFM da produtora) | `C6_TES` | `MaTesInt( 2, cOper, SA1->A1_COD, SA1->A1_LOJA, "C", cProduto )` na thread (2 = saída, `C` = cliente, como em `LOJI701.PRW`), para clientes nacionais e de exportação (DEF-021). Retorno vazio = inconsistência `Sem TES Inteligente (SFM) para a operação <op>, cliente <cod>/<loja> e produto <prod>` |
| Campo 27 (285-292) | `C6_ENTREG` | `SToD( campo27 )` — coluna Data da programação (DEF-005), sem ajuste mesmo quando anterior a `dDataBase` (DEF-023); data inválida = inconsistência de layout |
| Campo 11 (076-087) | `C6_PEDCLI` | `Left( AllTrim( campo11 ), GetSX3Cache( "C6_PEDCLI", "X3_TAMANHO" ) )` — confirmado pela DEF-025 |
| Sequencial | `C6_ITEM` | Primeiro item `StrZero( 1, GetSX3Cache( "C6_ITEM", "X3_TAMANHO" ) )`; seguintes com `Soma1()` |
| — | `C6_QTDLIB` | `0`: pedido incluído sem liberação (DEF-024). No ExecAuto, a pergunta `MTA410` MV_PAR01 (Sugere Qtd. Liberada) é forçada para `2` (TASK-028, RISK-017) |
| Campo 23 (210-223) | — | Não usado: Quantidade Acumulada (DEF-003) |
| Campo 25 (254-283) | — | Não usado: o produto vem da SA7 (DEF-012) |
| Campo 30 (312-314) | — | Não usado: a quantidade é considerada na UM do produto (`B1_UM`), sem conversão — DEF-019, RISK-008 |
| Campos 28 / 41 (hora) | — | Não gravados: SC6 não tem campo-padrão de hora de entrega — DEF-027, ASSUMPTION-006 |
| (dicionário) | Demais campos da SC5/SC6 | Não enviados: seguem os inicializadores e gatilhos do cadastro (cliente e produto), como vendedor, transportadora e armazém. Campo obrigatório sem inicializador nem gatilho recusa o pedido (DEF-035, CON-009) |

Ordem dos itens: dentro de cada grupo, as linhas são ordenadas por `C6_PRODUTO + DTOS(C6_ENTREG)` antes de numerar `C6_ITEM`.

### 1.6 Posições do layout 5.1 (referência para o parser)

Fonte: `Docs/Layouts_Completo_Jun2026v1.pdf`, seção 5.1. As posições abaixo foram realinhadas (a tabela do PDF fica desalinhada quando extraída em texto) e conferidas contra `Docs/GM PEM.txt` (linhas de 562 posições) e `Docs/GM PED.txt` (632 posições). Campos numéricos vêm alinhados à direita com zeros; alfanuméricos, à esquerda com brancos; cada registro termina com CRLF.

| Nº | Campo | Tipo | Tam | De | Até | Observação | Chave no parser |
|---|---|---|---|---|---|---|---|
| 1 | Versão do layout | N | 2 | 001 | 002 | `02` nas amostras | versao |
| 2 | Código da customização | A | 4 | 003 | 006 | `0000` | customizacao |
| 3 | Data de criação do arquivo | N | 8 | 007 | 014 | AAAAMMDD | dataCriacao |
| 4 | Hora de criação do arquivo | N | 6 | 015 | 020 | HHMMSS | horaCriacao |
| 5 | Tipo de release | N | 1 | 021 | 021 | 1=DELFOR, 2=DELJIT, 3=Atraso; só `2` gera pedido (DEF-016) | tipoRelease |
| 6 | CNPJ/código cliente | N | 14 | 022 | 035 | Amostras: `MZ7` (COMCODE do emitente). Comparado com `A1_ZIDEDI` (DEF-011) | codCliente |
| 7 | CNPJ/código empresa | N | 14 | 036 | 049 | Amostras: `4QX` | codEmpresa |
| 8 | Data do movimento | N | 8 | 050 | 057 | AAAAMMDD | dataMovimento |
| 9 | Número do programa do cliente | A | 10 | 058 | 067 | | nrPrograma |
| 10 | Data do programa do cliente | N | 8 | 068 | 075 | AAAAMMDD | dataPrograma |
| 11 | Pedido | A | 12 | 076 | 087 | → `C5_ZPEDIDO` (DEF-002) e agrupamento dos pedidos (DEF-014). Em branco no `GM PED.txt` | pedidoCliente |
| 12 | Fábrica | A | 5 | 088 | 092 | Amostras: `72506` | fabrica |
| 13 | Local de entrega | A | 7 | 093 | 099 | | localEntrega |
| 14 | Local de descarga | A | 25 | 100 | 124 | | localDescarga |
| 15 | Data última Nota Fiscal | N | 8 | 125 | 132 | AAAAMMDD | dataUltNF |
| 16 | Número da última Nota Fiscal | N | 6 | 133 | 138 | | nrUltNF |
| 17 | Série da última Nota Fiscal | A | 4 | 139 | 142 | | serieUltNF |
| 18 | Tipo embalagem primária | A | 20 | 143 | 162 | | embPrimaria |
| 19 | Tipo embalagem secundária | A | 20 | 163 | 182 | | embSecundaria |
| 20 | Qtde itens por embalagem | N | 10 | 183 | 192 | sem decimais | qtdPorEmb |
| 21 | Programa anterior | A | 9 | 193 | 201 | | progAnterior |
| 22 | Data do programa anterior | N | 8 | 202 | 209 | AAAAMMDD | dataProgAnterior |
| 23 | Quantidade da entrega acumulada | N | 14 | 210 | 223 | Não usado (DEF-003) | qtdAcumulada |
| 24 | Código item cliente | A | 30 | 224 | 253 | → `A7_CODCLI` da SA7 (DEF-012) | itemCliente |
| 25 | Código item empresa | A | 30 | 254 | 283 | Não usado (DEF-012) | itemEmpresa |
| 26 | Tipo de fornecimento | A | 1 | 284 | 284 | | tipoFornecimento |
| 27 | Data da entrega | N | 8 | 285 | 292 | AAAAMMDD → `C6_ENTREG` (DEF-005) | dataEntrega |
| 28 | Hora da entrega | N | 2 | 293 | 294 | | horaEntrega |
| 29 | Quantidade entrega | N | 17 | 295 | 311 | 4 decimais → `C6_QTDVEN` (DEF-003) | qtdEntrega |
| 30 | Unidade de medida | A | 3 | 312 | 314 | | unidade |
| 31 | Número kanban | N | 12 | 315 | 326 | | nrKanban |
| 32 | Data da chamada kanban | N | 8 | 327 | 334 | AAAAMMDD | dataKanban |
| 33 | Nr. logístico MGR | A | 12 | 335 | 346 | | nrLogistico |
| 34 | Descrição do item | A | 75 | 347 | 421 | | descricaoItem |
| 35 | Tipo programa (Honda) | A | 2 | 422 | 423 | | tipoProgHonda |
| 36 | SlipNumber (Honda) | A | 14 | 424 | 437 | | slipNumber |
| 37 | Seppen (Honda) | A | 10 | 438 | 447 | | seppen |
| 38 | Lote de produção (Honda) | A | 12 | 448 | 459 | | loteProducao |
| 39 | CPI (Honda) | A | 3 | 460 | 462 | | cpi |
| 40 | Observação (Honda) | A | 20 | 463 | 482 | | obsHonda |
| 41 | Hora da entrega (Honda) | A | 4 | 483 | 486 | Amostra GM PED: `0700` | horaEntregaHonda |
| 42 | Estoquista (GM) | A | 35 | 487 | 521 | Amostra GM PED: `RPT1V` | estoquistaGM |
| 43 | Handling (GM) | A | 25 | 522 | 546 | Amostras: `VIRTUAL` | handlingGM |
| 44 | Sistema emissor (GM) | A | 16 | 547 | 562 | Amostras: `88120` | sistemaEmissorGM |
| 45 | Especificação técnica / In_Out (Nissan RJ) | A | 25 | 563 | 587 | | especTecnica |
| 46 | Nº referência desadv/Depot (Nissan RJ) | A | 17 | 588 | 604 | | refDesadv |
| 47 | Código destinatário / WareHouse (Nissan RJ) | A | 20 | 605 | 624 | | codDestinatario |
| 48 | Número de pacotes para embalagens | N | 8 | 625 | 632 | 3 decimais | nrPacotes |

- **LAY-001**: Linhas podem ter menos de 632 posições (o GM PEM tem 562). Campos além do fim da linha são tratados como vazios. Tamanho mínimo aceito: 334 posições (até o campo 32); linha menor = inconsistência `Layout não reconhecido: linha <n> com <x> posições`.
- **LAY-002**: Linhas vazias (após remover CR/LF) são ignoradas.
- **LAY-003**: Campo 5 fora de `1`, `2`, `3` = inconsistência `Layout não reconhecido: tipo de release <x> na linha <n>`.
- **LAY-004**: O layout 5.1 não tem **ano modelo** nem **nome do emitente**, que aparecem na visualização da MGRNET (`Docs/PED26344 - 72671.pdf`) e só existem nos layouts completos 5.2/5.3. Os dois foram resolvidos sem trocar de layout: o ano modelo é desconsiderado (DEF-010) e o cliente é identificado pelo COMCODE do campo 6 (DEF-011).

### 1.7 Segurança

- **SEC-001**: Usuário e senha da MGRNET são lidos somente de `GK_MGRUSR`/`GK_MGRPSW`. Nunca podem aparecer no código-fonte, em `conout`, em arquivos de log, em `ZZ0_RESULT` nem em coleções Postman versionadas.
- **SEC-002**: A classe `ApiMGR` **não** herda de `ApiRest` (EAFramework da Ipanema), porque `ApiRest:onExec()` grava o corpo da requisição (`::cJson`) no console e em arquivo, e esse corpo contém `usr` e `psw`. A `ApiMGR` usa `FWRest` diretamente, com log mascarado.
- **SEC-003**: O `body` do `GetFile` (base64) não é escrito no console. Logar apenas `gui`, `filename`, `size` e o tamanho do base64 recebido.
- **SEC-004**: Na validação manual (TASK-002/003), as credenciais ficam em variáveis de ambiente do Postman/curl e não são salvas em arquivos do repositório.

### 1.8 Restrições

- **CON-001**: Fontes em TLPP (`.tlpp`) e update em `.prw`, todos gravados em **cp1252** com fim de linha CRLF (mesmo padrão dos fontes de referência e exigência do compilador).
- **CON-002**: Nomes de campo com até 10 caracteres, títulos com até 12 e descrições com até 25 (padrão EXPORDIC).
- **CON-003**: Somente as APIs de recepção (`GetFileInfo`, `GetFile`, `SetDocRead`) estão no escopo. `UpLoadFile` fica fora.
- **CON-004**: Somente o layout 5.1 é interpretado, e só a programação diária (DELJIT, campo 5 = `2`) gera pedido (DEF-016). Conteúdo que não atenda LAY-001/LAY-003 vai para `ZZ0_STATUS = 'E'`; DELFOR e atraso vão para `D` (REQ-010).
- **CON-005**: Os alias `ZZ0` e `ZZ1` e os campos `A1_ZIDEDI`, `A1_ZFILPRD`, `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` não podem existir no dicionário do ambiente Evog antes do update (TASK-006). A ZZ0 da Ipanema (OnSupply) é de outro cliente e não deve ser copiada.
- **CON-006**: `GetFileInfo` devolve todos os arquivos da conta MGRNET, sem distinguir empresa nem filial. Os Schedules das Etapas 1 e 2 rodam em **uma única** empresa/filial por conta MGRNET — a "empresa/filial central", inicialmente empresa `01`, filial `01` (DEF-018), que pode ser trocada por configuração. ZZ0 e ZZ1 são compartilhadas no grupo de empresas. As duas etapas usam trava global (`lockByName` sem empresa e sem filial), para que dois agendamentos da mesma conta nunca rodem juntos. Os pedidos são gerados na empresa/filial produtora de cada cliente (REQ-015).
- **CON-007**: O mesmo layout 5.1 vale para todos os clientes (DEF-006): não há parser nem regra de DE-PARA por cliente. Os campos específicos de montadora (Honda, GM, Nissan) são lidos pelo parser e não são usados no pedido.
- **CON-008**: SIGAMAT da Evog (DEF-022): dois grupos de empresas — `01` (filiais `01` EVOG MATRIZ e `02` EVOG FILIAL) e `02` (filial `01` EVOG INDUSTRIAL). A importação roda num grupo por vez, hoje empresa `01`, filial `01`. Os pedidos vão para qualquer das três empresas/filiais pelo `A1_ZFILPRD` (`0101`, `0102`, `0201`); para os da empresa `02`, a thread abre o ambiente dessa empresa (PAT-008). Se a importação passar para o grupo `02`, a ZZ0/ZZ1 de lá começa vazia, e os parâmetros `GK_MGR*` e o DE-PARA da SA1 precisam estar preenchidos nesse grupo (RISK-014).
- **CON-009**: Cadastros corretos são requisito da Evog (DEF-030): DE-PARA da SA1 da central (`A1_ZIDEDI`, `A1_ZFILPRD`); SA1 da produtora (`A1_ZIDEDI`, `A1_COND`, `A1_TABELA`, cliente desbloqueado); SA7, SB1, DA0/DA1 e SE4; regras de TES Inteligente (SFM) da operação `GK_MGROPER`; parâmetros `GK_MGR*`; e, no dicionário, inicializador ou gatilho para todo campo obrigatório da SC5/SC6 que a integração não envia (DEF-035). A integração não usa valores reserva: cadastro faltando ou errado deixa o grupo em erro, e o arquivo é reprocessado pelo monitor depois da correção.

### 1.9 Diretrizes

- **GUD-001**: Usar o `plugadvpl` em toda análise e edição: após criar ou alterar cada fonte, rodar `plugadvpl --root "C:\Users\gusta\OneDrive\Documentos\Clientes" reindex <arquivo>` e `plugadvpl --root "C:\Users\gusta\OneDrive\Documentos\Clientes" lint <arquivo>`, e corrigir os findings `critical`.
- **GUD-002**: Bloco `Protheus.doc` em toda função, classe e método (`@type`, `@version`, `@author`, `@since`, `@param`, `@return`).
- **GUD-003**: Consultas SQL com `FWExecStatement` e parâmetros `?` (`setString`/`setNumeric`), sempre filtrando `D_E_L_E_T_ = ' '` e `<ALIAS>_FILIAL = FWxFilial(...)`. Única exceção: a busca de idempotência na SC5 da empresa produtora (REQ-011), feita em todas as filiais dessa empresa.
- **GUD-004**: Salvar e restaurar áreas com `fwGetArea()`/`fwRestArea()` em toda função que posiciona tabelas.
- **GUD-005**: Logs de console no formato `conout( "[<rotina>] " + fwTimeStamp() + " <mensagem>" )`.
- **GUD-006**: Ao terminar cada fonte, compilar com a skill `advpl-tlpp-compile` (TDS-VSCode).

### 1.10 Padrões a seguir (fontes de referência da Ipanema)

Caminho base: `C:\Users\gusta\OneDrive\Documentos\Clientes\Ipanema\Rdmakes\Integrações\`.

- **PAT-001**: Job/Schedule — funções `jXxx( cEmpX, cFilX )` (`PREPARE ENVIRONMENT` com parâmetros individuais) e `sXxx( aEmpFil )` (Schedule, `aEmpFil[1]`/`aEmpFil[2]`), `setModulo( "SIGAFAT", "FAT" )`, `lockByName( cNome, .T., .T. )`/`unLockByName`, `RESET ENVIRONMENT` e `DelClassIntf()`. Referências: `RD Station\custom.rdstation.job.tlpp` (inteiro) e `CD_Jandira\Rotinas\Faturamento\custom.onsupply.processaCarga.tlpp` (linhas 12-56).
- **PAT-002**: Classe da tabela de integração com métodos estáticos (`recordNewId`, `recordResult`, `recordMessage`). Referência: `RD Station\custom.rdstation.integrationTableZZ2.tlpp`.
- **PAT-003**: ExecAuto — `private lMsHelpAuto := .T.`, `private lMsErroAuto := .F.`, `private lAutoErrNoFile := .T.`, `setFunName(...)`, `MSExecAuto(...)`, erro lido com `getAutoGRLog()`, `rollBackSx8()` no erro e `confirmSX8()` no sucesso, além de backup e restauração de `MV_PAR01..MV_PAR60`. Referência: `custom.onsupply.processaCarga.tlpp` (linhas 66-100 e 225-247).
- **PAT-004**: `TRY ... CATCH oError ... ENDTRY` por registro, com `static function errorHandling( oError )` que grava `oError:ERRORSTACK` na tabela de integração e em arquivo no diretório de log. Referência: `custom.onsupply.processaCarga.tlpp` (linhas 384-409).
- **PAT-005**: Monitor MVC com `FWMBrowse`, `addLegend`, `MenuDef`/`ModelDef`/`ViewDef` e opção Reprocessar. Referência: `CD_Jandira\Rotinas\Faturamento\custom.onsupply.monitor.tlpp`.
- **PAT-006**: Update de dicionário no padrão EXPORDIC. Referência: `C:\Users\gusta\.claude\expordic.md`.
- **PAT-007**: Fonte TLPP nomeado como o namespace (`custom.evog.integracaoMGR.<rotina>.tlpp` com `namespace custom.evog.integracaoMGR.<rotina>`). Chamada entre fontes pelo nome completo (`custom.evog.integracaoMGR.processaPedidos.u_processaPedidos()`), como em `custom.rdstation.job.tlpp`. Classes de apoio ficam no namespace `custom.evog.integracaoMGR` e são consumidas com `using namespace custom.evog.integracaoMGR`.
- **PAT-008**: Execução em outra empresa/filial — `StartJob( <função>, GetEnvServer(), .T., <parâmetros> )` devolve o retorno da função quando `lWait = .T.`; a função abre o ambiente com `RpcSetType( 3 )` (não consome licença) e `RpcSetEnv( cEmp, cFil, , , "FAT" )` e então executa o ExecAuto. Referência nos fontes-padrão: `CNTA121.PRW` (`ProcTitSE1`: `StartJob( "GCTINCTIT", GetEnvServer(), .T., {cEmpAnt, cFilAnt}, aRotAuto, ... )`) e `cnta260.prw` (`GCTIncTit`, linhas 981-1015). Parâmetros e retorno trafegam como texto JSON.

## 2. Implementation Steps

### Implementation Phase 1

- GOAL-001: Validar o acesso à API MGRNET, confirmar o formato real das respostas e fechar os defaults de negócio antes de codificar (fase de bloqueio: as fases seguintes só começam com todas as tarefas desta concluídas).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | Obter com a Evog/MGR: usuário MGRNET, senha, código `CODI` da empresa e o valor exato de `version`. O arquivo `Docs/EMAIL - EDI Evog - Configurações.pdf` é só imagem (sem texto extraível) e deve ser consultado visualmente. Os valores vão apenas para os parâmetros SX6 (TASK-011), nunca para o repositório (SEC-001). Perguntar também à MGR se a conta da Evog pode receber só DELJIT (DEF-026). | | |
| TASK-002 | Com Postman CLI ou curl (credenciais em variáveis de ambiente — SEC-004), executar `POST https://api.mgrnet.com.br/getfileinfo` e registrar na seção 7: (a) se a resposta usa aspas duplas ou simples (API-004); (b) a resposta quando não há arquivos (`rc = "00"` com `body` vazio/array vazio, ou `rc = "99"`); (c) o tipo de `size` (número ou texto). **Não chamar `setdocread` nesta validação.** | | |
| TASK-003 | Executar `POST /getfile` com um `gui` retornado na TASK-002, decodificar o base64 localmente e confirmar que o conteúdo segue o layout 5.1 (posições 001-002 = versão, posição 021 = tipo de release, linhas de 334 a 632 posições, CRLF) e qual é o encoding (ASCII/cp1252). Guardar o arquivo decodificado fora do repositório, como massa de teste. | | |
| TASK-004 | Confirmar com a infraestrutura da Evog que o AppServer que roda os jobs tem saída HTTPS para `api.mgrnet.com.br:443` e SSL/TLS configurado para `FWRest` com https. | | |
| TASK-005 | Fechar com a Evog as pendências da seção 9 e registrar as respostas neste plano. Definidas até 15/12/2026: DEF-001 a DEF-038 (seção "Revisões"); não há pendência de definição em aberto. A PEND-010 é ação da Evog depois da aprovação desta documentação e é acompanhada nas TASK-001 a TASK-004 e TASK-006. | Sim | 2026-12-15 |
| TASK-006 | No ambiente Evog (SIGACFG ou consulta ao SX2/SX3), em todas as empresas do SIGAMAT, confirmar que não existem os alias `ZZ0` e `ZZ1` nem os campos `A1_ZIDEDI`, `A1_ZFILPRD`, `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` (CON-005). Se algum existir, parar e redefinir nomes neste plano antes da Fase 2. Verificar também se já existe um ponto de entrada `MT410CPY` compilado no RPO da Evog (TASK-040). Como o ERP está em implantação, repetir a conferência quando o dicionário definitivo estiver pronto. | | |
| TASK-007 | Criar no repositório `c:\Users\gusta\OneDrive\Documentos\Clientes\Evog\EVOG` as pastas `Integracoes\MGR\` e `Integracoes\MGR\Update\`. | | |

### Implementation Phase 2

- GOAL-002: Criar o dicionário (tabelas ZZ0 e ZZ1, campos em SA1/SC5, índices e parâmetros) com o update `UPDMGR01`, em todas as empresas envolvidas, e cadastrar os DE-PARA. Os campos e o compartilhamento da ZZ0/ZZ1 já estão definidos (DEF-010 a DEF-013, DEF-018); o SIGAMAT está definido (DEF-022); falta o compartilhamento das tabelas-padrão, definido na implantação (DEP-008).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-008 | Criar `Integracoes\MGR\Update\UPDMGR01.prw` (User Function `UPDMGR01( cEmpAmb, cFilAmb )`) copiando o esqueleto fixo de `C:\Users\gusta\.claude\expordic.md` (seções 3.1 a 3.4). No `FSTProc`, chamar na ordem da seção 3.3: `FSAtuSX2` (ZZ0 e ZZ1, compartilhadas — seção 1.3, DEF-018), `FSAtuSX3` (campos da ZZ0, da ZZ1 e da DIC-003, com `ZZ0_FILIAL`, `ZZ1_FILIAL` e `ZZ1_FILPED` no grupo SXG 033, `A1_ZFILPRD` com tamanho `Len( cEmpAnt ) + FWSizeFilial()`, `X3_VISUAL = 'V'` nos campos da SC5 e combos de `ZZ0_STATUS` e `ZZ0_TPARQ` iguais em `X3_CBOX`/`X3_CBOXSPA`/`X3_CBOXENG`), `FSAtuSIX` (DIC-002), `FSAtuSX6` (seção 1.4), `FSAtuHlp` (um help por campo de negócio) e o bloco `X31UpdTable` para ZZ0, ZZ1, SA1 e SC5. | | |
| TASK-009 | Conferir o checklist da seção 6 do `expordic.md`, converter o arquivo para cp1252 (skill `utf8-to-cp1252-conversion` ou o comando da seção 7 do `expordic.md`), rodar `reindex` e `lint` (GUD-001) e compilar (GUD-006). | | |
| TASK-010 | Executar `U_UPDMGR01` no ambiente de homologação com acesso exclusivo, selecionando as empresas `01` e `02` (DEF-022; DIC-003, seção 1.4), e verificar: tabelas ZZ0 e ZZ1 criadas no banco, compartilhadas (`X2_MODO`, `X2_MODOUN` e `X2_MODOEMP` = `C`), com os índices da DIC-002; `A1_ZIDEDI` e `A1_ZFILPRD` editáveis no cadastro de clientes; `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` visíveis e não editáveis no pedido; os 9 parâmetros `GK_MGR*` presentes no SX6 de cada empresa. | | |
| TASK-011 | Preencher `GK_MGRUSR`, `GK_MGRPSW` e `GK_MGRVER` (TASK-001) na empresa central (inicialmente `01` — DEF-018) e `GK_MGROPER` em cada empresa/filial produtora (`0101`, `0102`, `0201`), com as regras de TES Inteligente (SFM) dessa operação cadastradas pelo fiscal para clientes nacionais e de exportação (DEF-021, RISK-016). Cadastrar os DE-PARA: na SA1 da central, `A1_ZIDEDI` (COMCODE, ex.: `MZ7` do `GM PED.txt`) e `A1_ZFILPRD` (empresa + filial) de cada cliente; na SA1 de cada empresa produtora, o mesmo `A1_ZIDEDI`, com `A1_COND` e `A1_TABELA` (se a produtora for a central e a SA1 for compartilhada, é o mesmo registro — RISK-014); na SA7 da produtora, a amarração de cada item do cliente (`A7_CODCLI`, ex.: `26306724`, `52032530`, `52168102`, `52178761`, `52178762`) com o produto Evog; em DA0/DA1 da produtora, a tabela de preço vinculada em `A1_TABELA` com esses produtos. Criar no servidor os diretórios `\mgr\logs\` e `\mgr\import\`. | | |

### Implementation Phase 3

- GOAL-003: Criar as classes de apoio (cliente da API, tabela ZZ0 e parser do layout 5.1), testáveis isoladamente.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-012 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.apiMGR.tlpp` (`namespace custom.evog.integracaoMGR`, includes `totvs.ch`, `protheus.ch`, `tlpp-core.th`) com `class ApiMGR`. Dados privados: `cUrl`, `cUsr`, `cPsw`, `cVersion`, `nTentativas`, `cError`, `cRc`, `xBody`. Métodos públicos: `new()` (lê `GK_MGRURL`, `GK_MGRUSR`, `GK_MGRPSW`, `GK_MGRVER` e `GK_MGRTENT` via `superGetMv`); `getFileInfo() as logical` (POST `/getfileinfo` com `{usr,psw,version}`; em sucesso, `xBody` = array de `JsonObject`; array vazio também conta como sucesso); `getFile( cGui ) as logical` (POST `/getfile` com `{usr,psw,gui,version}`; em sucesso, `xBody` = string base64 não vazia); `setDocRead( cGui ) as logical` (POST `/setdocread`); `getBody()`, `getRc()`, `getError()`. Método privado `post( cPath, jBody ) as logical`: laço de 1 até `nTentativas` com `FWRest():New( ::cUrl )`, `setPath( cPath )`, `setPostParams( jBody:toJson() )`, `post( { "Content-Type: application/json" } )`; em sucesso HTTP, `decodeUtf8( getResult() )` e parse conforme API-004; sai do laço quando `rc = "00"`. Logs (GUD-005) só com rota, tentativa, `rc` e quantidade/tamanho — nunca `jBody` (SEC-001/SEC-003). | | |
| TASK-013 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.tabelaZZ0.tlpp` (`namespace custom.evog.integracaoMGR`) com `class TabelaZZ0` e métodos estáticos (PAT-002): `existeGui( cGui ) as numeric` (índice 2; devolve o `Recno` ou 0); `incluiArquivo( jInfo, cBase64 ) as character` (`recLock( "ZZ0", .T. )` preenchendo os campos da seção 1.3 com `ZZ0_STATUS = "P"`, `ZZ0_TPARQ` = posição 21 de `Decode64( cBase64 )` quando for `1`, `2` ou `3` (senão, em branco — DEF-026), `ZZ0_ID = FWUUIDV4()`, `ZZ0_DATINC = Date()`, `ZZ0_HRINC = Time()`; depois do `msUnlock()`, reposiciona pelo `Recno` gravado e confirma `ZZ0_GUI == jInfo["gui"]` e `Len( AllTrim( ZZ0_BASE64 ) ) == Len( cBase64 )`; devolve `ZZ0_ID` se confirmado, `""` caso contrário); `gravaTexto( nRecno, cTexto )`; `gravaResultado( nRecno, cStatus, cMensagem )` (grava o status, acrescenta a mensagem conforme REQ-013 e atualiza `ZZ0_DTPROC`/`ZZ0_HRPROC`); `existePedido( cIdZZ0, cCodCli, cPedCli ) as logical` (ZZ1, índice 1 — REQ-011); `incluiPedido( cIdZZ0, cCodCli, cPedCli, cEmpPed, cFilPed, cPedido )` (inclui a ZZ1). Os métodos que recebem `nRecno` posicionam a ZZ0 pelo `Recno`. | | |
| TASK-014 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.layout51.tlpp` (`namespace custom.evog.integracaoMGR`) com `class Layout51` e métodos estáticos: `parse( cTexto ) as array` (remove `Chr(13)`, divide por `Chr(10)` com `StrTokArr2( cTexto, Chr(10), .F. )`, ignora linhas vazias (LAY-002) e devolve um array de `JsonObject`, um por linha, com as chaves da seção 1.6 + `linha` (número) + `tamanho` (`Len` da linha). Valores via `SubStr( cLinha, nDe, nTam )`; numéricos convertidos: `qtdEntrega = Val(...)/10000`, `nrPacotes = Val(...)/1000`, `qtdPorEmb`/`qtdAcumulada` com `Val(...)`; datas mantidas como string AAAAMMDD); `valida( jLinha ) as character` (aplica LAY-001, LAY-003, data de entrega válida com `!Empty( SToD(...) )` e campo 24 ou 25 preenchido; devolve `""` se válida ou a mensagem de inconsistência). | | |
| TASK-015 | Para os três fontes das TASK-012 a 014: Protheus.doc (GUD-002), conversão para cp1252 (CON-001), `reindex`/`lint` (GUD-001) e compilação (GUD-006). | | |

### Implementation Phase 4

- GOAL-004: Implementar a Etapa 1 (busca dos arquivos na MGR, gravação na ZZ0 e confirmação de leitura).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-016 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` com `namespace custom.evog.integracaoMGR.buscaArquivosMGR`, `using namespace custom.evog.integracaoMGR` e includes `totvs.ch`, `protheus.ch`, `topconn.ch`, `tbiconn.ch`, `tlpp-core.th`. Implementar `user function jBuscaArquivosMGR( cEmpX, cFilX )` e `user function sBuscaArquivosMGR( aEmpFil )` conforme PAT-001, com trava global `lockByName( "MGR_BUSCAARQ", .F., .F. )` (sem empresa e sem filial, porque a ZZ0 é compartilhada e os agendamentos podem estar em filiais diferentes — DEF-018; difere da PAT-001), chamando `u_buscaArquivosMGR()`. | | |
| TASK-017 | Implementar `user function buscaArquivosMGR()`: (1) `oApi := ApiMGR():new()`; se `GK_MGRUSR`, `GK_MGRPSW` ou `GK_MGRVER` estiver vazio, registra no log e encerra; (2) `oApi:getFileInfo()`; se falhar, registra `getError()` e encerra; se o array vier vazio, registra "nenhum arquivo" e encerra; (3) para cada `jInfo`: (3a) `nRecno := TabelaZZ0():existeGui( jInfo["gui"] )`; se `nRecno > 0`, chama `oApi:setDocRead( jInfo["gui"] )`, registra o resultado e passa ao próximo (REQ-004); (3b) `oApi:getFile( jInfo["gui"] )`; se falhar, registra e passa ao próximo sem `setDocRead` (REQ-003); (3c) `cId := TabelaZZ0():incluiArquivo( jInfo, oApi:getBody() )`; se `cId` vier vazio, registra "falha na gravação" e passa ao próximo sem `setDocRead`; (3d) `oApi:setDocRead( jInfo["gui"] )` e registra o resultado (em falha, o arquivo fica gravado e será confirmado pelo passo 3a na próxima execução). Cada GUI fica dentro de `TRY/CATCH` (PAT-004) para que a falha de um arquivo não interrompa os demais. Ao final, registra no console os totais: listados, baixados, gravados, confirmados e com erro. | | |
| TASK-018 | Implementar `static function errorHandling( oError, cGui )`: grava `oError:ERRORSTACK` em `GK_MGRLOG + "buscaArquivosMGR_" + fwTimeStamp() + ".txt"` (cria o diretório com `makeDir` se não existir) e faz `conout` com GUI e nome do arquivo de log. Não grava credenciais. | | |
| TASK-019 | Protheus.doc, cp1252, `reindex`/`lint` e compilação do fonte. | | |

### Implementation Phase 5

- GOAL-005: Implementar a Etapa 2 (conversão do conteúdo, interpretação do layout 5.1, agrupamento por pedido e inclusão dos Pedidos de Venda via MATA410 na empresa/filial produtora de cada cliente). As regras de negócio estão definidas (DEF-017 a DEF-038), sem pendência de definição.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-020 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.processaPedidos.tlpp` com `namespace custom.evog.integracaoMGR.processaPedidos`, `using namespace custom.evog.integracaoMGR` e os mesmos includes da TASK-016. Implementar `user function jProcessaPedidos( cEmpX, cFilX, cIdZZ0 )` e `user function sProcessaPedidos( aEmpFil )` conforme PAT-001, com trava global `lockByName( "MGR_PROCPED", .F., .F. )` (mesmo motivo da TASK-016), chamando `u_processaPedidos( cIdZZ0 )`. | | |
| TASK-021 | Em `user function processaPedidos( cIdZZ0 )`: declarar `private nZZ0Recno`. Montar a consulta com `FWExecStatement` (GUD-003): `SELECT ZZ0.R_E_C_N_O_ ZZ0RECNO FROM ZZ0 WHERE D_E_L_E_T_ = ' ' AND ZZ0_FILIAL = ?`, com `AND ZZ0_STATUS = 'P'` sem `cIdZZ0`, ou `AND ZZ0_ID = ? AND ZZ0_STATUS IN ('P','E')` com `cIdZZ0`, e `ORDER BY ZZ0_DATA, ZZ0_DATINC, ZZ0_HRINC, R_E_C_N_O_` (REQ-006). Iterar os registros com `TRY/CATCH` por registro, chamando `static function processaRegistro( nRecno )`. Ao final, restaurar as áreas. As variáveis do ExecAuto (PAT-003) ficam na thread da TASK-026, a única que executa a `MATA410`; como ela roda num ambiente novo, não é preciso salvar `MV_PAR01..MV_PAR60`. | | |
| TASK-022 | Em `processaRegistro( nRecno )`, primeiro passo: posicionar a ZZ0 pelo `Recno`; `cTexto := Decode64( AllTrim( ZZ0->ZZ0_BASE64 ) )`; `TabelaZZ0():gravaTexto( nRecno, cTexto )`; se `cTexto` estiver vazio, `gravaResultado( nRecno, "E", "Conteúdo base64 vazio ou inválido" )` e retorna. | | |
| TASK-023 | Parse e filtros (REQ-009, REQ-010): `aLinhas := Layout51():parse( cTexto )`; acumular em `aErros` o retorno de `Layout51():valida()` de cada linha (REQ-012); se `aErros` não estiver vazio, `gravaResultado( nRecno, "E", <mensagens> )` e retorna. Se o `tipoRelease` da primeira linha não estiver em `GK_MGRTPRL` (default `"2"`), `gravaResultado( nRecno, "D", <mensagem da REQ-010> )` e retorna. Remover as linhas com `qtdEntrega <= 0`; sem linhas restantes, `gravaResultado( nRecno, "D", "Arquivo sem quantidades a programar" )` e retorna. | | |
| TASK-024 | Agrupamento (REQ-008): agrupar as linhas restantes por `AllTrim( codCliente ) + AllTrim( pedidoCliente )`, mantendo a ordem do arquivo. Para cada grupo, `TabelaZZ0():existePedido( ZZ0_ID, cCodCli, cPedCli )` (REQ-011, camada 1): se existir, registrar "Pedido do grupo <cliente>/<pedido> já gerado anteriormente" e passar ao próximo grupo. | | |
| TASK-025 | Roteamento e chamada da thread (REQ-015, PAT-008), para cada grupo pendente: consultar a SA1 da central com `FWExecStatement` (`A1_FILIAL = ?`, `A1_ZIDEDI = ?`, `D_E_L_E_T_ = ' '`, sem filtro de `A1_MSBLQL` — DEF-032); com exatamente um registro, separar `cEmpPrd := Left( A1_ZFILPRD, Len( cEmpAnt ) )` e `cFilPrd := SubStr( A1_ZFILPRD, Len( cEmpAnt ) + 1 )` e validar com `FWFilExist( cEmpPrd, cFilPrd )`; inconsistência → acumula no grupo e passa ao próximo. Montar `jGrupo` (JSON) com `idZZ0`, `gui`, `codCliente`, `pedidoCliente` e as linhas (`linha`, `itemCliente`, `dataEntrega`, `qtdEntrega`) e chamar `cRet := StartJob( "custom.evog.integracaoMGR.geraPedido.u_geraPedido", GetEnvServer(), .T., cEmpPrd, cFilPrd, jGrupo:toJson() )`. Interpretar `cRet` (JSON `{status, empresa, filial, pedido, mensagem}`): `status = "I"` → `TabelaZZ0():incluiPedido( ... )` e mensagem de sucesso; `status = "E"` → mensagem de erro do grupo; `cRet` vazio ou JSON inválido → erro `Falha na thread de geração do pedido em <empresa>/<filial>` (reprocessamento seguro pela REQ-011). Depois do último grupo, `gravaResultado( nRecno, "I" ou "E", <mensagens> )` conforme REQ-012. | | |
| TASK-026 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.geraPedido.tlpp` (`namespace custom.evog.integracaoMGR.geraPedido`, `using namespace custom.evog.integracaoMGR`, mesmos includes da TASK-016) com `user function geraPedido( cEmp, cFil, cJson ) as character`: `RpcSetType( 3 )`, `RpcSetEnv( cEmp, cFil, , , "FAT" )`, `setModulo( "SIGAFAT", "FAT" )` e `private lMsHelpAuto := .T.`, `lMsErroAuto := .F.`, `lAutoErrNoFile := .T.` (PAT-003, PAT-008). Depois, na ordem: (1) localizar o cliente na SA1 desta empresa/filial por `A1_ZIDEDI` e conferir o bloqueio (`A1_MSBLQL`) — seção 1.5, DEF-032; (2) idempotência, camada 2 (REQ-011): consultar a SC5 com `C5_ZIDZZ0 = ?`, `C5_ZPEDIDO = ?`, `C5_CLIENTE = ?`, `C5_LOJACLI = ?` e `D_E_L_E_T_ = ' '`, **sem filtro de filial** (GUD-003); se houver, devolver `status = "I"` com `C5_FILIAL`/`C5_NUM` e a mensagem `Pedido já existente`; (3) validar `A1_COND`, `A1_TABELA` e `GK_MGROPER`; (4) para cada linha, produto pela SA7 índice 3 (`SA7->( DBSetOrder( 3 ) )`, `MsSeek( FWxFilial( "SA7" ) + SA1->A1_COD + SA1->A1_LOJA + PadR( itemCliente, GetSX3Cache( "A7_CODCLI", "X3_TAMANHO" ) ) )`, conferindo se há mais de uma amarração para o mesmo código) e preço com `MaTabPrVen( SA1->A1_TABELA, cProduto, nQtd, SA1->A1_COD, SA1->A1_LOJA, 1, dDataBase )` e TES com `MaTesInt( 2, cOper, SA1->A1_COD, SA1->A1_LOJA, "C", cProduto )`, em que `cOper` = `GK_MGROPER` (DEF-021). Acumular as inconsistências (REQ-012); se houver alguma, devolver `status = "E"` com a lista. | | |
| TASK-027 | Montar os vetores. `aCabec`: `{"C5_TIPO","N",Nil}`, `{"C5_CLIENTE",SA1->A1_COD,Nil}`, `{"C5_LOJACLI",SA1->A1_LOJA,Nil}`, `{"C5_CONDPAG",SA1->A1_COND,Nil}`, `{"C5_TABELA",SA1->A1_TABELA,Nil}`, `{"C5_EMISSAO",dDataBase,Nil}`, `{"C5_MOEDA",1,Nil}` (DEF-031), `{"C5_ZIDZZ0",jGrupo["idZZ0"],Nil}`, `{"C5_ZGUI",jGrupo["gui"],Nil}`, `{"C5_ZPEDIDO",jGrupo["pedidoCliente"],Nil}` (DEF-002). `aItens`: um array por linha, ordenado conforme a seção 1.5, com `C6_ITEM`, `C6_PRODUTO`, `C6_QTDVEN`, `C6_PRCVEN`, `C6_PRUNIT`, `C6_OPER`, `C6_TES`, `C6_ENTREG`, `C6_PEDCLI` e `C6_QTDLIB` = 0 (DEF-024). Ordenar com `aCabec := FWVetByDic( aCabec, "SC5" )` e `aItens := FWVetByDic( aItens, "SC6", .T. )`. Não enviar `C6_VALOR` (calculado pelo gatilho); se a homologação acusar divergência de valor, incluir `{"C6_VALOR", A410Arred( nQtd * nPrc, "C6_VALOR" ), Nil}`. | | |
| TASK-028 | Executar o ExecAuto (PAT-003): `setFunName( "MATA410" )`, `lMsErroAuto := .F.`, `aParam410 := { { "MV_PAR01", 2, Nil } }` (pergunta `MTA410` "Sugere Qtd. Liberada" = Não, para o pedido não ser liberado na inclusão — DEF-024, RISK-017; a `MATA410` aplica o vetor em `Ma410PerAut`, e a sugestão de liberação vem da `MaIniLiber` chamada em `A410MultT`, `MATV410A.prw`) e `MSExecAuto( { \|x,y,z,p\| MATA410( x, y, z, , , , , , , p ) }, aCabec, aItens, 3, aParam410 )`, como em `ATFA126.PRW`. Erro: `rollBackSx8()` e devolver `status = "E"` com o texto de `getAutoGRLog()`. Sucesso: `confirmSX8()`, obter `C5_FILIAL`/`C5_NUM` pela consulta de idempotência da TASK-026 (não depender do posicionamento da SC5 após o ExecAuto) e devolver `status = "I"`, `empresa`, `filial`, `pedido` e a mensagem `Pedido <C5_NUM> gerado em <empresa>/<filial> com <n> item(ns)`. O retorno é sempre `jRet:toJson()`. | | |
| TASK-029 | Tratamento de exceções (PAT-004): em `processaPedidos`, `static function errorHandling( oError )` grava `oError:ERRORSTACK` com `TabelaZZ0():gravaResultado( nZZ0Recno, "E", ... )` e em arquivo `GK_MGRLOG + "processaPedidos_" + fwTimeStamp() + ".txt"`. Em `geraPedido`, o `TRY/CATCH` envolve todo o processamento, grava o mesmo tipo de arquivo com prefixo `geraPedido_` e devolve `status = "E"` com o `oError:ERRORSTACK`, para que a thread nunca termine sem resposta. | | |
| TASK-030 | Protheus.doc, cp1252, `reindex`/`lint` e compilação dos fontes `processaPedidos` e `geraPedido`. Confirmar em homologação que o `StartJob` aceita o nome com namespace (TEST-022); se não aceitar (mesma situação da RISK-007), criar um wrapper sem namespace `user function MGRGERPV( cEmp, cFil, cJson )` que apenas chama `custom.evog.integracaoMGR.geraPedido.u_geraPedido`. | | |
| TASK-040 | Criar `Integracoes\MGR\MT410CPY.tlpp` **sem namespace** (ponto de entrada global `user function MT410CPY()`), que limpa `M->C5_ZIDZZ0`, `M->C5_ZGUI` e `M->C5_ZPEDIDO` na cópia de pedido da `MATA410` (REQ-016, DEF-015). O PE é chamado em `A410Copia` (`mata410.prx`) depois de carregar cabeçalho e itens. Se a TASK-006 encontrar um `MT410CPY` já existente no RPO da Evog, acrescentar a limpeza ao fonte existente em vez de criar outro. Protheus.doc, cp1252, `reindex`/`lint` e compilação. | | |

### Implementation Phase 6

- GOAL-006: Disponibilizar o monitor operacional da ZZ0 com reprocessamento e importação manual (REQ-014).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-031 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.monitor.tlpp` (`namespace custom.evog.integracaoMGR.monitor`, includes `totvs.ch`, `fwmvcdef.ch`, `tlpp-core.th`) com `user function monitorMGR()`: `FWMBrowse` na ZZ0, `SetMenuDef( "custom.evog.integracaoMGR.monitor.u_monitorMGR" )` e legendas `P` = YELLOW "Pendente", `I` = GREEN "Integrado", `E` = RED "Erro" e `D` = BLUE "Desconsiderado" (REQ-019). `ModelDef`/`ViewDef` só de visualização, mestre-detalhe: `AddFields( "ZZ0MASTER" )` + `AddGrid( "ZZ1DETAIL" )` com `SetRelation` por `ZZ1_FILIAL`/`ZZ1_IDZZ0`, para mostrar os pedidos gerados pelo arquivo (PAT-005). | | |
| TASK-032 | `MenuDef`: `Visualizar` (`ViewDef.custom.evog.integracaoMGR.monitor.monitorMGR`, `MODEL_OPERATION_VIEW`), `Reprocessar` (`custom.evog.integracaoMGR.monitor.u_reprocessar()`) e `Importar arquivo` (`custom.evog.integracaoMGR.monitor.u_importarArquivo()`). | | |
| TASK-033 | `user function reprocessar()`: se `ZZ0_STATUS <> "E"`, `fwAlertError( "Somente registros com erro podem ser reprocessados", "Não permitido" )`; senão, chama `custom.evog.integracaoMGR.processaPedidos.u_processaPedidos( ZZ0->ZZ0_ID )` dentro de `FWMsgRun` e depois exibe o `ZZ0_STATUS` resultante. | | |
| TASK-034 | `user function importarArquivo()`: `cGetFile( "Arquivos texto (*.txt)\|*.txt", "Selecione o arquivo EDI 5.1", 1, "C:\", .F., GETF_LOCALHARD )`; copiar para `GK_MGRIMP` com `CpyT2S()`; `cTexto := MemoRead( GK_MGRIMP + <nome> )`; `jInfo` com `filename` = nome do arquivo, `sender = "MANUAL"`, `date = DToS( Date() )`, `empresa = ""`, `gui = ""`, `size = Len( cTexto )`, `subject = "IMPORTACAO MANUAL"`; `TabelaZZ0():incluiArquivo( jInfo, Encode64( cTexto ) )`; exibir o `ZZ0_ID` gerado (o registro entra como `P` para a Etapa 2). | | |
| TASK-035 | Protheus.doc, cp1252, `reindex`/`lint` e compilação. Cadastrar a rotina `custom.evog.integracaoMGR.monitor.u_monitorMGR` no menu do SIGAFAT (Configurador > Menus) no grupo de usuários responsável pelo EDI. | | |

### Implementation Phase 7

- GOAL-007: Agendar as rotinas, executar os testes integrados e implantar em produção.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-036 | Cadastrar no Schedule do Protheus (SIGACFG > Schedule), para a empresa/filial central, inicialmente empresa `01`, filial `01` (CON-006, DEF-018): `custom.evog.integracaoMGR.buscaArquivosMGR.u_sBuscaArquivosMGR` a cada 15 minutos e `custom.evog.integracaoMGR.processaPedidos.u_sProcessaPedidos` a cada 15 minutos (DEF-038). Se o Schedule do ambiente não aceitar nome com namespace (RISK-007), usar job no `appserver.ini`: seção `[MGR_BUSCAARQ]` com `Main=custom.evog.integracaoMGR.buscaArquivosMGR.u_jBuscaArquivosMGR`, `Environment=<ambiente>`, `nParms=2`, `Parm1=01`, `Parm2=01`, `RefreshRate=900`; seção equivalente `[MGR_PROCPED]` para `u_jProcessaPedidos`; ambas incluídas em `[OnStart] Jobs=`. | | |
| TASK-037 | Executar em homologação os testes TEST-001 a TEST-037 (seção 6) e registrar as evidências (prints/logs) fora do repositório. | | |
| TASK-038 | Produção: aplicar o patch com os fontes da seção 5 (FILE-002 a FILE-007, FILE-011 e FILE-012), executar `U_UPDMGR01` nas empresas `01` e `02`, repetir a TASK-011 com os dados de produção, ativar o agendamento da TASK-036 e acompanhar as 3 primeiras execuções de cada etapa pelo console e pelo monitor. | | |
| TASK-039 | Atualizar este plano: marcar tarefas concluídas, `status: 'Completed'`, `last_updated`, as decisões registradas na seção 7 e as respostas das pendências da seção 9. | | |

## 3. Alternatives

- **ALT-001**: Herdar a classe `ApiRest` do EAFramework da Ipanema. Rejeitada: grava o corpo da requisição (com `usr`/`psw`) no console e em arquivo (SEC-002), e o EAFramework não existe no repositório da Evog.
- **ALT-002**: Gerar o pedido na mesma execução do download. Rejeitada: a especificação separa as etapas, e o desacoplamento permite reprocessar sem baixar de novo e isola falhas da API das falhas do ERP.
- **ALT-003**: Gravar os arquivos em disco (`\mgr\in\`) em vez de memo base64. Rejeitada: a especificação exige `ZZ0_BASE64`, e o conteúdo no banco fica rastreável pelo monitor.
- **ALT-004**: Usar os layouts completos 5.2 (PEM006U) / 5.3 (PED853U). Rejeitada: a Evog usa o 5.1 (PEM001S/PED001S), confirmado pelos arquivos `GM PEM.txt` e `GM PED.txt`; os dados que só existem nos completos (ano modelo, nome do emitente) foram dispensados (DEF-010, DEF-011).
- **ALT-005**: DE-PARA de cliente em parâmetro ou tabela genérica SX5. Rejeitada em favor de campo na SA1 (`A1_ZIDEDI`, DEF-007 e DEF-011): um lugar só, por loja, mantido no próprio cadastro.
- **ALT-006**: DE-PARA de produto por campos customizados na SB1 (`B1_ZCODITE`/`B1_ZANOITE`), adotado na v1.1. Rejeitada na v1.2 (DEF-012): a SB1 comporta um código por produto, e o mesmo produto pode ter códigos diferentes em clientes diferentes. Volta a SA7 (Amarração Produto x Cliente), que é por cliente/loja e tem o índice-padrão 3 `A7_FILIAL+A7_CLIENTE+A7_LOJA+A7_CODCLI`, usado pela própria `MATA411`.
- **ALT-007**: Retentativa automática de registros com erro (`ZZ0_TENTAT`, como na Ipanema). Não adotada: o modelo de status pedido é P/I/E, e o reprocessamento é feito pelo monitor (DEF-038). Pode entrar numa versão futura.
- **ALT-008**: Enviar DELFOR (mensal, planejado) para Previsão de Vendas (SC4) em vez de Pedido de Venda. Fora do escopo: a DEF-016 limita a integração à programação diária.
- **ALT-009**: Receber os layouts completos 5.2/5.3 para obter o ano modelo. Encerrada: o ano modelo foi desconsiderado (DEF-010).
- **ALT-010**: Trocar `cFilAnt` na própria thread do job para gerar o pedido em outra filial (v1.1). Rejeitada na v1.2: com empresa e filial em `A1_ZFILPRD` (DEF-013), o pedido pode ser de outra empresa, cujas tabelas só ficam disponíveis num ambiente aberto para ela. A thread por `StartJob` (PAT-008) atende os dois casos por um só caminho e não deixa o job na filial errada depois de uma exceção. Custo: preparar um ambiente por pedido, aceitável para o volume diário de DELJIT.
- **ALT-011**: Guardar o pedido gerado em `ZZ0_PEDIDO` (um por arquivo, v1.0/v1.1). Rejeitada na v1.2: um arquivo pode gerar vários pedidos (DEF-014), em empresas e filiais diferentes; a ZZ1 registra cada um.
- **ALT-012**: TES fixa por parâmetro (`GK_MGRTES`, v1.0 a v1.3). Substituída na v1.4 (DEF-021): uma TES por filial não distingue cliente nacional de cliente de exportação.
- **ALT-013**: Campo de TES no cliente (`A1_ZTESEDI`), proposto na v1.3. Rejeitado em favor da TES Inteligente (DEF-021), que usa as regras fiscais do próprio Protheus.
- **ALT-014**: Aviso de erro por e-mail (parâmetro `GK_MGRMAIL`). Não adotado (DEF-033): os erros são acompanhados pelo monitor.
- **ALT-015**: Roteamento por item (filial produtora por produto ou por amarração). Não adotado (DEF-032): cada cliente é atendido por uma única empresa/filial (`A1_ZFILPRD`).
- **ALT-016**: Pedido de exportação pelo SIGAEEC. Não se aplica (DEF-031): a Evog não usará o SIGAEEC, e os pedidos de exportação também são gerados pela integração.
- **ALT-017**: Descartar arquivo reenviado, reconhecido pelos campos 6, 9, 10, 3 e 4 do layout (proposta da v1.5). Não adotada (DEF-036): a MGR garante o envio único.

## 4. Dependencies

- **DEP-001**: Credenciais e código `CODI` da Evog na MGRNET (TASK-001).
- **DEP-002**: Saída HTTPS do AppServer para `api.mgrnet.com.br` e SSL/TLS configurado para `FWRest` (TASK-004).
- **DEP-003**: Build do Protheus com suporte a TLPP (namespaces, `tlpp-core.th`, `TRY/CATCH`), o mesmo usado pelos fontes de referência.
- **DEP-004**: Funções e rotinas-padrão: `MATA410` (ExecAuto), `FWRest`, `JsonObject`, `Decode64`, `Encode64`, `FWUUIDV4`, `FWExecStatement`, `MaTabPrVen` (`omsa010.prx`), `MaTesInt` (`mata089.prw`), `FWVetByDic`, `getAutoGRLog`, `lockByName`, `GetSX3Cache`, `cGetFile`, `CpyT2S`, `FWFilExist`, `FWSizeFilial`, `StartJob`, `RpcSetType`, `RpcSetEnv` e o ponto de entrada `MT410CPY` da `MATA410`.
- **DEP-005**: Cadastros: na empresa/filial central, SA1 com `A1_ZIDEDI` e `A1_ZFILPRD`; em cada empresa/filial produtora, SA1 com `A1_ZIDEDI`, `A1_COND` e `A1_TABELA`, SA7 (amarração dos itens do cliente), SB1, DA0/DA1, SE4, SF4 e SFM (regras de TES Inteligente da operação `GK_MGROPER`).
- **DEP-006**: Ferramentas: `plugadvpl` (índice em `C:\Users\gusta\OneDrive\Documentos\Clientes\.plugadvpl`), TDS-VSCode (skill `advpl-tlpp-compile`), Postman CLI ou curl.
- **DEP-007**: Serviço de Schedule do Protheus ativo, ou jobs no `appserver.ini` (TASK-036).
- **DEP-008**: Implantação do ERP: SIGAMAT já definido (DEF-022) e modo de compartilhamento das tabelas-padrão, definido pela implantação (DEF-013); ZZ0 e ZZ1 são compartilhadas (DEF-018). O plano usa `FWxFilial` em todas as buscas e não depende do modo escolhido para as tabelas-padrão, mas os testes da Fase 7 só rodam com essa estrutura pronta.

## 5. Files

- **FILE-001**: `Integracoes/MGR/Update/UPDMGR01.prw` — update de dicionário (ZZ0, ZZ1, campos SA1/SC5, índices, parâmetros, helps).
- **FILE-002**: `Integracoes/MGR/custom.evog.integracaoMGR.apiMGR.tlpp` — classe `ApiMGR` (GetFileInfo, GetFile, SetDocRead).
- **FILE-003**: `Integracoes/MGR/custom.evog.integracaoMGR.tabelaZZ0.tlpp` — classe `TabelaZZ0` (gravação e atualização da ZZ0 e da ZZ1).
- **FILE-004**: `Integracoes/MGR/custom.evog.integracaoMGR.layout51.tlpp` — classe `Layout51` (parser e validação do layout 5.1).
- **FILE-005**: `Integracoes/MGR/custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` — Etapa 1 (job, schedule e rotina).
- **FILE-006**: `Integracoes/MGR/custom.evog.integracaoMGR.processaPedidos.tlpp` — Etapa 2 (job, schedule, parse, agrupamento, roteamento e chamada da thread).
- **FILE-007**: `Integracoes/MGR/custom.evog.integracaoMGR.monitor.tlpp` — monitor MVC da ZZ0/ZZ1 (REQ-014).
- **FILE-008**: `Docs/feature-integracao-mgr-1.md` — este plano.
- **FILE-009** (somente leitura, referência): `C:\Users\gusta\OneDrive\Documentos\Clientes\Ipanema\Rdmakes\Integrações\RD Station\custom.rdstation.job.tlpp`, `custom.rdstation.apiRDStation.tlpp`, `custom.rdstation.integrationTableZZ2.tlpp`, `custom.rdstation.processaNegociacoes.tlpp`.
- **FILE-010** (somente leitura, referência): `C:\Users\gusta\OneDrive\Documentos\Clientes\Ipanema\Rdmakes\Integrações\CD_Jandira\Rotinas\Faturamento\custom.onsupply.processaCarga.tlpp`, `custom.onsupply.monitor.tlpp`, `custom.onsupply.jobsIntegracao.tlpp` e `Integrações\CD_Jandira\EAFramework\Api\ApiRest.tlpp`.
- **FILE-011**: `Integracoes/MGR/MT410CPY.tlpp` — ponto de entrada da cópia de pedido, que limpa os campos de origem EDI (REQ-016, TASK-040).
- **FILE-012**: `Integracoes/MGR/custom.evog.integracaoMGR.geraPedido.tlpp` — thread de geração do pedido na empresa/filial produtora: cliente, idempotência, SA7, preço, TES e ExecAuto da `MATA410` (PAT-008, TASK-026 a TASK-028).

## 6. Testing

Massa de teste: `Docs/GM PED.txt` (DELJIT, 1 linha, quantidade zero) e `Docs/GM PEM.txt` (DELFOR, 5 linhas; serve para o parser e para o descarte por tipo de release). Como o `GM PED.txt` não tem quantidade a programar, os testes de geração usam cópias dele com o campo 29 alterado, até a Evog fornecer um DELJIT real com quantidades (DEF-017): `GM PED - teste 2 datas.txt` (duas linhas, datas de entrega `20261210` e `20261217`, campo 29 = `00000000010400000`) e `GM PED - teste 2 pedidos.txt` (as mesmas duas linhas, com campo 11 = `PEDTESTE01` numa e `PEDTESTE02` na outra). As cópias são geradas na TASK-037, fora do repositório, e carregadas pela opção Importar arquivo do monitor (TASK-034). Para os testes de API com erro, apontar `GK_MGRURL` para um mock (por exemplo, um mock server do Postman) que devolva os cenários indicados.

- **TEST-001**: `Layout51():parse()` com `GM PEM.txt` → 5 linhas; em todas: `tipoRelease = "1"`, `codCliente = "MZ7"`, `codEmpresa = "4QX"`, `fabrica = "72506"`, `pedidoCliente = "4D5V0020"`, `itemCliente = "26306724"`, `qtdEntrega = 1040`, `unidade = "EA"`, `handlingGM = "VIRTUAL"`, `sistemaEmissorGM = "88120"`, `tamanho = 562`; `dataEntrega` = `20261207`, `20270315`, `20270405`, `20270426`, `20270517`.
- **TEST-002**: `Layout51():parse()` com `GM PED.txt` → 1 linha: `tipoRelease = "2"`, `pedidoCliente = ""`, `qtdEntrega = 0`, `horaEntregaHonda = "0700"`, `estoquistaGM = "RPT1V"`, `nrPacotes = 0`, `tamanho = 632`.
- **TEST-003**: Etapa 2 com `GM PED - teste 2 datas.txt` e DE-PARA cadastrados → 1 SC5 na empresa/filial `A1_ZFILPRD` do cliente `MZ7`, com `C5_ZIDZZ0 = ZZ0_ID`, `C5_ZGUI = ZZ0_GUI` e `C5_ZPEDIDO` vazio, e 2 SC6 com o produto da SA7 para `26306724`, `C6_QTDVEN = 1040` e `C6_ENTREG` = 10/12/2026 e 17/12/2026; 1 registro na ZZ1 com empresa, filial e `C5_NUM`; ZZ0 com `STATUS = 'I'` e `ZZ0_TPARQ = '2'` (DEF-026). O pedido não é liberado: `C6_QTDLIB = 0` e nenhuma SC9, mesmo com a pergunta `MTA410` MV_PAR01 = 1 (DEF-024).
- **TEST-004**: Etapa 2 com o `GM PED.txt` original (quantidade zero) → nenhum pedido e nenhuma ZZ1; ZZ0 com `STATUS = 'D'` e `ZZ0_RESULT` contendo "Arquivo sem quantidades a programar".
- **TEST-005**: Cliente sem DE-PARA (nenhuma SA1 da central com `A1_ZIDEDI = "MZ7"`) → `STATUS = 'E'` com "Cliente não encontrado/ambíguo para o código EDI MZ7".
- **TEST-006**: Item `26306724` sem SA7 para o cliente na empresa produtora → `STATUS = 'E'` com "sem amarração Produto x Cliente (SA7)".
- **TEST-007**: Produto sem preço na tabela → `STATUS = 'E'` com "sem preço na tabela".
- **TEST-008**: `GK_MGROPER` vazio na empresa/filial produtora → `STATUS = 'E'` com "Parâmetro GK_MGROPER não preenchido".
- **TEST-009**: Erro interno da MATA410 (ex.: TES bloqueada) → `STATUS = 'E'` com o texto de `getAutoGRLog()` em `ZZ0_RESULT` e nenhum SC5 gravado.
- **TEST-010**: Idempotência — com um SC5 já gravado na empresa produtora com `C5_ZIDZZ0 = <ID>`, o `C5_ZPEDIDO` e o cliente do grupo, e sem a ZZ1 correspondente, reprocessar o ZZ0 `<ID>` → nenhum SC5 novo, ZZ1 criada com o pedido existente e `STATUS = 'I'`.
- **TEST-011**: `GetFile` devolvendo `rc = "99"` (mock) → nenhum registro novo na ZZ0 e nenhuma chamada a `/setdocread` (conferir no log do mock).
- **TEST-012**: Falha de gravação simulada (`incluiArquivo` devolvendo `""`) → nenhuma chamada a `/setdocread`.
- **TEST-013**: GUI já existente na ZZ0 → nenhuma chamada a `/getfile`, uma chamada a `/setdocread` e nenhum registro duplicado.
- **TEST-014**: `GetFileInfo` sem arquivos → a rotina termina sem erro e registra "nenhum arquivo".
- **TEST-015**: Duas execuções simultâneas da mesma etapa, inclusive agendadas em filiais diferentes do grupo → a segunda registra "já em execução" e não processa nada (DEF-018).
- **TEST-016**: Segurança — após TEST-003 a TEST-014, procurar o conteúdo de `GK_MGRPSW` no `console.log` do AppServer e nos arquivos de `GK_MGRLOG` → 0 ocorrências.
- **TEST-017**: `GM PEM.txt` (DELFOR, tipo 1) com `GK_MGRTPRL = "2"` → `ZZ0_TPARQ = '1'` (DELFOR) e `STATUS = 'D'` sem pedido, com a mensagem de tipo de release não configurado (DEF-016).
- **TEST-018**: Monitor — Reprocessar um registro `E` após corrigir o cadastro → passa para `I`; Reprocessar um registro `I` ou `D` → mensagem "Somente registros com erro podem ser reprocessados"; Importar arquivo → novo registro `P`; Visualizar → pedidos da ZZ1 na grade.
- **TEST-019**: Arquivo com linha de 100 posições → `STATUS = 'E'` com "Layout não reconhecido: linha 1 com 100 posições".
- **TEST-020**: Ponta a ponta em homologação com arquivo real da MGR: Etapa 1 grava a ZZ0 e o arquivo deixa de aparecer no `GetFileInfo` seguinte; Etapa 2 gera o pedido.
- **TEST-021**: `A1_ZFILPRD` vazio e, depois, com empresa/filial inexistente → `STATUS = 'E'` com "sem empresa/filial produtora válida".
- **TEST-022**: Job na empresa/filial central `01`/`01` e cliente com `A1_ZFILPRD = "0201"` → pedido gravado na SC5 da empresa `02` com `C5_FILIAL = "01"`, e TES e preço lidos em `02`/`01`; ZZ0 e ZZ1 na empresa `01`, com `ZZ1_EMPPED = "02"` e `ZZ1_FILPED = "01"` (DEF-022); `cEmpAnt`/`cFilAnt` do job inalterados. Confirma também que o `StartJob` aceita o nome com namespace (TASK-030).
- **TEST-023**: `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` gravados pelo ExecAuto apesar de `X3_VISUAL = 'V'` (DIC-003) e não editáveis na alteração do pedido pela `MATA410`.
- **TEST-024**: Copiar na `MATA410` um pedido gerado pela integração → pedido novo com `C5_ZIDZZ0`, `C5_ZGUI` e `C5_ZPEDIDO` vazios (TASK-040); o original mantém os valores.
- **TEST-025**: Importar duas vezes o `GM PED - teste 2 datas.txt` (dois registros ZZ0) → dois pedidos distintos, cada um com o seu `C5_ZIDZZ0`, com as mesmas datas e quantidades (DEF-004, REQ-017).
- **TEST-026**: Duas amarrações SA7 do mesmo cliente/loja com `A7_CODCLI = "26306724"` para produtos diferentes → `STATUS = 'E'` com "ambíguo na SA7" e a lista dos produtos.
- **TEST-027**: Dois clientes com o mesmo `A1_ZIDEDI` → `STATUS = 'E'` com "Cliente não encontrado/ambíguo".
- **TEST-028**: `GM PED - teste 2 pedidos.txt` → 2 pedidos, um com `C5_ZPEDIDO = "PEDTESTE01"` e outro com `"PEDTESTE02"`, 1 item cada; 2 registros na ZZ1; ZZ0 com `STATUS = 'I'` (DEF-014).
- **TEST-029**: Falha parcial — `GM PED - teste 2 pedidos.txt` com o campo 24 de uma das linhas trocado por um item sem SA7 → 1 pedido gerado, 1 ZZ1 e ZZ0 com `STATUS = 'E'`; depois de cadastrar a SA7, Reprocessar → só o pedido que faltava é gerado, 2 ZZ1 e `STATUS = 'I'`.
- **TEST-030**: Thread sem resposta — forçar uma falha fora do `TRY/CATCH` de `geraPedido` (ou derrubar a thread) → `STATUS = 'E'` com "Falha na thread de geração do pedido"; o reprocessamento não duplica pedido (REQ-011).
- **TEST-031**: Compartilhamento (DEF-018) — com a Etapa 1 agendada em `01`/`01`, abrir o monitor em outra filial do mesmo grupo (se houver) → os mesmos registros da ZZ0 e os mesmos pedidos da ZZ1, com `ZZ0_FILIAL` e `ZZ1_FILIAL` em branco.
- **TEST-032**: Cópia do `GM PED - teste 2 datas.txt` com o campo 27 de uma linha anterior à data do processamento (ex.: `20261201`) → pedido gerado com `C6_ENTREG` = 01/12/2026, sem bloqueio da `MATA410` (DEF-023, ASSUMPTION-010).
- **TEST-033**: Sem regra de TES Inteligente (SFM) para a operação `GK_MGROPER` e o produto do grupo → `STATUS = 'E'` com "Sem TES Inteligente (SFM)" e nenhum pedido (DEF-021).
- **TEST-034**: Dois clientes de tipos fiscais diferentes (ex.: `A1_TIPO = "R"` e `A1_TIPO = "X"`, exportação) atendidos pela mesma filial, com regras SFM distintas para a mesma operação → cada pedido com a TES da sua regra (DEF-021).
- **TEST-035**: Cliente com `A1_ZFILPRD = "0102"` → pedido na SC5 da empresa `01` com `C5_FILIAL = "02"`; `ZZ1_EMPPED = "01"` e `ZZ1_FILPED = "02"` (DEF-022).
- **TEST-036**: Cliente bloqueado na SA1 da empresa `01` (só DE-PARA) e ativo na SA1 da empresa `02`, com `A1_ZFILPRD = "0201"` → pedido gerado em `02`/`01` (DEF-032).
- **TEST-037**: Cliente ativo na SA1 da empresa `01` e bloqueado na SA1 da empresa produtora → `STATUS = 'E'` com "bloqueado em" e a empresa/filial, sem pedido (DEF-032).

## 7. Risks & Assumptions

- **RISK-001** (alto — **aceito pela Evog em 14/12/2026**, DEF-004): A programação de entrega é **substitutiva**: cada novo release reapresenta o horizonte do item. Isso vale também para a programação diária: o documento 26344 (`Docs/PED26344 - 72671.pdf`) traz entregas em 10/12 e 17/12/2026 num horizonte até 03/01/2027, e o DELJIT seguinte tende a repetir a entrega de 17/12. Como cada arquivo gera pedidos novos, a demanda em aberto se acumula a cada release. Com a DEF-016, deixa de existir a sobreposição entre DELFOR e DELJIT. Eliminar o resíduo dos pedidos anteriores (`MATA500`) ou alterar o pedido existente fica fora do escopo.
- **RISK-002**: Resposta da API com aspas simples (fora do padrão JSON). Mitigação: fallback de parse (API-004) e validação na TASK-002.
- **RISK-003**: A senha em `GK_MGRPSW` fica em texto puro no SX6. Mitigação: restringir o acesso ao Configurador; nunca logar (SEC-001).
- **RISK-004**: Arquivo com vários pedidos ou clientes gera vários pedidos (REQ-008). Se um deles falhar, o arquivo fica em `E` com os demais já gerados, e o reprocessamento completa só o que faltou (REQ-011, TEST-029).
- **RISK-005**: Grupo com mais de 99 linhas: `C6_ITEM` tem 2 posições, e a numeração passa a alfanumérica via `Soma1()` (`9A`, `9B`...). Pouco provável no DELJIT (horizonte curto); se ocorrer, validar o limite da MATA410.
- **RISK-006**: `SetDocRead` falha após a gravação, e o arquivo continua pendente na MGR. Coberto por REQ-004 (confirmação na próxima execução, sem duplicar a ZZ0).
- **RISK-007**: O Schedule do ambiente pode não aceitar função com namespace, e o mesmo pode ocorrer com o `StartJob`. Mitigação: job no `appserver.ini` (TASK-036) e wrapper sem namespace para a thread (TASK-030).
- **RISK-008** (aceito — DEF-019): A unidade do arquivo (`EA`) pode diferir de `B1_UM`. Não há conversão: a quantidade é considerada na UM do produto. Se um produto tiver UM diferente da unidade usada pelo cliente, a quantidade do pedido fica errada; orientar o cadastro da SB1 na implantação.
- **RISK-009**: Vários Schedules da Etapa 1 com a mesma conta MGRNET competem pelos mesmos arquivos. Coberto por CON-006 e pela trava global das TASK-016 e TASK-020.
- **RISK-010**: Thread por pedido (PAT-008): cada grupo prepara um ambiente (`RpcSetEnv`), o que leva alguns segundos, e uma falha da thread devolve retorno vazio. Mitigação: volume diário pequeno (DELJIT); `RpcSetType( 3 )` para não consumir licença; retorno vazio tratado como erro do grupo e reprocessamento seguro pela idempotência na SC5 (REQ-011, TEST-030).
- **RISK-011**: Mais de uma amarração SA7 com o mesmo `A7_CODCLI` para o mesmo cliente/loja torna a busca ambígua, e o arquivo vai para erro (TEST-026). Mitigação: orientar o cadastro (um produto por código de item do cliente).
- **RISK-012**: Encerrado na v1.2 — o ano modelo foi desconsiderado (DEF-010).
- **RISK-013**: `C5_NUM` só é único dentro da empresa/filial. Coberto pela ZZ1, que guarda empresa, filial e número de cada pedido.
- **RISK-014**: O cliente precisa ter o mesmo `A1_ZIDEDI` na SA1 da central (roteamento) e na SA1 da empresa produtora (pedido). Se o cadastro divergir, o grupo vai para erro, com a empresa/filial indicada na mensagem. Se a produtora for a central e a SA1 for compartilhada, é o mesmo registro. Se a importação mudar de empresa (DEF-018), o DE-PARA (`A1_ZIDEDI` + `A1_ZFILPRD`) precisa existir também na SA1 da nova central (CON-008).
- **RISK-015**: Encerrado na v1.4 — a TES vem da TES Inteligente para todos os clientes, nacionais e de exportação (DEF-021).
- **RISK-016**: A TES Inteligente depende das regras da SFM em cada empresa/filial produtora (`0101`, `0102`, `0201`). Regra faltando = grupo em erro, sem pedido (TEST-033); regra errada = pedido com TES errada, que a integração não detecta. Mitigação: o fiscal cadastra e valida as regras da operação `GK_MGROPER` antes da homologação; cadastro correto é requisito da Evog (DEF-030, CON-009; TASK-011, TEST-034).
- **RISK-017**: Com a pergunta `MTA410` MV_PAR01 (Sugere Qtd. Liberada) = 1, a `MATA410` sugere `C6_QTDLIB` e libera o pedido na inclusão, contra a DEF-024. Mitigação: a pergunta é forçada para `2` no ExecAuto e `C6_QTDLIB` vai com 0 (TASK-027, TASK-028, TEST-003).
- **RISK-018** (aceito — DEF-036): Se a MGR reenviar o mesmo programa com outro GUI, a integração gera os pedidos de novo, em dobro. A garantia de envio único é da MGR; um pedido em dobro é eliminado manualmente pela Evog.
- **ASSUMPTION-001**: A Evog usa o layout 5.1, versão `02`, confirmado pelos arquivos `GM PEM.txt` e `GM PED.txt`, para todos os clientes (DEF-006); só a programação diária gera pedido (DEF-016).
- **ASSUMPTION-002**: As credenciais e o código `CODI` estão no e-mail `Docs/EMAIL - EDI Evog - Configurações.pdf` (imagem, não lido durante a elaboração deste plano).
- **ASSUMPTION-003**: Cada COMCODE (campo 6, `A1_ZIDEDI`) corresponde a um único cliente/loja em cada empresa (DEF-011). Se um mesmo COMCODE atender plantas (campo 12) que sejam lojas diferentes, a busca fica ambígua e o grupo vai para erro. Confirmado pela DEF-037: um cliente/loja por COMCODE.
- **ASSUMPTION-004**: O preço vem da tabela de preço do cliente (`A1_TABELA` → DA1) na empresa/filial produtora, porque o layout 5.1 não traz preço. Confirmado pela DEF-019.
- **ASSUMPTION-005**: `C5_TIPO = "N"` e `C5_CONDPAG = A1_COND` (DEF-019); TES pela TES Inteligente, com a operação `GK_MGROPER` (DEF-021).
- **ASSUMPTION-006**: A hora de entrega (campos 28/41; ex.: `09:00` na coluna Data do PDF) não é gravada no pedido. Confirmado pela DEF-027.
- **ASSUMPTION-007**: O campo `ZZ0_ASSUNT` (`subject`) foi incluído além da lista original de campos, porque também é devolvido pelo `GetFileInfo` e ajuda na triagem pelo monitor.
- **ASSUMPTION-008**: Registros com `STATUS = 'E'` não são reprocessados automaticamente; o reprocessamento é manual pelo monitor (ALT-007). Registros `D` não são reprocessados. Confirmado pela DEF-038.
- **ASSUMPTION-009**: Em `A1_ZFILPRD`, a empresa ocupa as primeiras posições (`M0_CODIGO`, tamanho de `cEmpAnt`) e a filial as seguintes (`M0_CODFIL`), com o tamanho de filial do SIGAMAT da Evog (DEF-013): 2 + 2 posições (`0101`, `0102`, `0201` — DEF-022).
- **ASSUMPTION-010**: Linha com data de entrega anterior à data do processamento é gravada como veio, e o item já nasce em atraso. Nos fontes-padrão consultados, a inclusão pela `MATA410` não bloqueia `C6_ENTREG` anterior a `dDataBase`; a data vencida só é tratada em relatórios e consultas. Como só o DELJIT gera pedido e o processamento roda a cada 15 minutos, o caso deve ser raro. Confirmado pela DEF-023 (TEST-032).

## 8. Related Specifications / Further Reading

- `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf` — contrato das APIs GetFileInfo, GetFile, SetDocRead e UpLoadFile.
- `Docs/Layouts_Completo_Jun2026v1.pdf` — seção 5.1 (Layout Simplificado de Programação de Entregas — PEM001S/PED001S), págs. 6 a 8.
- `Docs/GM PEM.txt` e `Docs/GM PED.txt` — amostras reais do layout 5.1 (DELFOR e DELJIT).
- `Docs/PED26344 - 72671.pdf` — visualização MGRNET (PED001V) de uma programação diária da GM São Caetano; base dos prints das definições de 14/12/2026 (Emitente, Código do Item/Ano do Modelo, Data e Quantidade).
- `Docs/Fluxo.drawio` e `Docs/Fluxo.drawio.png` — fluxo geral da integração (DEF-001).
- `C:\Users\gusta\.claude\expordic.md` — padrão de update de dicionário.
- `C:\Users\gusta\.claude\advpl_tlpp_reference.md` — convenções AdvPL/TLPP.
- Fontes de referência listados em FILE-009 e FILE-010.
- Fontes-padrão consultados na revisão 1.1: `Framework\Lib912\PROTHEUS\msautopr.prw` (`EnchAuto`), `mata410.prx` (`A410Copia` / `MT410CPY`), `APDA020.PRX` e `AGRUTIL01.PRW` (troca de filial com `FWFilExist`).
- Fontes-padrão consultados na revisão 1.2: `CNTA121.PRW` (`ProcTitSE1`) e `cnta260.prw` (`GCTIncTit`) — ExecAuto em outra empresa/filial via `StartJob` + `RpcSetEnv`; `MATA411.PRW` (`MA411LeXML`) — índice 3 da SA7.
- Fontes-padrão consultados na revisão 1.3: `mata089.prw` (`MaTesInt`, TES Inteligente — DEF-021) e `acLogService.tlpp` / `AGRXLOG.prw` (`LockByName` com empresa e filial `.F.`, trava global — TASK-016 e TASK-020).
- Fontes-padrão consultados na revisão 1.4: `LOJI701.PRW` (`MaTesInt( 2, cTpOpera, cCodCli, cLojCli, "C", cProduto )`, uso de saída para cliente); `EECFAT2.PRW` (`AVMata410`: o SIGAEEC gera o pedido de exportação pela `MATA410`, com `C6_OPER`); `mata410.prx` (`MATA410`, parâmetro `xParamAuto`, e `Ma410PerAut`); `MATV410A.prw` (`A410MultT`: MV_PAR01 da `MTA410` = Sugere Qtd. Liberada); `ATFA126.PRW` (`ATF126Nota`: ExecAuto da `MATA410` com vetor de perguntas).

## 9. Pendências a definir

Situação em 15/12/2026, depois das definições DEF-001 a DEF-038.

### 9.1 Respondidas

| ID | Pendência | Resposta |
|---|---|---|
| PEND-001 | O ano do modelo não existe no layout 5.1 | Desconsiderar o ano; produto só pelo código do item (DEF-010) |
| PEND-002 | Qual informação do EDI vai em `A1_ZIDEDI` | COMCODE do emitente, campo 6 (ex.: `MZ7`) (DEF-011) |
| PEND-003 | `B1_ZCODITE` comporta um código por produto | Usar a SA7 (DEF-012) |
| PEND-004 | `A1_ZFILPRD` com empresa e filial; compartilhamentos | Empresa + filial no mesmo campo; compartilhamentos definidos na implantação (DEF-013) |
| PEND-005 | Arquivo com mais de um pedido do cliente | Um Pedido de Venda por pedido (DEF-014) |
| PEND-006 | Cópia de pedido leva os campos `C5_Z*` | `MT410CPY` aceito (DEF-015) |
| PEND-007 | Regras comerciais (preço, condição, tipo, TES, UM) | Mantidas: `A1_TABELA`, `A1_COND`, `C5_TIPO = "N"`, `GK_MGRTES` e `B1_UM` (DEF-019) |
| PEND-011 | `GM PED.txt` com quantidade zero; falta DELJIT real | Linha com quantidade zero é ignorada; sem arquivo real por enquanto, vale o mapeamento do layout (DEF-017) |
| PEND-012 | Empresa/filial central e cadastro do cliente | Importação em qualquer empresa, inicialmente `01`/`01`; ZZ0 e ZZ1 compartilhadas; o pedido é gerado na empresa/filial do `A1_ZFILPRD` (DEF-018) |
| PEND-013 | Arquivo com mais de um cliente | Um pedido por cliente + pedido do cliente (DEF-020) |
| PEND-008 | Hora de entrega | Não gravar (DEF-027) |
| PEND-009 | Rótulo do diagrama | Corrigido em `Docs/Fluxo.drawio` (DEF-028) |
| PEND-014 | `C6_PEDCLI` | Gravar o pedido do cliente também em `C6_PEDCLI` (DEF-025) |
| PEND-015 | DELFOR na conta MGR | Se a MGR não filtrar, manter o descarte com `D`; novo campo `ZZ0_TPARQ` com o tipo do arquivo (DEF-026) |
| PEND-016 | TES para clientes de exportação | TES Inteligente (`MaTesInt`) para todos os clientes (DEF-021) |
| PEND-017 | Alcance do compartilhamento da ZZ0/ZZ1 | Importar num grupo de empresas por vez; SIGAMAT com as empresas `01` (filiais `01` e `02`) e `02` (filial `01`) (DEF-022) |
| PEND-018 | Data de entrega no passado | Usar a data do arquivo (DEF-023) |
| PEND-019 | Liberação do pedido | Incluir sem liberação (DEF-024) |
| PEND-020 | Tipo de operação da TES Inteligente | Uma operação por filial no `GK_MGROPER`; sem TES reserva; operação e regras SFM definidas pelo fiscal; cadastros corretos são requisito (DEF-030) |
| PEND-021 | Exportação: moeda e SIGAEEC | Moeda 1 (real); a Evog não usará o SIGAEEC (DEF-031) |
| PEND-022 | Cliente atendido por mais de uma empresa/filial | Um cliente, uma filial; cadastro e bloqueio conferidos na empresa produtora (DEF-032) |
| PEND-023 | Aviso de erro | Só o monitor (DEF-033) |
| PEND-024 | Demais campos do pedido | Seguir o padrão do cadastro (DEF-035) |
| PEND-025 | Arquivo reenviado | Gerar os pedidos mesmo assim; a MGR garante o envio único (DEF-036) |
| PEND-026 | Um COMCODE, um cliente/loja | Um cliente/loja por COMCODE (DEF-037) |
| PEND-027 | Parâmetros operacionais | Mantidos: 15 minutos, 3 tentativas, reprocessamento manual (DEF-038) |

### 9.2 Em aberto

Não há pendência de definição em aberto. Resta a PEND-010, que é ação, não decisão. A coluna "Bloqueia" indica a fase que não pode ser concluída sem ela.

| ID | Bloqueia | Pendência | Proposta deste plano | Com quem |
|---|---|---|---|---|
| PEND-010 | Fases 1 e 2 | **Pré-requisitos da v1.0 em aberto (ação, não decisão):** credenciais e `version` da MGRNET (TASK-001), formato real das respostas da API (TASK-002/003), saída HTTPS do AppServer (TASK-004) e conferência de nomes no dicionário (TASK-006). | A Evog providencia depois que o cliente aprovar esta documentação (resposta de 15/12/2026). | Evog + Desenvolvimento |

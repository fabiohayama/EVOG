---
goal: Integração MGRNET x Protheus (Evog) — recepção de arquivos EDI via API e geração automática de Pedido de Venda (MATA410) a partir do layout 5.1
version: 1.0
date_created: 2026-12-12
last_updated: 2026-12-12
owner: Desenvolvimento Protheus — projeto Evog
status: 'Planned'
tags: [feature, integracao, edi, mgrnet, tlpp, job, schedule, mata410, execauto]
---

# Introduction

![Status: Planned](https://img.shields.io/badge/status-Planned-blue)

Este plano descreve a integração entre a API de recepção de arquivos da plataforma **MGRNET** e o ERP **Protheus** da Evog. A integração é composta por duas rotinas automáticas (Job + Schedule), desacopladas pela tabela customizada **ZZ0**:

1. **Etapa 1 — `custom.evog.integracaoMGR.buscaArquivosMGR`**: lista os arquivos disponíveis (`GetFileInfo`), baixa cada arquivo (`GetFile`), grava o conteúdo base64 na ZZ0 com `ZZ0_STATUS = 'P'` e, somente após gravação confirmada, marca o arquivo como lido na MGR (`SetDocRead`).
2. **Etapa 2 — `custom.evog.integracaoMGR.processaPedidos`**: lê os registros pendentes da ZZ0, decodifica o base64 para texto (`ZZ0_TEXTO`), interpreta o **layout 5.1 – Simplificado de Programação de Entregas (Diária e Mensal)** e inclui o Pedido de Venda via `MSExecAuto` da `MATA410`. Sucesso → `ZZ0_STATUS = 'I'` + `ZZ0_PEDIDO`; erro → `ZZ0_STATUS = 'E'` + log em `ZZ0_RESULT`.

Fluxo resumido (equivalente ao diagrama `Docs/Fluxo.drawio`):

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
                   -> validações / DE-PARA -> MSExecAuto MATA410 (op. 3)
                   -> sucesso: STATUS=I, ZZ0_PEDIDO=C5_NUM | erro: STATUS=E, ZZ0_RESULT=log
```

Fora do escopo deste plano: API de transmissão `UpLoadFile` (envio de ASN/DESADV), layouts 5.2/5.3/5.4/5.5 e substituição/eliminação de pedidos de programações anteriores (ver RISK-001).

## 1. Requirements & Constraints

### 1.1 Requisitos funcionais

- **REQ-001**: A Etapa 1 deve ser implementada no fonte `custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` e ser executável por Job (`u_jBuscaArquivosMGR`) e por Schedule (`u_sBuscaArquivosMGR`).
- **REQ-002**: A Etapa 1 chama `GetFileInfo` uma vez por execução. Para cada item do array `body` chama `GetFile` com o `gui` do item, grava a ZZ0 e, em caso de sucesso, chama `SetDocRead` com o mesmo `gui`.
- **REQ-003**: `SetDocRead` só pode ser chamada quando as três condições forem verdadeiras: (a) `GetFile` retornou `rc = "00"`; (b) o `body` do `GetFile` não está vazio; (c) a gravação na ZZ0 foi confirmada pela releitura do registro (TASK-015). Em qualquer outro caso, `SetDocRead` não é chamada e o arquivo continua pendente na MGR para novo download.
- **REQ-004**: Antes de chamar `GetFile`, a Etapa 1 verifica se o `gui` já existe na ZZ0 (índice 2: `ZZ0_FILIAL+ZZ0_GUI`). Se existir, não baixa nem inclui de novo e chama apenas `SetDocRead`. Isso recupera o caso "gravação OK + `SetDocRead` falhou" da execução anterior.
- **REQ-005**: A Etapa 2 deve ser implementada no fonte `custom.evog.integracaoMGR.processaPedidos.tlpp` e ser executável por Job (`u_jProcessaPedidos`), por Schedule (`u_sProcessaPedidos`) e por chamada direta `u_processaPedidos( cIdZZ0 )` (reprocessamento pelo monitor).
- **REQ-006**: A Etapa 2 seleciona os registros com `ZZ0_STATUS = 'P'` da filial corrente, ordenados por `ZZ0_DATA, ZZ0_DATINC, ZZ0_HRINC, R_E_C_N_O_` (programações mais antigas primeiro). Se `cIdZZ0` for informado, processa somente o registro com `ZZ0_ID = cIdZZ0` e `ZZ0_STATUS IN ('P','E')`.
- **REQ-007**: Para cada registro, a Etapa 2 executa, nesta ordem: (1) `Decode64( ZZ0_BASE64 )` gravado em `ZZ0_TEXTO`; (2) verificação de idempotência (REQ-011); (3) parse do layout 5.1; (4) validações e DE-PARA; (5) `MSExecAuto` da `MATA410` com opção 3 (inclusão); (6) gravação do resultado.
- **REQ-008**: Granularidade: **1 registro ZZ0 (= 1 arquivo) gera no máximo 1 Pedido de Venda** (1 SC5), com 1 item SC6 por linha válida do arquivo. Se as linhas válidas de um arquivo resultarem em mais de um cliente/loja, o registro vai para `E` com a mensagem `Arquivo contém mais de um cliente/loja: <lista>`.
- **REQ-009**: Linhas com quantidade de entrega (campo 29) menor ou igual a zero são ignoradas. Arquivo sem nenhuma linha válida termina com `ZZ0_STATUS = 'I'`, `ZZ0_PEDIDO` vazio e `ZZ0_RESULT = "Arquivo sem quantidades a programar"`.
- **REQ-010**: O tipo de release (campo 5: `1`=DELFOR/mensal, `2`=DELJIT/diária, `3`=Atraso) é filtrado pelo parâmetro `GK_MGRTPRL` (default `"12"`). Arquivo com tipo de release fora do parâmetro termina com `ZZ0_STATUS = 'I'`, `ZZ0_PEDIDO` vazio e `ZZ0_RESULT = "Tipo de release <x> não configurado para gerar pedido (GK_MGRTPRL)"`.
- **REQ-011**: Idempotência: o cabeçalho do pedido recebe `C5_ZIDZZ0 = ZZ0_ID`. Antes do ExecAuto, a Etapa 2 busca na SC5 um registro com `C5_ZIDZZ0 = ZZ0_ID` (não deletado). Se encontrar, grava `ZZ0_STATUS = 'I'` e `ZZ0_PEDIDO = C5_NUM` sem executar novo ExecAuto. Isso evita pedido duplicado quando o job cai entre o commit da MATA410 e a atualização da ZZ0.
- **REQ-012**: Todas as inconsistências de validação de um arquivo (cliente, produtos, preços, TES) são acumuladas e gravadas juntas em `ZZ0_RESULT`, numa única tentativa. O ExecAuto só é executado se não houver nenhuma inconsistência.
- **REQ-013**: Toda mensagem gravada em `ZZ0_RESULT` é acrescentada ao conteúdo anterior no formato `fwTimeStamp( 2 ) + CRLF + mensagem + CRLF` (histórico preservado), e toda finalização de processamento atualiza `ZZ0_DTPROC = Date()` e `ZZ0_HRPROC = Time()`.
- **REQ-014** (recomendado, fora da especificação original): monitor `custom.evog.integracaoMGR.monitor.tlpp` (FWMBrowse da ZZ0 com legendas P/I/E, Visualizar, Reprocessar registros `E` e Importar arquivo manualmente para contingência e testes).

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

### 1.3 Dicionário — tabela ZZ0 (nova)

SX2: alias `ZZ0`, descrição `Arquivos EDI MGRNET`, modo de compartilhamento **Exclusivo** (filial, unidade e empresa), `X2_UNICO = ZZ0_FILIAL+ZZ0_ID`.

| Campo | Tipo | Tam | Dec | Título (≤12) | Descrição (≤25) | Conteúdo / origem |
|---|---|---|---|---|---|---|
| ZZ0_FILIAL | C | SXG 033 | 0 | Filial | Filial do Sistema | `FWxFilial( "ZZ0" )` |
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
| ZZ0_STATUS | C | 1 | 0 | Status | Status processamento | Combo `P=Pendente;I=Integrado;E=Erro`, inicializador `"P"` |
| ZZ0_TEXTO | M | 10 | 0 | Conteudo | Conteudo em texto | `Decode64( ZZ0_BASE64 )` |
| ZZ0_PEDIDO | C | 6 | 0 | Pedido | Pedido de venda gerado | `SC5->C5_NUM` |
| ZZ0_RESULT | M | 10 | 0 | Resultado | Log de processamento | Mensagens de erro/sucesso (REQ-013) |

- **DIC-001**: Campos em browse (`X3_BROWSE = 'S'`): `ZZ0_STATUS`, `ZZ0_DATA`, `ZZ0_ARQUIV`, `ZZ0_GUI`, `ZZ0_PEDIDO`, `ZZ0_DATINC`, `ZZ0_HRINC`. Todos os campos são visualizados (`X3_VISUAL = 'V'`), porque a tabela só é alimentada por rotina.
- **DIC-002**: Índices (SIX):

| Ordem | Chave | Descrição |
|---|---|---|
| 1 | `ZZ0_FILIAL+ZZ0_ID` | Filial + ID |
| 2 | `ZZ0_FILIAL+ZZ0_GUI` | Filial + GUI |
| 3 | `ZZ0_FILIAL+ZZ0_STATUS+DTOS(ZZ0_DATA)` | Filial + Status + Data Msg |

- **DIC-003**: Campos novos em tabelas-padrão:

| Campo | Tipo | Tam | Título | Descrição | Finalidade |
|---|---|---|---|---|---|
| A1_ZMGRCLI | C | 14 | Cod.Cli MGR | Cod. cliente no EDI MGR | DE-PARA: campo 6 do layout 5.1 (ex.: `MZ7`) |
| A1_ZMGRFAB | C | 5 | Fabrica MGR | Cod. fabrica no EDI MGR | DE-PARA: campo 12 do layout 5.1 (ex.: `72506`) |
| C5_ZIDZZ0 | C | 36 | ID EDI MGR | ID registro ZZ0 origem | Rastreabilidade e idempotência (REQ-011) |

### 1.4 Parâmetros (SX6)

| Parâmetro | Tipo | Default | Descrição |
|---|---|---|---|
| GK_MGRURL | C | `https://api.mgrnet.com.br` | URL base da API MGRNET (permite apontar para mock em testes) |
| GK_MGRUSR | C | (vazio) | Usuário na plataforma MGRNET |
| GK_MGRPSW | C | (vazio) | Senha na plataforma MGRNET (ver SEC-001 e RISK-003) |
| GK_MGRVER | C | (vazio) | Valor do atributo `version` (`Client.<CODI>.1`) |
| GK_MGRTENT | N | 3 | Total de tentativas por chamada de API (API-003) |
| GK_MGRTPRL | C | `12` | Tipos de release que geram pedido (1=DELFOR, 2=DELJIT, 3=Atraso) |
| GK_MGRTES | C | (vazio) | TES de saída usada em `C6_TES`; vazio = inconsistência de validação |
| GK_MGRLOG | C | `\mgr\logs\` | Diretório no servidor para logs de exceção (errorHandling) |
| GK_MGRIMP | C | `\mgr\import\` | Diretório no servidor para importação manual (monitor) |

O prefixo `GK_` segue o padrão dos projetos de referência (`GK_RDSTTKN`, `GK_ONSUPTE`).

### 1.5 Mapeamento layout 5.1 → Pedido de Venda

| Origem (layout 5.1) | Destino Protheus | Regra |
|---|---|---|
| Campo 6 (022-035) + Campo 12 (088-092) | `C5_CLIENTE`, `C5_LOJACLI` | SA1 com `A1_ZMGRCLI = PadR(AllTrim(campo6))`, `A1_ZMGRFAB = PadR(AllTrim(campo12))` e `A1_MSBLQL <> '1'`. Zero ou mais de um registro = inconsistência `Cliente não encontrado/ambíguo para <campo6>/<campo12>` |
| (SA1) | `C5_TIPO` | Fixo `"N"` |
| (SA1) | `C5_CONDPAG` | `SA1->A1_COND`; vazio = inconsistência `Cliente sem condição de pagamento` |
| (SA1) | `C5_TABELA` | `SA1->A1_TABELA`; vazio = inconsistência `Cliente sem tabela de preço` |
| — | `C5_EMISSAO` | `dDataBase` |
| `ZZ0_ID` | `C5_ZIDZZ0` | REQ-011 |
| Campo 25 (254-283) ou Campo 24 (224-253) | `C6_PRODUTO` | Se o campo 25 não estiver vazio e existir em SB1 (`B1_MSBLQL <> '1'`), usa o campo 25. Senão, SA7 índice 3 (`A7_FILIAL+A7_CLIENTE+A7_LOJA+A7_CODCLI`) com `A7_CODCLI = campo 24` → `A7_PRODUTO`. Não encontrado = inconsistência `Item cliente <campo24> sem amarração Produto x Cliente (SA7)` |
| Campo 29 (295-311) | `C6_QTDVEN` | `Val( campo29 ) / 10000` (4 decimais implícitos; `00000000010400000` = 1040) |
| (DA1) | `C6_PRCVEN`, `C6_PRUNIT` | `MaTabPrVen( C5_TABELA, C6_PRODUTO, C6_QTDVEN, C5_CLIENTE, C5_LOJACLI, 1, dDataBase )`; resultado `<= 0` = inconsistência `Produto <cod> sem preço na tabela <tab>` |
| `GK_MGRTES` | `C6_TES` | Parâmetro vazio = inconsistência `Parâmetro GK_MGRTES não preenchido` |
| Campo 27 (285-292) | `C6_ENTREG` | `SToD( campo27 )`; data inválida = inconsistência de layout |
| Campo 11 (076-087) | `C6_PEDCLI` | `Left( AllTrim( campo11 ), GetSX3Cache( "C6_PEDCLI", "X3_TAMANHO" ) )` |
| Sequencial | `C6_ITEM` | Primeiro item `StrZero( 1, GetSX3Cache( "C6_ITEM", "X3_TAMANHO" ) )`; seguintes com `Soma1()` |
| Campo 30 (312-314) | — | Não usado: a quantidade é considerada na UM do produto (`B1_UM`) — RISK-008 |
| Campos 28 / 41 (hora) | — | Não gravados: SC6 não tem campo-padrão de hora de entrega — ASSUMPTION-006 |

Ordem dos itens: as linhas válidas são ordenadas por `C6_PRODUTO + DTOS(C6_ENTREG)` antes de numerar `C6_ITEM`.

### 1.6 Posições do layout 5.1 (referência para o parser)

Fonte: `Docs/Layouts_Completo_Jun2026v1.pdf`, seção 5.1. As posições abaixo foram realinhadas (a tabela do PDF fica desalinhada quando extraída em texto) e conferidas contra `Docs/GM PEM.txt` (linhas de 562 posições) e `Docs/GM PED.txt` (632 posições). Campos numéricos vêm alinhados à direita com zeros; alfanuméricos, à esquerda com brancos; cada registro termina com CRLF.

| Nº | Campo | Tipo | Tam | De | Até | Observação | Chave no parser |
|---|---|---|---|---|---|---|---|
| 1 | Versão do layout | N | 2 | 001 | 002 | `02` nas amostras | versao |
| 2 | Código da customização | A | 4 | 003 | 006 | `0000` | customizacao |
| 3 | Data de criação do arquivo | N | 8 | 007 | 014 | AAAAMMDD | dataCriacao |
| 4 | Hora de criação do arquivo | N | 6 | 015 | 020 | HHMMSS | horaCriacao |
| 5 | Tipo de release | N | 1 | 021 | 021 | 1=DELFOR, 2=DELJIT, 3=Atraso | tipoRelease |
| 6 | CNPJ/código cliente | N | 14 | 022 | 035 | Amostras: `MZ7` | codCliente |
| 7 | CNPJ/código empresa | N | 14 | 036 | 049 | Amostras: `4QX` | codEmpresa |
| 8 | Data do movimento | N | 8 | 050 | 057 | AAAAMMDD | dataMovimento |
| 9 | Número do programa do cliente | A | 10 | 058 | 067 | | nrPrograma |
| 10 | Data do programa do cliente | N | 8 | 068 | 075 | AAAAMMDD | dataPrograma |
| 11 | Pedido | A | 12 | 076 | 087 | | pedidoCliente |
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
| 23 | Quantidade da entrega acumulada | N | 14 | 210 | 223 | | qtdAcumulada |
| 24 | Código item cliente | A | 30 | 224 | 253 | | itemCliente |
| 25 | Código item empresa | A | 30 | 254 | 283 | | itemEmpresa |
| 26 | Tipo de fornecimento | A | 1 | 284 | 284 | | tipoFornecimento |
| 27 | Data da entrega | N | 8 | 285 | 292 | AAAAMMDD | dataEntrega |
| 28 | Hora da entrega | N | 2 | 293 | 294 | | horaEntrega |
| 29 | Quantidade entrega | N | 17 | 295 | 311 | 4 decimais | qtdEntrega |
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

### 1.7 Segurança

- **SEC-001**: Usuário e senha da MGRNET são lidos somente de `GK_MGRUSR`/`GK_MGRPSW`. Nunca podem aparecer no código-fonte, em `conout`, em arquivos de log, em `ZZ0_RESULT` nem em coleções Postman versionadas.
- **SEC-002**: A classe `ApiMGR` **não** herda de `ApiRest` (EAFramework da Ipanema), porque `ApiRest:onExec()` grava o corpo da requisição (`::cJson`) no console e em arquivo, e esse corpo contém `usr` e `psw`. A `ApiMGR` usa `FWRest` diretamente, com log mascarado.
- **SEC-003**: O `body` do `GetFile` (base64) não é escrito no console. Logar apenas `gui`, `filename`, `size` e o tamanho do base64 recebido.
- **SEC-004**: Na validação manual (TASK-002/003), as credenciais ficam em variáveis de ambiente do Postman/curl e não são salvas em arquivos do repositório.

### 1.8 Restrições

- **CON-001**: Fontes em TLPP (`.tlpp`) e update em `.prw`, todos gravados em **cp1252** com fim de linha CRLF (mesmo padrão dos fontes de referência e exigência do compilador).
- **CON-002**: Nomes de campo com até 10 caracteres, títulos com até 12 e descrições com até 25 (padrão EXPORDIC).
- **CON-003**: Somente as APIs de recepção (`GetFileInfo`, `GetFile`, `SetDocRead`) estão no escopo. `UpLoadFile` fica fora.
- **CON-004**: Somente o layout 5.1 é interpretado. Conteúdo que não atenda LAY-001/LAY-003 vai para `ZZ0_STATUS = 'E'`.
- **CON-005**: O alias `ZZ0` e os campos `A1_ZMGRCLI`, `A1_ZMGRFAB` e `C5_ZIDZZ0` não podem existir no dicionário do ambiente Evog antes do update (TASK-006). A ZZ0 da Ipanema (OnSupply) é de outro cliente e não deve ser copiada.
- **CON-006**: `GetFileInfo` devolve todos os arquivos da conta MGRNET, sem distinguir filial. O Schedule da Etapa 1 deve ser cadastrado para **uma única** empresa/filial por conta MGRNET.

### 1.9 Diretrizes

- **GUD-001**: Usar o `plugadvpl` em toda análise e edição: após criar ou alterar cada fonte, rodar `plugadvpl --root "C:\Users\gusta\OneDrive\Documentos\Clientes" reindex <arquivo>` e `plugadvpl --root "C:\Users\gusta\OneDrive\Documentos\Clientes" lint <arquivo>`, e corrigir os findings `critical`.
- **GUD-002**: Bloco `Protheus.doc` em toda função, classe e método (`@type`, `@version`, `@author`, `@since`, `@param`, `@return`).
- **GUD-003**: Consultas SQL com `FWExecStatement` e parâmetros `?` (`setString`/`setNumeric`), sempre filtrando `D_E_L_E_T_ = ' '` e `<ALIAS>_FILIAL = FWxFilial(...)`.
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

## 2. Implementation Steps

### Implementation Phase 1

- GOAL-001: Validar o acesso à API MGRNET, confirmar o formato real das respostas e fechar os defaults de negócio antes de codificar (fase de bloqueio: as fases seguintes só começam com todas as tarefas desta concluídas).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-001 | Obter com a Evog/MGR: usuário MGRNET, senha, código `CODI` da empresa e o valor exato de `version`. O arquivo `Docs/EMAIL - EDI Evog - Configurações.pdf` é só imagem (sem texto extraível) e deve ser consultado visualmente. Os valores vão apenas para os parâmetros SX6 (TASK-011), nunca para o repositório (SEC-001). | | |
| TASK-002 | Com Postman CLI ou curl (credenciais em variáveis de ambiente — SEC-004), executar `POST https://api.mgrnet.com.br/getfileinfo` e registrar na seção 7: (a) se a resposta usa aspas duplas ou simples (API-004); (b) a resposta quando não há arquivos (`rc = "00"` com `body` vazio/array vazio, ou `rc = "99"`); (c) o tipo de `size` (número ou texto). **Não chamar `setdocread` nesta validação.** | | |
| TASK-003 | Executar `POST /getfile` com um `gui` retornado na TASK-002, decodificar o base64 localmente e confirmar que o conteúdo segue o layout 5.1 (posições 001-002 = versão, posição 021 = tipo de release, linhas de 334 a 632 posições, CRLF) e qual é o encoding (ASCII/cp1252). Guardar o arquivo decodificado fora do repositório, como massa de teste. | | |
| TASK-004 | Confirmar com a infraestrutura da Evog que o AppServer que roda os jobs tem saída HTTPS para `api.mgrnet.com.br:443` e SSL/TLS configurado para `FWRest` com https. | | |
| TASK-005 | Validar com a Evog e registrar o aceite na seção 7 (ASSUMPTION-003 a 005 e RISK-001): DE-PARA de cliente por `A1_ZMGRCLI` + `A1_ZMGRFAB`; produto pela SA7; preço pela tabela `A1_TABELA`; TES em `GK_MGRTES`; `GK_MGRTPRL = "12"`; e o tratamento de programações substituídas (RISK-001). | | |
| TASK-006 | No ambiente Evog (SIGACFG ou consulta ao SX2/SX3), confirmar que não existem o alias `ZZ0` nem os campos `A1_ZMGRCLI`, `A1_ZMGRFAB` e `C5_ZIDZZ0` (CON-005). Se algum existir, parar e redefinir nomes neste plano antes da Fase 2. | | |
| TASK-007 | Criar no repositório `c:\Users\gusta\OneDrive\Documentos\Clientes\Evog\EVOG` as pastas `Integracoes\MGR\` e `Integracoes\MGR\Update\`. | | |

### Implementation Phase 2

- GOAL-002: Criar o dicionário (tabela ZZ0, campos em SA1/SC5, índices e parâmetros) com o update `UPDMGR01` e cadastrar os DE-PARA.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-008 | Criar `Integracoes\MGR\Update\UPDMGR01.prw` (User Function `UPDMGR01( cEmpAmb, cFilAmb )`) copiando o esqueleto fixo de `C:\Users\gusta\.claude\expordic.md` (seções 3.1 a 3.4). No `FSTProc`, chamar na ordem da seção 3.3: `FSAtuSX2` (ZZ0 — seção 1.3), `FSAtuSX3` (campos da ZZ0 + DIC-003, com `ZZ0_FILIAL` no grupo SXG 033 e combo de `ZZ0_STATUS` igual em `X3_CBOX`/`X3_CBOXSPA`/`X3_CBOXENG`), `FSAtuSIX` (DIC-002), `FSAtuSX6` (seção 1.4), `FSAtuHlp` (um help por campo de negócio) e o bloco `X31UpdTable` para ZZ0, SA1 e SC5. | | |
| TASK-009 | Conferir o checklist da seção 6 do `expordic.md`, converter o arquivo para cp1252 (skill `utf8-to-cp1252-conversion` ou o comando da seção 7 do `expordic.md`), rodar `reindex` e `lint` (GUD-001) e compilar (GUD-006). | | |
| TASK-010 | Executar `U_UPDMGR01` no ambiente de homologação com acesso exclusivo e verificar: tabela ZZ0 criada no banco com os 3 índices; campos `A1_ZMGRCLI`, `A1_ZMGRFAB` e `C5_ZIDZZ0` visíveis nos cadastros; os 9 parâmetros `GK_MGR*` presentes no SX6. | | |
| TASK-011 | Preencher os parâmetros `GK_MGRUSR`, `GK_MGRPSW`, `GK_MGRVER` (TASK-001) e `GK_MGRTES`. Cadastrar os DE-PARA: em SA1, `A1_ZMGRCLI`/`A1_ZMGRFAB` de cada planta GM (ex.: `MZ7`/`72506` = Rosario, do `GM PEM.txt`; a planta `72671` São Caetano aparece em `Docs/PED26344 - 72671.pdf`); em SA7, a amarração de cada item do cliente (ex.: `26306724`, `52032530`); em DA0/DA1, a tabela de preço vinculada em `A1_TABELA` com esses produtos. Criar no servidor os diretórios `\mgr\logs\` e `\mgr\import\`. | | |

### Implementation Phase 3

- GOAL-003: Criar as classes de apoio (cliente da API, tabela ZZ0 e parser do layout 5.1), testáveis isoladamente.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-012 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.apiMGR.tlpp` (`namespace custom.evog.integracaoMGR`, includes `totvs.ch`, `protheus.ch`, `tlpp-core.th`) com `class ApiMGR`. Dados privados: `cUrl`, `cUsr`, `cPsw`, `cVersion`, `nTentativas`, `cError`, `cRc`, `xBody`. Métodos públicos: `new()` (lê `GK_MGRURL`, `GK_MGRUSR`, `GK_MGRPSW`, `GK_MGRVER` e `GK_MGRTENT` via `superGetMv`); `getFileInfo() as logical` (POST `/getfileinfo` com `{usr,psw,version}`; em sucesso, `xBody` = array de `JsonObject`; array vazio também conta como sucesso); `getFile( cGui ) as logical` (POST `/getfile` com `{usr,psw,gui,version}`; em sucesso, `xBody` = string base64 não vazia); `setDocRead( cGui ) as logical` (POST `/setdocread`); `getBody()`, `getRc()`, `getError()`. Método privado `post( cPath, jBody ) as logical`: laço de 1 até `nTentativas` com `FWRest():New( ::cUrl )`, `setPath( cPath )`, `setPostParams( jBody:toJson() )`, `post( { "Content-Type: application/json" } )`; em sucesso HTTP, `decodeUtf8( getResult() )` e parse conforme API-004; sai do laço quando `rc = "00"`. Logs (GUD-005) só com rota, tentativa, `rc` e quantidade/tamanho — nunca `jBody` (SEC-001/SEC-003). | | |
| TASK-013 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.tabelaZZ0.tlpp` (`namespace custom.evog.integracaoMGR`) com `class TabelaZZ0` e métodos estáticos (PAT-002): `existeGui( cGui ) as numeric` (índice 2; devolve o `Recno` ou 0); `incluiArquivo( jInfo, cBase64 ) as character` (`recLock( "ZZ0", .T. )` preenchendo os campos da seção 1.3 com `ZZ0_STATUS = "P"`, `ZZ0_ID = FWUUIDV4()`, `ZZ0_DATINC = Date()`, `ZZ0_HRINC = Time()`; depois do `msUnlock()`, reposiciona pelo `Recno` gravado e confirma `ZZ0_GUI == jInfo["gui"]` e `Len( AllTrim( ZZ0_BASE64 ) ) == Len( cBase64 )`; devolve `ZZ0_ID` se confirmado, `""` caso contrário); `gravaTexto( nRecno, cTexto )`; `gravaResultado( nRecno, cStatus, cMensagem, cPedido )` (grava status, pedido se informado, acrescenta mensagem conforme REQ-013 e atualiza `ZZ0_DTPROC`/`ZZ0_HRPROC`). | | |
| TASK-014 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.layout51.tlpp` (`namespace custom.evog.integracaoMGR`) com `class Layout51` e métodos estáticos: `parse( cTexto ) as array` (remove `Chr(13)`, divide por `Chr(10)` com `StrTokArr2( cTexto, Chr(10), .F. )`, ignora linhas vazias (LAY-002) e devolve um array de `JsonObject`, um por linha, com as chaves da seção 1.6 + `linha` (número) + `tamanho` (`Len` da linha). Valores via `SubStr( cLinha, nDe, nTam )`; numéricos convertidos: `qtdEntrega = Val(...)/10000`, `nrPacotes = Val(...)/1000`, `qtdPorEmb`/`qtdAcumulada` com `Val(...)`; datas mantidas como string AAAAMMDD); `valida( jLinha ) as character` (aplica LAY-001, LAY-003, data de entrega válida com `!Empty( SToD(...) )` e campo 24 ou 25 preenchido; devolve `""` se válida ou a mensagem de inconsistência). | | |
| TASK-015 | Para os três fontes das TASK-012 a 014: Protheus.doc (GUD-002), conversão para cp1252 (CON-001), `reindex`/`lint` (GUD-001) e compilação (GUD-006). | | |

### Implementation Phase 4

- GOAL-004: Implementar a Etapa 1 (busca dos arquivos na MGR, gravação na ZZ0 e confirmação de leitura).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-016 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` com `namespace custom.evog.integracaoMGR.buscaArquivosMGR`, `using namespace custom.evog.integracaoMGR` e includes `totvs.ch`, `protheus.ch`, `topconn.ch`, `tbiconn.ch`, `tlpp-core.th`. Implementar `user function jBuscaArquivosMGR( cEmpX, cFilX )` e `user function sBuscaArquivosMGR( aEmpFil )` conforme PAT-001, com `lockByName( "MGR_BUSCAARQ", .T., .T. )`, chamando `u_buscaArquivosMGR()`. | | |
| TASK-017 | Implementar `user function buscaArquivosMGR()`: (1) `oApi := ApiMGR():new()`; se `GK_MGRUSR`, `GK_MGRPSW` ou `GK_MGRVER` estiver vazio, registra no log e encerra; (2) `oApi:getFileInfo()`; se falhar, registra `getError()` e encerra; se o array vier vazio, registra "nenhum arquivo" e encerra; (3) para cada `jInfo`: (3a) `nRecno := TabelaZZ0():existeGui( jInfo["gui"] )`; se `nRecno > 0`, chama `oApi:setDocRead( jInfo["gui"] )`, registra o resultado e passa ao próximo (REQ-004); (3b) `oApi:getFile( jInfo["gui"] )`; se falhar, registra e passa ao próximo sem `setDocRead` (REQ-003); (3c) `cId := TabelaZZ0():incluiArquivo( jInfo, oApi:getBody() )`; se `cId` vier vazio, registra "falha na gravação" e passa ao próximo sem `setDocRead`; (3d) `oApi:setDocRead( jInfo["gui"] )` e registra o resultado (em falha, o arquivo fica gravado e será confirmado pelo passo 3a na próxima execução). Cada GUI fica dentro de `TRY/CATCH` (PAT-004) para que a falha de um arquivo não interrompa os demais. Ao final, registra no console os totais: listados, baixados, gravados, confirmados e com erro. | | |
| TASK-018 | Implementar `static function errorHandling( oError, cGui )`: grava `oError:ERRORSTACK` em `GK_MGRLOG + "buscaArquivosMGR_" + fwTimeStamp() + ".txt"` (cria o diretório com `makeDir` se não existir) e faz `conout` com GUI e nome do arquivo de log. Não grava credenciais. | | |
| TASK-019 | Protheus.doc, cp1252, `reindex`/`lint` e compilação do fonte. | | |

### Implementation Phase 5

- GOAL-005: Implementar a Etapa 2 (conversão do conteúdo, interpretação do layout 5.1 e inclusão do Pedido de Venda via MATA410).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-020 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.processaPedidos.tlpp` com `namespace custom.evog.integracaoMGR.processaPedidos`, `using namespace custom.evog.integracaoMGR` e os mesmos includes da TASK-016. Implementar `user function jProcessaPedidos( cEmpX, cFilX, cIdZZ0 )` e `user function sProcessaPedidos( aEmpFil )` conforme PAT-001, com `lockByName( "MGR_PROCPED", .T., .T. )`, chamando `u_processaPedidos( cIdZZ0 )`. | | |
| TASK-021 | Em `user function processaPedidos( cIdZZ0 )`: declarar `private lMsHelpAuto`, `lMsErroAuto`, `lAutoErrNoFile := .T.` e `nZZ0Recno`, e fazer backup de `MV_PAR01..MV_PAR60` (PAT-003). Montar a consulta com `FWExecStatement` (GUD-003): `SELECT ZZ0.R_E_C_N_O_ ZZ0RECNO FROM ZZ0 WHERE D_E_L_E_T_ = ' ' AND ZZ0_FILIAL = ?`, com `AND ZZ0_STATUS = 'P'` sem `cIdZZ0`, ou `AND ZZ0_ID = ? AND ZZ0_STATUS IN ('P','E')` com `cIdZZ0`, e `ORDER BY ZZ0_DATA, ZZ0_DATINC, ZZ0_HRINC, R_E_C_N_O_` (REQ-006). Iterar os registros com `TRY/CATCH` por registro, chamando `static function processaRegistro( nRecno )`. Ao final, restaurar os `MV_PAR` e as áreas. | | |
| TASK-022 | Em `processaRegistro( nRecno )`, primeiro passo: posicionar a ZZ0 pelo `Recno`; `cTexto := Decode64( AllTrim( ZZ0->ZZ0_BASE64 ) )`; `TabelaZZ0():gravaTexto( nRecno, cTexto )`; se `cTexto` estiver vazio, `gravaResultado( nRecno, "E", "Conteúdo base64 vazio ou inválido" )` e retorna. | | |
| TASK-023 | Idempotência (REQ-011): consultar `SC5` com `C5_FILIAL = ?`, `C5_ZIDZZ0 = ?` e `D_E_L_E_T_ = ' '`. Se houver registro, `gravaResultado( nRecno, "I", "Pedido " + C5_NUM + " já existente para este arquivo", C5_NUM )` e retorna. | | |
| TASK-024 | Parse e filtros: `aLinhas := Layout51():parse( cTexto )`; acumular em `aErros` o retorno de `Layout51():valida()` de cada linha (REQ-012); se `aErros` não estiver vazio, `gravaResultado( "E" )` com as mensagens e retorna. Aplicar REQ-010 com o `tipoRelease` da primeira linha (se diferente de `GK_MGRTPRL`, grava `I` com a mensagem e retorna) e REQ-009 (remover linhas com `qtdEntrega <= 0`; sem linhas restantes, grava `I` com `"Arquivo sem quantidades a programar"` e retorna). | | |
| TASK-025 | Resolver o cliente (seção 1.5): montar a lista distinta de pares `codCliente`/`fabrica` das linhas restantes; mais de um par → inconsistência REQ-008; um par → consulta SA1 com `FWExecStatement` (`A1_FILIAL = ?`, `A1_ZMGRCLI = ?`, `A1_ZMGRFAB = ?`, `A1_MSBLQL <> '1'`, `D_E_L_E_T_ = ' '`); exatamente um registro → posicionar SA1; validar `A1_COND` e `A1_TABELA` (inconsistências da seção 1.5). Validar se `GK_MGRTES` está preenchido. | | |
| TASK-026 | Resolver produto e preço de cada linha (seção 1.5): produto pelo campo 25 em SB1 ou pela SA7 índice 3 (`SA7->( DBSetOrder( 3 ) )`, `DBSeek( FWxFilial("SA7") + SA1->A1_COD + SA1->A1_LOJA + PadR( itemCliente, GetSX3Cache( "A7_CODCLI", "X3_TAMANHO" ) ) )`); preço com `MaTabPrVen( SA1->A1_TABELA, cProduto, nQtd, SA1->A1_COD, SA1->A1_LOJA, 1, dDataBase )`. Acumular todas as inconsistências (REQ-012); se houver alguma, `gravaResultado( "E" )` com a lista e retorna. | | |
| TASK-027 | Montar os vetores. `aCabec`: `{"C5_TIPO","N",Nil}`, `{"C5_CLIENTE",SA1->A1_COD,Nil}`, `{"C5_LOJACLI",SA1->A1_LOJA,Nil}`, `{"C5_CONDPAG",SA1->A1_COND,Nil}`, `{"C5_TABELA",SA1->A1_TABELA,Nil}`, `{"C5_EMISSAO",dDataBase,Nil}`, `{"C5_ZIDZZ0",ZZ0->ZZ0_ID,Nil}`. `aItens`: um array por linha, ordenado conforme a seção 1.5, com `C6_ITEM`, `C6_PRODUTO`, `C6_QTDVEN`, `C6_PRCVEN`, `C6_PRUNIT`, `C6_TES`, `C6_ENTREG` e `C6_PEDCLI`. Ordenar com `aCabec := FWVetByDic( aCabec, "SC5" )` e `aItens := FWVetByDic( aItens, "SC6", .T. )`. Não enviar `C6_VALOR` (calculado pelo gatilho); se a homologação acusar divergência de valor, incluir `{"C6_VALOR", A410Arred( nQtd * nPrc, "C6_VALOR" ), Nil}`. | | |
| TASK-028 | Executar o ExecAuto (PAT-003): `setFunName( "MATA410" )`, `lMsErroAuto := .F.`, `MSExecAuto( { \|x,y,z\| MATA410( x, y, z ) }, aCabec, aItens, 3 )`. Erro: `rollBackSx8()`, concatenar `getAutoGRLog()` e `gravaResultado( nRecno, "E", cLog )`. Sucesso: `confirmSX8()`, obter `C5_NUM` pela mesma consulta da TASK-023 (não depender do posicionamento da SC5 após o ExecAuto) e `gravaResultado( nRecno, "I", "Pedido " + C5_NUM + " gerado com " + n + " item(ns)", C5_NUM )`. Restaurar `setFunName` ao valor anterior. | | |
| TASK-029 | Implementar `static function errorHandling( oError )` (PAT-004): `TabelaZZ0():gravaResultado( nZZ0Recno, "E", oError:ERRORSTACK )` e arquivo em `GK_MGRLOG + "processaPedidos_" + fwTimeStamp() + ".txt"`. | | |
| TASK-030 | Protheus.doc, cp1252, `reindex`/`lint` e compilação do fonte. | | |

### Implementation Phase 6

- GOAL-006: Disponibilizar o monitor operacional da ZZ0 com reprocessamento e importação manual (REQ-014).

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-031 | Criar `Integracoes\MGR\custom.evog.integracaoMGR.monitor.tlpp` (`namespace custom.evog.integracaoMGR.monitor`, includes `totvs.ch`, `fwmvcdef.ch`, `tlpp-core.th`) com `user function monitorMGR()`: `FWMBrowse` na ZZ0, `SetMenuDef( "custom.evog.integracaoMGR.monitor.u_monitorMGR" )` e legendas `P` = YELLOW "Pendente", `I` = GREEN "Integrado", `E` = RED "Erro". `ModelDef`/`ViewDef` só de visualização (`AddFields( "ZZ0MASTER" )`), conforme PAT-005. | | |
| TASK-032 | `MenuDef`: `Visualizar` (`ViewDef.custom.evog.integracaoMGR.monitor.monitorMGR`, `MODEL_OPERATION_VIEW`), `Reprocessar` (`custom.evog.integracaoMGR.monitor.u_reprocessar()`) e `Importar arquivo` (`custom.evog.integracaoMGR.monitor.u_importarArquivo()`). | | |
| TASK-033 | `user function reprocessar()`: se `ZZ0_STATUS <> "E"`, `fwAlertError( "Somente registros com erro podem ser reprocessados", "Não permitido" )`; senão, chama `custom.evog.integracaoMGR.processaPedidos.u_processaPedidos( ZZ0->ZZ0_ID )` dentro de `FWMsgRun` e depois exibe o `ZZ0_STATUS` resultante. | | |
| TASK-034 | `user function importarArquivo()`: `cGetFile( "Arquivos texto (*.txt)\|*.txt", "Selecione o arquivo EDI 5.1", 1, "C:\", .F., GETF_LOCALHARD )`; copiar para `GK_MGRIMP` com `CpyT2S()`; `cTexto := MemoRead( GK_MGRIMP + <nome> )`; `jInfo` com `filename` = nome do arquivo, `sender = "MANUAL"`, `date = DToS( Date() )`, `empresa = ""`, `gui = ""`, `size = Len( cTexto )`, `subject = "IMPORTACAO MANUAL"`; `TabelaZZ0():incluiArquivo( jInfo, Encode64( cTexto ) )`; exibir o `ZZ0_ID` gerado (o registro entra como `P` para a Etapa 2). | | |
| TASK-035 | Protheus.doc, cp1252, `reindex`/`lint` e compilação. Cadastrar a rotina `custom.evog.integracaoMGR.monitor.u_monitorMGR` no menu do SIGAFAT (Configurador > Menus) no grupo de usuários responsável pelo EDI. | | |

### Implementation Phase 7

- GOAL-007: Agendar as rotinas, executar os testes integrados e implantar em produção.

| Task | Description | Completed | Date |
|------|-------------|-----------|------|
| TASK-036 | Cadastrar no Schedule do Protheus (SIGACFG > Schedule), para a empresa/filial definida em CON-006: `custom.evog.integracaoMGR.buscaArquivosMGR.u_sBuscaArquivosMGR` a cada 15 minutos e `custom.evog.integracaoMGR.processaPedidos.u_sProcessaPedidos` a cada 15 minutos. Se o Schedule do ambiente não aceitar nome com namespace (RISK-007), usar job no `appserver.ini`: seção `[MGR_BUSCAARQ]` com `Main=custom.evog.integracaoMGR.buscaArquivosMGR.u_jBuscaArquivosMGR`, `Environment=<ambiente>`, `nParms=2`, `Parm1=<empresa>`, `Parm2=<filial>`, `RefreshRate=900`; seção equivalente `[MGR_PROCPED]` para `u_jProcessaPedidos`; ambas incluídas em `[OnStart] Jobs=`. | | |
| TASK-037 | Executar em homologação os testes TEST-001 a TEST-020 (seção 6) e registrar as evidências (prints/logs) fora do repositório. | | |
| TASK-038 | Produção: aplicar o patch com os 6 fontes, executar `U_UPDMGR01`, repetir a TASK-011 com os dados de produção, ativar o agendamento da TASK-036 e acompanhar as 3 primeiras execuções de cada etapa pelo console e pelo monitor. | | |
| TASK-039 | Atualizar este plano: marcar tarefas concluídas, `status: 'Completed'`, `last_updated` e as decisões registradas na seção 7. | | |

## 3. Alternatives

- **ALT-001**: Herdar a classe `ApiRest` do EAFramework da Ipanema. Rejeitada: grava o corpo da requisição (com `usr`/`psw`) no console e em arquivo (SEC-002), e o EAFramework não existe no repositório da Evog.
- **ALT-002**: Gerar o pedido na mesma execução do download. Rejeitada: a especificação separa as etapas, e o desacoplamento permite reprocessar sem baixar de novo e isola falhas da API das falhas do ERP.
- **ALT-003**: Gravar os arquivos em disco (`\mgr\in\`) em vez de memo base64. Rejeitada: a especificação exige `ZZ0_BASE64`, e o conteúdo no banco fica rastreável pelo monitor.
- **ALT-004**: Usar os layouts completos 5.2 (PEM006U) / 5.3 (PED853U). Rejeitada: a Evog usa o 5.1 (PEM001S/PED001S), confirmado pelos arquivos `GM PEM.txt` e `GM PED.txt`.
- **ALT-005**: DE-PARA de cliente em parâmetro ou tabela genérica SX5. Rejeitada em favor de campos na SA1: um lugar só, por loja, mantido no próprio cadastro.
- **ALT-006**: DE-PARA de produto em campo customizado na SB1. Rejeitada: a SA7 (Amarração Produto x Cliente) é o recurso padrão, com índice 3 `A7_FILIAL+A7_CLIENTE+A7_LOJA+A7_CODCLI`, usado pela própria `MATA411`.
- **ALT-007**: Retentativa automática de registros com erro (`ZZ0_TENTAT`, como na Ipanema). Não adotada: o modelo de status pedido é P/I/E, e o reprocessamento é feito pelo monitor. Pode entrar numa versão futura.
- **ALT-008**: Enviar DELFOR (mensal, planejado) para Previsão de Vendas (SC4) em vez de Pedido de Venda. Não adotada porque a especificação pede MATA410; o assunto fica registrado em RISK-001 e é controlável por `GK_MGRTPRL`.

## 4. Dependencies

- **DEP-001**: Credenciais e código `CODI` da Evog na MGRNET (TASK-001).
- **DEP-002**: Saída HTTPS do AppServer para `api.mgrnet.com.br` e SSL/TLS configurado para `FWRest` (TASK-004).
- **DEP-003**: Build do Protheus com suporte a TLPP (namespaces, `tlpp-core.th`, `TRY/CATCH`), o mesmo usado pelos fontes de referência.
- **DEP-004**: Funções e rotinas-padrão: `MATA410` (ExecAuto), `FWRest`, `JsonObject`, `Decode64`, `Encode64`, `FWUUIDV4`, `FWExecStatement`, `MaTabPrVen` (`omsa010.prx`), `FWVetByDic`, `getAutoGRLog`, `lockByName`, `GetSX3Cache`, `cGetFile`, `CpyT2S`.
- **DEP-005**: Cadastros: SA1 com DE-PARA (`A1_ZMGRCLI`/`A1_ZMGRFAB`, `A1_COND`, `A1_TABELA`), SA7, SB1, DA0/DA1, SE4 e SF4 (TES de `GK_MGRTES`).
- **DEP-006**: Ferramentas: `plugadvpl` (índice em `C:\Users\gusta\OneDrive\Documentos\Clientes\.plugadvpl`), TDS-VSCode (skill `advpl-tlpp-compile`), Postman CLI ou curl.
- **DEP-007**: Serviço de Schedule do Protheus ativo, ou jobs no `appserver.ini` (TASK-036).

## 5. Files

- **FILE-001**: `Integracoes/MGR/Update/UPDMGR01.prw` — update de dicionário (ZZ0, campos SA1/SC5, índices, parâmetros, helps).
- **FILE-002**: `Integracoes/MGR/custom.evog.integracaoMGR.apiMGR.tlpp` — classe `ApiMGR` (GetFileInfo, GetFile, SetDocRead).
- **FILE-003**: `Integracoes/MGR/custom.evog.integracaoMGR.tabelaZZ0.tlpp` — classe `TabelaZZ0` (gravação e atualização da ZZ0).
- **FILE-004**: `Integracoes/MGR/custom.evog.integracaoMGR.layout51.tlpp` — classe `Layout51` (parser e validação do layout 5.1).
- **FILE-005**: `Integracoes/MGR/custom.evog.integracaoMGR.buscaArquivosMGR.tlpp` — Etapa 1 (job, schedule e rotina).
- **FILE-006**: `Integracoes/MGR/custom.evog.integracaoMGR.processaPedidos.tlpp` — Etapa 2 (job, schedule, rotina e ExecAuto MATA410).
- **FILE-007**: `Integracoes/MGR/custom.evog.integracaoMGR.monitor.tlpp` — monitor MVC da ZZ0 (REQ-014).
- **FILE-008**: `Docs/feature-integracao-mgr-1.md` — este plano.
- **FILE-009** (somente leitura, referência): `C:\Users\gusta\OneDrive\Documentos\Clientes\Ipanema\Rdmakes\Integrações\RD Station\custom.rdstation.job.tlpp`, `custom.rdstation.apiRDStation.tlpp`, `custom.rdstation.integrationTableZZ2.tlpp`, `custom.rdstation.processaNegociacoes.tlpp`.
- **FILE-010** (somente leitura, referência): `C:\Users\gusta\OneDrive\Documentos\Clientes\Ipanema\Rdmakes\Integrações\CD_Jandira\Rotinas\Faturamento\custom.onsupply.processaCarga.tlpp`, `custom.onsupply.monitor.tlpp`, `custom.onsupply.jobsIntegracao.tlpp` e `Integrações\CD_Jandira\EAFramework\Api\ApiRest.tlpp`.

## 6. Testing

Massa de teste: `Docs/GM PEM.txt` (DELFOR, 5 linhas) e `Docs/GM PED.txt` (DELJIT, 1 linha), carregados pela opção Importar arquivo do monitor (TASK-034) ou pelo arquivo real obtido na TASK-003. Para os testes de API com erro, apontar `GK_MGRURL` para um mock (por exemplo, um mock server do Postman) que devolva os cenários indicados.

- **TEST-001**: `Layout51():parse()` com `GM PEM.txt` → 5 linhas; em todas: `tipoRelease = "1"`, `codCliente = "MZ7"`, `codEmpresa = "4QX"`, `fabrica = "72506"`, `pedidoCliente = "4D5V0020"`, `itemCliente = "26306724"`, `qtdEntrega = 1040`, `unidade = "EA"`, `handlingGM = "VIRTUAL"`, `sistemaEmissorGM = "88120"`, `tamanho = 562`; `dataEntrega` = `20261207`, `20270315`, `20270405`, `20270426`, `20270517`.
- **TEST-002**: `Layout51():parse()` com `GM PED.txt` → 1 linha: `tipoRelease = "2"`, `qtdEntrega = 0`, `horaEntregaHonda = "0700"`, `estoquistaGM = "RPT1V"`, `nrPacotes = 0`, `tamanho = 632`.
- **TEST-003**: Etapa 2 com `GM PEM.txt` e DE-PARA cadastrados → 1 SC5 com `C5_ZIDZZ0 = ZZ0_ID` e 5 SC6 com `C6_QTDVEN = 1040`, `C6_ENTREG` nas 5 datas e `C6_PEDCLI = "4D5V0020"`; ZZ0 com `STATUS = 'I'` e `ZZ0_PEDIDO = C5_NUM`.
- **TEST-004**: Etapa 2 com `GM PED.txt` → nenhum pedido; ZZ0 com `STATUS = 'I'`, `ZZ0_PEDIDO` vazio e `ZZ0_RESULT` contendo "Arquivo sem quantidades a programar".
- **TEST-005**: Cliente sem DE-PARA (`MZ7`/`72506` ausente na SA1) → `STATUS = 'E'` com "Cliente não encontrado/ambíguo para MZ7/72506".
- **TEST-006**: Item `26306724` sem SA7 → `STATUS = 'E'` com a mensagem de amarração.
- **TEST-007**: Produto sem preço na tabela → `STATUS = 'E'` com "sem preço na tabela".
- **TEST-008**: `GK_MGRTES` vazio → `STATUS = 'E'` com "Parâmetro GK_MGRTES não preenchido".
- **TEST-009**: Erro interno da MATA410 (ex.: TES bloqueada) → `STATUS = 'E'` com o texto de `getAutoGRLog()` em `ZZ0_RESULT` e nenhum SC5 gravado.
- **TEST-010**: Idempotência — com um SC5 já gravado com `C5_ZIDZZ0 = <ID>` e a ZZ0 `<ID>` em `P` → `STATUS = 'I'` com o pedido existente e nenhum SC5 novo.
- **TEST-011**: `GetFile` devolvendo `rc = "99"` (mock) → nenhum registro novo na ZZ0 e nenhuma chamada a `/setdocread` (conferir no log do mock).
- **TEST-012**: Falha de gravação simulada (`incluiArquivo` devolvendo `""`) → nenhuma chamada a `/setdocread`.
- **TEST-013**: GUI já existente na ZZ0 → nenhuma chamada a `/getfile`, uma chamada a `/setdocread` e nenhum registro duplicado.
- **TEST-014**: `GetFileInfo` sem arquivos → a rotina termina sem erro e registra "nenhum arquivo".
- **TEST-015**: Duas execuções simultâneas da mesma etapa → a segunda registra "já em execução" e não processa nada.
- **TEST-016**: Segurança — após TEST-003 a TEST-014, procurar o conteúdo de `GK_MGRPSW` no `console.log` do AppServer e nos arquivos de `GK_MGRLOG` → 0 ocorrências.
- **TEST-017**: `GK_MGRTPRL = "2"` com `GM PEM.txt` (tipo 1) → `STATUS = 'I'` sem pedido, com a mensagem de tipo de release não configurado.
- **TEST-018**: Monitor — Reprocessar um registro `E` após corrigir o cadastro → passa para `I`; Reprocessar um registro `I` → mensagem "Somente registros com erro podem ser reprocessados"; Importar arquivo → novo registro `P`.
- **TEST-019**: Arquivo com linha de 100 posições → `STATUS = 'E'` com "Layout não reconhecido: linha 1 com 100 posições".
- **TEST-020**: Ponta a ponta em homologação com arquivo real da MGR: Etapa 1 grava a ZZ0 e o arquivo deixa de aparecer no `GetFileInfo` seguinte; Etapa 2 gera o pedido.

## 7. Risks & Assumptions

- **RISK-001** (alto): A programação de entrega é **substitutiva**: cada novo release (diário ou mensal) reapresenta todo o horizonte do item. Incluir um pedido novo a cada arquivo duplica a demanda em aberto, e DELFOR e DELJIT do mesmo item se sobrepõem. Mitigação neste escopo: `GK_MGRTPRL` para restringir os tipos que geram pedido. Mitigação futura (fora deste plano): antes de incluir, eliminar o resíduo dos pedidos anteriores em aberto do mesmo cliente/item (`MATA500`) ou alterar o pedido existente em vez de incluir. Decisão obrigatória na TASK-005.
- **RISK-002**: Resposta da API com aspas simples (fora do padrão JSON). Mitigação: fallback de parse (API-004) e validação na TASK-002.
- **RISK-003**: A senha em `GK_MGRPSW` fica em texto puro no SX6. Mitigação: restringir o acesso ao Configurador; nunca logar (SEC-001).
- **RISK-004**: Um arquivo com mais de uma planta/cliente vai para erro (REQ-008). Se for frequente, revisar a regra para 1 pedido por cliente/loja (o que exige mudar `ZZ0_PEDIDO` para aceitar vários pedidos).
- **RISK-005**: Arquivo com mais de 99 linhas válidas: `C6_ITEM` tem 2 posições, e a numeração passa a alfanumérica via `Soma1()` (`9A`, `9B`...). Validar o limite da MATA410 na homologação com um arquivo mensal grande.
- **RISK-006**: `SetDocRead` falha após a gravação, e o arquivo continua pendente na MGR. Coberto por REQ-004 (confirmação na próxima execução, sem duplicar a ZZ0).
- **RISK-007**: O Schedule do ambiente pode não aceitar função com namespace. Mitigação: job no `appserver.ini` (TASK-036).
- **RISK-008**: A unidade do arquivo (`EA`) pode diferir de `B1_UM`. Neste escopo não há conversão; a quantidade é considerada na UM do produto.
- **RISK-009**: Vários Schedules da Etapa 1 com a mesma conta MGRNET competem pelos mesmos arquivos. Coberto por CON-006.
- **ASSUMPTION-001**: A Evog usa o layout 5.1, versão `02`, confirmado pelos arquivos `GM PEM.txt` e `GM PED.txt`.
- **ASSUMPTION-002**: As credenciais e o código `CODI` estão no e-mail `Docs/EMAIL - EDI Evog - Configurações.pdf` (imagem, não lido durante a elaboração deste plano).
- **ASSUMPTION-003**: O cliente Protheus é identificado pelo par campo 6 (código cliente) + campo 12 (fábrica). A validar na TASK-005.
- **ASSUMPTION-004**: O preço vem da tabela de preço do cliente (`A1_TABELA` → DA1), porque o layout 5.1 não traz preço. A validar na TASK-005.
- **ASSUMPTION-005**: `C5_TIPO = "N"`, `C5_CONDPAG = A1_COND` e TES única por parâmetro (`GK_MGRTES`). A validar na TASK-005.
- **ASSUMPTION-006**: A hora de entrega (campos 28/41) não é gravada no pedido.
- **ASSUMPTION-007**: O campo `ZZ0_ASSUNT` (`subject`) foi incluído além da lista original de campos, porque também é devolvido pelo `GetFileInfo` e ajuda na triagem pelo monitor.
- **ASSUMPTION-008**: Registros com `STATUS = 'E'` não são reprocessados automaticamente; o reprocessamento é manual pelo monitor (ALT-007).

## 8. Related Specifications / Further Reading

- `Docs/MGRNET_APIs_Recepcao_Envio_de_Arquivos_v01.pdf` — contrato das APIs GetFileInfo, GetFile, SetDocRead e UpLoadFile.
- `Docs/Layouts_Completo_Jun2026v1.pdf` — seção 5.1 (Layout Simplificado de Programação de Entregas — PEM001S/PED001S), págs. 6 a 8.
- `Docs/GM PEM.txt` e `Docs/GM PED.txt` — amostras reais do layout 5.1 (DELFOR e DELJIT).
- `Docs/PED26344 - 72671.pdf` — visualização MGRNET (PED001V) de uma programação diária da GM São Caetano.
- `Docs/Fluxo.drawio` — fluxo funcional da integração.
- `C:\Users\gusta\.claude\expordic.md` — padrão de update de dicionário.
- `C:\Users\gusta\.claude\advpl_tlpp_reference.md` — convenções AdvPL/TLPP.
- Fontes de referência listados em FILE-009 e FILE-010.

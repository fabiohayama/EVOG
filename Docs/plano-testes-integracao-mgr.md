# Plano de testes e implantação — Integração EDI MGR

| | |
|---|---|
| Cliente | Evog |
| Projeto | Integração EDI MGRNET → Pedido de Venda (Protheus) |
| Documento | Plano de testes e roteiro de implantação |
| Versão | 1.0 — 23/12/2026 |
| Base | Documentação funcional v1.15, plano técnico `feature-integracao-mgr-1.md` v1.21 e fontes da pasta `MGR/` |

## 1. Objetivo

Este plano descreve, na ordem de execução, as atividades para implantar a customização da integração EDI MGR no ambiente da Evog e validar o seu funcionamento: aplicação dos fontes, criação do dicionário, parâmetros, cadastros de teste, menus, agendamentos e o roteiro de testes das rotinas — do recebimento do arquivo na MGRNET até o pedido de venda, passando pela alteração de pedidos, pelas orientações ao PCP e pelo histórico de alterações.

O roteiro é executado primeiro no ambiente de **homologação**. A seção 12 traz os passos para levar a customização à produção.

Sequência resumida:

1. Pré-requisitos (seção 4)
2. Aplicação dos fontes (seção 5)
3. Criação do dicionário (seção 6)
4. Configuração de parâmetros (seção 7)
5. Cadastros para o teste (seção 8)
6. Configuração de menus (seção 9)
7. Configuração dos agendamentos (seção 10)
8. Roteiro de validação, Blocos 0 a 11, e aceite (seção 11)
9. Implantação em produção (seção 12)

## 2. Como usar este plano

- **Ordem**: execute as seções na ordem. Os blocos do roteiro dependem dos pedidos gerados nos blocos anteriores; não pule passos. Os passos marcados como **(Opcional)** podem ser pulados sem afetar os seguintes.
- **ID e coluna OK**: cada passo tem um ID (ex.: `DIC-03`, `B6-07`). Marque `OK` ou `NOK`. Passo NOK vai para o Apêndice C, e só se segue quando ele for resolvido ou a equipe decidir continuar.
- **Evidências**: uma imagem de tela ou arquivo de log por passo, com o ID no nome (ex.: `B1-05.png`), guardados na pasta de evidências do projeto, fora do repositório de fontes. **Nunca** capture a tela do parâmetro `GK_MGRPSW` nem registre usuário e senha da MGRNET em evidências, chamados ou e-mails.
- **Coluna Ref.**: testes do plano técnico (`feature-integracao-mgr-1.md`, seção 6) cobertos pelo passo.
- **Responsáveis** (indicados em cada seção e bloco): **CT** consultor técnico; **CF** consultor funcional; **TI** infraestrutura e TI da Evog; **EDI** responsável pelo EDI na Evog; **PCP**; **FIS** fiscal; **COM** comercial e faturamento.

**Convenções do roteiro (seção 11)**

- **Importar `X`**: no monitor, opção **Importar arquivo**, selecionar o arquivo `X` da massa de teste (Apêndice A). Resposta esperada: "Arquivo X importado. ID: `<id>` Status: Pendente (será processado no próximo ciclo)." Anote o ID no Apêndice B e **aguarde o ciclo** da Etapa 2 (até 2 minutos em homologação, seção 10) antes de conferir o resultado; atualize a lista do monitor.
- **Reprocessar**: no monitor, posicionar o arquivo com Erro do passo anterior (salvo indicação), opção **Reprocessar**, e confirmar. O resultado sai na hora, sem esperar o ciclo. Se aparecer o aviso "Existe arquivo mais recente do mesmo remetente já integrado...", responda **Sim**: todo arquivo importado à mão tem o remetente MANUAL, então o aviso é esperado. A exceção é o passo B4-12, que testa a resposta Não.
- **Resultado**: monitor > **Visualizar** > pasta **Resultado**. Cada processamento acrescenta a data, a hora e as mensagens, sem apagar as anteriores. Textos entre aspas são os da tela; `<...>` marca um valor que varia.
- **Histórico**: MATA410 > posicionar o pedido > **Outras Ações** > **Histórico de alterações**.
- **Quantidades** aparecem na tela com a máscara da quantidade do pedido (ex.: `1.040,00`); neste plano, sem as casas decimais.
- **PV-A, PV-B... e OP1, OP2...** são rótulos dos pedidos e das ordens de produção criados durante o teste. Anote o número real no Apêndice B assim que for gerado.
- **Cliente GM**: o cliente de teste com o código EDI `MZ7` (seção 8). **P1**: o produto amarrado ao item do cliente `26306724`. **P2**: o segundo produto de teste.
- **Entregas**: cada bloco usa datas próprias, para um bloco não alterar os pedidos de outro. Datas já passadas são aceitas pela integração sem ajuste.

## 3. Objetos da customização

| Fonte (pasta `MGR/`) | Função de entrada | Uso |
|---|---|---|
| `Update/UPDMGR01.prw` | `U_UPDMGR01` | Compatibilizador do dicionário (seção 6) |
| `custom.evog.mgr.buscaArquivosMGR.tlpp` | `U_SBUSCAARQUIVOSMGR` (Schedule), `U_JBUSCAARQUIVOSMGR` (job ou execução manual) | Etapa 1: busca os arquivos na MGRNET e grava a tabela de arquivos (ZZ0) |
| `custom.evog.mgr.apiMGR.tlpp` | classe `ApiMGR` | Chamadas à API da MGRNET (GetFileInfo, GetFile e SetDocRead) |
| `custom.evog.mgr.processaPedidos.tlpp` | `U_SPROCESSAPEDIDOSMGR` (Schedule), `U_JPROCESSAPEDIDOSMGR` (job) | Etapa 2: lê os arquivos pendentes, valida o layout e encaminha cada pedido do cliente à empresa/filial produtora |
| `custom.evog.mgr.geraPedido.tlpp` | `U_GERAPEDIDOMGR` (interna) | Gera ou altera o pedido de venda na empresa/filial produtora, em thread aberta pela Etapa 2 |
| `custom.evog.mgr.layout51.tlpp` | classe `Layout51MGR` | Leitura e validação do layout 5.1 |
| `custom.evog.mgr.tabelaZZ0.tlpp` | classe `TabelaZZ0MGR` | Gravações dos arquivos (ZZ0) e dos pedidos gerados (ZZ1) |
| `custom.evog.mgr.tabelaZZ5.tlpp` | classe `TabelaZZ5MGR` | Gravação e leitura do histórico de alterações (ZZ5) |
| `custom.evog.mgr.monitorMGR.tlpp` | `U_MONITORMGR` | Monitor da Integração MGR (menu, seção 9) |
| `custom.evog.mgr.historicoPedido.tlpp` | `U_menuHistoricoMGR`, `U_historicoPedidoMGR` | Opção Histórico de alterações da MATA410 |
| `custom.evog.mgr.historicoManual.tlpp` | `U_guardaQtdAnteriorMGR`, `U_gravaAlteracoesMGR` | Histórico das alterações manuais de quantidade |
| `custom.evog.mgr.copiaPedidoMGR.tlpp` | `U_limpaOrigemEDIMGR` | Limpa os campos de origem EDI na cópia do pedido |
| `custom.evog.mgr.utilMGR.tlpp` | `U_logErroMGR`, `U_criaDirMGR`, `U_qtdMGR` | Apoio: log de erro, criação de diretório e formato de quantidade |
| `PE/custom.evog.pe.MA410MNU.tlpp` | ponto de entrada `MA410MNU` | Chama `U_menuHistoricoMGR()` |
| `PE/custom.evog.pe.MT410CPY.tlpp` | ponto de entrada `MT410CPY` | Chama `U_limpaOrigemEDIMGR()` |
| `PE/custom.evog.pe.M410AGRV.tlpp` | ponto de entrada `M410AGRV` | Chama `U_guardaQtdAnteriorMGR()` na alteração (`PARAMIXB[1] == 2`) |
| `PE/custom.evog.pe.M410STTS.tlpp` | ponto de entrada `M410STTS` | Chama `U_gravaAlteracoesMGR()` na alteração (`PARAMIXB[1] == 4`) |

> **Nomes das rotinas**: os fontes não declaram namespace. Os nomes válidos para o Schedule, os jobs e o menu são os desta tabela (ex.: `U_SPROCESSAPEDIDOSMGR`), e não os nomes com namespace citados na seção 11 da documentação funcional e na TASK-036 do plano técnico. A pasta dos fontes no repositório é `MGR/` (a seção 12 da documentação funcional cita `Integracoes/MGR/`).
>
> Não cadastre em menu nem em agendamento a função interna `U_GERAPEDIDOMGR`, nem as funções chamadas pelos pontos de entrada.

## 4. Pré-requisitos

| ID | Item | Resp. | OK |
|---|---|---|---|
| PRE-01 | Backup do banco de dados e do RPO do ambiente antes de começar. | TI | |
| PRE-02 | Janela com acesso exclusivo para o compatibilizador: nenhum usuário nem job conectado nas empresas 01 e 02. | TI | |
| PRE-03 | Protheus 12 com dicionário no banco de dados (com dicionário ISAM o compatibilizador para com "Este update NÃO PODE ser executado neste Ambiente.") e AppServer com suporte a TLPP. | TI, CT | |
| PRE-04 | Saída HTTPS (porta 443) do servidor de aplicação para `https://api.mgrnet.com.br`. | TI | |
| PRE-05 | Usuário e senha da MGRNET com o responsável pela implantação, recebidos por canal seguro. Ficam só nos parâmetros `GK_MGRUSR` e `GK_MGRPSW` (seção 7), nunca neste plano nem nas evidências. Código do cliente na MGR: `3566`; versão: `Client.3566.1`. | EDI, TI | |
| PRE-06 | Conflito de nomes (TASK-006): confirmar que o ambiente não usa as tabelas ZZ0, ZZ1 e ZZ5, os campos `A1_ZIDEDI`, `A1_ZFILPRD`, `C5_ZIDZZ0`, `C5_ZGUI`, `C5_ZPEDIDO` e `C5_ZTPARQ`, os parâmetros `GK_MGR*` nem funções de usuário com os nomes da seção 3. Havendo conflito, parar e realinhar. | CT | |
| PRE-07 | Pontos de entrada da MATA410 (`MA410MNU`, `MT410CPY`, `M410AGRV`, `M410STTS`): verificar se o RPO da Evog já tem algum deles. Se tiver, não compilar o fonte da integração com o mesmo nome: acrescentar ao ponto de entrada existente a chamada da integração, com a condição indicada na seção 3. Dois fontes com o mesmo ponto de entrada não convivem no RPO. | CT | |
| PRE-08 | Serviço do Schedule ativo no AppServer que vai executar os agendamentos (SCH-01). | TI | |
| PRE-09 | Massa de teste do Apêndice A gerada a partir de `Docs/GM PEM.txt` e `Docs/GM PED.txt` e guardada fora do repositório. | CT | |
| PRE-10 | Usuários de teste sem perfil de administrador: um do grupo do EDI e um do grupo do PCP. | TI | |
| PRE-11 | Decisão da Evog sobre o uso da MGRNET em homologação: a Etapa 1 marca como lido cada arquivo que baixa, e um arquivo baixado em homologação não aparece de novo para a produção (Bloco 10). | EDI | |
| PRE-12 | Homologação com cópia recente da produção (clientes, produtos, TES, tabelas de preço) e numeração própria de pedidos e de notas. | TI | |

## 5. Aplicação dos fontes

Responsável: CT.

| ID | Ação | Resultado esperado | OK |
|---|---|---|---|
| FON-01 | Compilar no RPO de homologação os fontes da seção 3, como estão no repositório (codificação ANSI/cp1252), observando a PRE-07 para os pontos de entrada. | Compilação sem erros. | |
| FON-02 | Conferir no RPO (Inspetor de objetos do TDS) as funções `U_UPDMGR01`, `U_SBUSCAARQUIVOSMGR`, `U_JBUSCAARQUIVOSMGR`, `U_SPROCESSAPEDIDOSMGR`, `U_JPROCESSAPEDIDOSMGR`, `U_GERAPEDIDOMGR`, `U_MONITORMGR` e os pontos de entrada `MA410MNU`, `MT410CPY`, `M410AGRV` e `M410STTS`. | Todos presentes. | |
| FON-03 | Registrar no Apêndice B a data e a identificação do pacote compilado. | Mesmo pacote levado à produção (PROD-02). | |

## 6. Criação do dicionário

O compatibilizador `U_UPDMGR01` cria, em cada empresa selecionada, as tabelas ZZ0 (Arquivos EDI MGRNET), ZZ1 (Pedidos gerados EDI MGR) e ZZ5 (Histórico de alteração do PV EDI), os campos novos do cliente (SA1) e do pedido (SC5), os índices, os 9 parâmetros `GK_MGR*` e os helps dos campos. Executar com a PRE-01 e a PRE-02 cumpridas. Responsável: CT; conferência: CF.

| ID | Ação | Resultado esperado | OK |
|---|---|---|---|
| DIC-01 | Abrir o SmartClient no ambiente de homologação com o programa inicial `U_UPDMGR01`. | Tela "ATUALIZAÇÃO DE DICIONÁRIOS E TABELAS", com o aviso de modo exclusivo e de backup. Confirmar. | |
| DIC-02 | Na tela "Selecione a(s) Empresa(s) para Atualização", marcar as empresas 01 e 02 e clicar em **Processar**. | Pergunta "Confirma a atualização dos dicionários ?". Responder Sim. | |
| DIC-03 | Aguardar o processamento. | Janela "Atualização concluida." com o log. Salvar o log em arquivo (evidência) e fechar. Mensagem final "Atualização realizada.". | |
| DIC-04 | Conferir o log de cada empresa. | "Foi incluída a tabela" ZZ0, ZZ1 e ZZ5; "Criado campo" para 48 campos (19 da ZZ0, 9 da ZZ1, 14 da ZZ5, 2 da SA1 e 4 da SC5); 7 linhas "Índice criado"; 9 linhas "Foi incluído o parâmetro". Nenhuma linha "Ocorreu um erro desconhecido durante a atualização..." e nenhuma mensagem "Atualização da empresa ... não efetuada.". | |
| DIC-05 | Conferir as tabelas no dicionário, nas empresas 01 e 02. | ZZ0 e ZZ1 compartilhadas (C/C/C); ZZ5 com o mesmo compartilhamento da SC5 da empresa. | |
| DIC-06 | Conferir os campos. | ZZ0 com 19 campos, ZZ1 com 9 e ZZ5 com 14. Opções: `ZZ0_STATUS` (P=Pendente; I=Integrado; E=Erro; D=Desconsiderado), `ZZ0_INFPCP` (S=Sim; T=Tratada), `ZZ0_TPARQ` (1=DELFOR; 2=DELJIT; 3=Atraso), `ZZ5_ORIGEM` (1=Schedule EDI; 2=Monitor EDI; 3=Manual), `C5_ZTPARQ` (1=DELFOR; 2=DELJIT). | |
| DIC-07 | Conferir os índices. | 7 índices: 3 da ZZ0, 2 da ZZ1 e 2 da ZZ5, conforme a documentação funcional. | |
| DIC-08 | Conferir os parâmetros. | 9 parâmetros com a filial em branco e os valores iniciais da seção 7 (`GK_MGRUSR`, `GK_MGRPSW`, `GK_MGRVER` e `GK_MGROPER` vazios). | |
| DIC-09 | Cadastro de clientes, em alteração de um cliente qualquer: campos **Cod.Cli EDI** (`A1_ZIDEDI`) e **Emp/Fil Prod** (`A1_ZFILPRD`). Informar em Emp/Fil Prod uma empresa/filial inexistente (ex.: `0109`), depois `0101`, `0102` e `0201`. Sair sem gravar. | O campo recusa `0109` e aceita as três empresas/filiais válidas. | |
| DIC-10 | MATA410, em alteração de um pedido qualquer: campos **ID EDI MGR**, **GUI EDI MGR**, **Pedido EDI** e **Tipo EDI** no cabeçalho. Sair sem gravar. | Campos visíveis e sem edição. | |
| DIC-11 | Ajuda (F1) de campos novos, ex.: `ZZ0_STATUS` e `A1_ZFILPRD`. | Help com o texto do campo. | |

> **Atenção — rodar o compatibilizador de novo**: execute o `U_UPDMGR01` **antes** de preencher os parâmetros. Se precisar rodá-lo outra vez depois disso, ele compara cada parâmetro com o valor inicial e, havendo diferença, abre a tela "Diferença de conteúdo - SX6", que mostra o conteúdo atual — inclusive a senha do `GK_MGRPSW` — e oferece substituí-lo pelo valor inicial (vazio). Responda **Não p/Todos** e não capture essa tela. Responder Sim apaga os parâmetros preenchidos e grava o conteúdo anterior no log da atualização.

## 7. Configuração de parâmetros

Configurador (SIGACFG) > Ambiente > Cadastros > Parâmetros. O compatibilizador cria os parâmetros com a filial em branco, valendo para todas as filiais da empresa. As Etapas 1 e 2 rodam na empresa/filial central `01`/`01` e leem os parâmetros da empresa 01; a geração do pedido roda na empresa/filial produtora do cliente e lê nela o `GK_MGROPER` e o `MV_ALTPED`. Responsáveis: CT, com os valores do EDI, do Fiscal e da TI.

| ID | Parâmetro | Empresa | Valor | Observação | OK |
|---|---|---|---|---|---|
| PAR-01 | `GK_MGRURL` | 01 | `https://api.mgrnet.com.br` | Já criado com esse valor. | |
| PAR-02 | `GK_MGRUSR` | 01 | usuário da MGRNET | Preenchido pelo responsável da PRE-05. Não registrar o valor. | |
| PAR-03 | `GK_MGRPSW` | 01 | senha da MGRNET | Idem. Não capturar a tela. | |
| PAR-04 | `GK_MGRVER` | 01 | `Client.3566.1` | | |
| PAR-05 | `GK_MGRTENT` | 01 | `3` | Tentativas por chamada à API. | |
| PAR-06 | `GK_MGRTPRL` | 01 | `1,2` | Tipos de release que geram pedido: 1 DELFOR e 2 DELJIT. O 3 (Atraso) fica Desconsiderado. | |
| PAR-07 | `GK_MGROPER` | 01 e 02 | tipo de operação da TES Inteligente, definido pelo Fiscal | Se as filiais 01 e 02 da empresa 01 usarem operações diferentes, incluir um `GK_MGROPER` para cada filial (com a filial preenchida), além do genérico. Na empresa 02, preencher o da própria empresa. | |
| PAR-08 | `GK_MGRLOG` | 01 e 02 | `\mgr\logs\` | Diretório dos logs de erro. A integração cria o diretório no primeiro erro, se não existir. | |
| PAR-09 | `GK_MGRIMP` | 01 | `\mgr\import\` | Diretório da cópia dos arquivos importados pelo monitor. Criado na primeira importação, se não existir. | |
| PAR-10 | `MV_ALTPED` (padrão) | 01 (filiais 01 e 02) e 02 | `S` | Permite à integração aumentar a quantidade de uma entrega já faturada por completo (premissa P-17). Registrar o valor anterior. | |
| PAR-11 | — | — | — | Não preencher `GK_MGRUSR`, `GK_MGRPSW` e `GK_MGRVER` na empresa 02: não são usados lá. | |
| PAR-12 | — | — | — | TI: restringir o acesso ao Configurador aos administradores, porque a senha fica em texto no `GK_MGRPSW`. Criar os diretórios `\mgr\logs\` e `\mgr\import\` no servidor (recomendado). | |

## 8. Cadastros para o teste

Cadastros de homologação usados no roteiro. Na empresa 01, conferir o compartilhamento de clientes (SA1), amarração Produto x Cliente (SA7), tabelas de preço (DA0/DA1) e regras de TES Inteligente (SFM): se forem exclusivos por filial, repetir o cadastro na filial 02. Na empresa 02, cadastrar sempre (tabelas próprias). Responsáveis: COM e FIS, com o CF.

| ID | Cadastro | OK |
|---|---|---|
| CAD-01 | **Cliente GM** na empresa/filial 01/01, que é também a central: Cod.Cli EDI = `MZ7`, Emp/Fil Prod = `0101`, ativo, com condição de pagamento e tabela de preço. Um único cliente/loja com o código `MZ7`. Anotar código e loja no Apêndice B. | |
| CAD-02 | **Produto P1**: produto acabado de teste, ativo, na unidade em que a GM programa (a integração não converte unidade), preparado para abrir OP, apontar produção e perda e encerrar OP (Bloco 6). | |
| CAD-03 | **Produto P2**: segundo produto de teste, ativo (Blocos 4 e 8). | |
| CAD-04 | **Amarração Produto x Cliente**: cliente GM × P1 com o código do item do cliente `26306724`. Não cadastrar ainda o item `99999999` (Bloco 4). | |
| CAD-05 | **Tabela de preço** do cliente com P1 e P2, vigente. | |
| CAD-06 | **TES Inteligente**: regra para a operação do `GK_MGROPER`, o cliente GM e os produtos P1 e P2, com uma TES de venda que gera nota (Bloco 7). | |
| CAD-07 | **Campos obrigatórios** do pedido de venda com inicializador padrão ou gatilho; sem isso, a MATA410 recusa o pedido da integração. | |
| CAD-08 | **Empresa/filial 01/02** (se as tabelas forem exclusivas) **e empresa 02/01**: cliente GM com Cod.Cli EDI `MZ7`, ativo, com condição de pagamento e tabela de preço; amarração `26306724` → P1; P1 ativo e com preço; regra de TES; `GK_MGROPER` (PAR-07). Na empresa 02, o Emp/Fil Prod não é usado: o encaminhamento usa o cadastro da empresa 01. | |
| CAD-09 | **Segundo cliente** de teste, sem Cod.Cli EDI (caso de código EDI repetido, Bloco 4). | |
| CAD-10 | **PCP**: abertura de OP a partir do pedido de venda (para gravar o vínculo da OP com o item do pedido), apontamento de produção e de perda e encerramento de OP liberados ao usuário do PCP. | |
| CAD-11 | **Faturamento**: série de nota de homologação, para liberar e faturar parte de um pedido (Bloco 7). | |

## 9. Configuração de menus

Configurador > Ambiente > Cadastros > Menus. Responsáveis: TI e CT.

| ID | Ação | Resultado esperado | OK |
|---|---|---|---|
| MNU-01 | Abrir o menu do Faturamento (SIGAFAT) usado pelos grupos do EDI e do PCP e incluir o item **Monitor da Integração MGR** no submenu escolhido pela Evog (sugestão: Atualizações > Pedidos). Programa `U_MONITORMGR`, do tipo função de usuário (se o editor pedir o nome sem o prefixo, informar `MONITORMGR`); módulo Faturamento; tabelas ZZ0 e ZZ1; todas as opções liberadas. | Item gravado no menu. | |
| MNU-02 | No cadastro de grupos de usuários do Configurador, associar esse menu ao grupo do EDI e ao grupo do PCP. Se a Evog restringir o PCP, liberar para ele ao menos Visualizar, Informação tratada e Desfazer informação tratada. | Menu associado aos dois grupos. | |
| MNU-03 | Entrar no SIGAFAT com o usuário do EDI e abrir o item. | Monitor com o título "Monitor da Integração MGR" e as opções Visualizar, Reprocessar, Importar arquivo, Informação tratada e Desfazer informação tratada, além de pesquisa e filtro. | |
| MNU-04 | Com o mesmo usuário, abrir a MATA410. | Em Outras Ações aparece **Histórico de alterações** (ponto de entrada `MA410MNU`, sem cadastro de menu). | |
| MNU-05 | Repetir o MNU-03 com o usuário do PCP. | Monitor com as opções liberadas ao grupo. | |
| MNU-06 | Conferir os menus do ambiente. | Nenhuma função interna da seção 3 (`U_GERAPEDIDOMGR`, `U_S...`, `U_J...`) em menu. | |

## 10. Configuração dos agendamentos (Schedule)

As duas etapas rodam por agendamento na empresa/filial central `01`/`01`. A Etapa 1 busca os arquivos na MGRNET e grava a ZZ0; a Etapa 2 processa os arquivos pendentes e gera ou altera os pedidos. Cada etapa tem trava própria: uma execução não começa enquanto a anterior está rodando, mesmo que agendada em outra filial. Responsáveis: TI e CT.

| Etapa | Rotina | Empresa/Filial | Produção | Homologação (durante o roteiro) |
|---|---|---|---|---|
| 1 — Recepção dos arquivos | `U_SBUSCAARQUIVOSMGR` | `01`/`01` | a cada 15 minutos | desativada até o Bloco 10 |
| 2 — Geração dos pedidos | `U_SPROCESSAPEDIDOSMGR` | `01`/`01` | a cada 15 minutos | a cada 2 minutos |

| ID | Ação | Resultado esperado | OK |
|---|---|---|---|
| SCH-01 | TI: confirmar o serviço do Schedule no AppServer que vai executar os agendamentos — jobs `FWSCHDMANAG` e `FWSCHDQUEUE` carregados no `[OnStart]` do `appserver.ini` e agente do Schedule cadastrado para o ambiente. Manter o Schedule em um único AppServer e cadastrar os agendamentos conectado a ele, porque o Schedule grava controles no `appserver.ini` desse servidor. | Serviço ativo. | |
| SCH-02 | Configurador > Ambiente > Schedule > Schedule, opção Cadastro: incluir o agendamento da Etapa 2 — rotina `U_SPROCESSAPEDIDOSMGR`, empresa `01`, filial `01`, recorrência diária repetindo a cada 2 minutos durante o roteiro, ativo. | Agendamento gravado com o nome completo da rotina (21 caracteres). Se o campo não aceitar o nome ou a rotina não executar, usar a alternativa por job (SCH-05). | |
| SCH-03 | Incluir o agendamento da Etapa 1 — `U_SBUSCAARQUIVOSMGR`, `01`/`01`, a cada 15 minutos — e deixá-lo **desativado** até o Bloco 10 (ou cadastrá-lo só no Bloco 10). | Nenhum arquivo baixado da MGRNET enquanto desativado. | |
| SCH-04 | Depois de dois ciclos, conferir o `console.log` do AppServer. | Linhas "[processaPedidosMGR] `<data/hora>` ambiente preparado - Empresa 01 / Filial 01", de início e fim, e "encerrando - Empresa 01 / Filial 01", sem erro. Sem arquivos pendentes, a execução só registra o início e o fim. | |
| SCH-05 | **Só se o Schedule não aceitar as rotinas**: configurar os jobs no `appserver.ini` do servidor de jobs (modelo abaixo). | Jobs executando a cada `RefreshRate` segundos, com as mesmas mensagens do SCH-04. | |

Modelo da alternativa por job (SCH-05):

```ini
[OnStart]
Jobs=MGR_BUSCAARQ,MGR_PROCPED
RefreshRate=900

[MGR_BUSCAARQ]
Main=U_JBUSCAARQUIVOSMGR
Environment=<ambiente>
nParms=2
Parm1=01
Parm2=01

[MGR_PROCPED]
Main=U_JPROCESSAPEDIDOSMGR
Environment=<ambiente>
nParms=2
Parm1=01
Parm2=01
```

- Se o `[OnStart]` já tiver a chave `Jobs` (ex.: com os jobs do Schedule), acrescentar os dois nomes sem apagar os existentes.
- O `RefreshRate` fica no `[OnStart]` e vale para todos os jobs dessa seção: confirmar com a TI o efeito nos jobs existentes e a posição da chave na documentação da versão do AppServer. Em homologação, a TI pode usar um intervalo menor durante o roteiro.
- Enquanto a Etapa 1 não puder rodar (PRE-11), deixar só o `MGR_PROCPED` na chave `Jobs`.

Cuidados:

- Para mudar o intervalo de um agendamento, excluí-lo e incluí-lo de novo: com a recorrência Sempre Ativo, alterações posteriores não são consideradas.
- **Não executar a Etapa 2 (`U_JPROCESSAPEDIDOSMGR`) pelo SmartClient** durante o roteiro: com tela, a integração registra o processamento como feito pelo monitor, e os resultados esperados de responsável e origem não batem. A Etapa 1 pode ser executada pelo SmartClient (Bloco 10).

## 11. Roteiro de validação

### Bloco 0 — Verificação inicial

Responsáveis: CT e EDI.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B0-01 | Abrir o monitor com o usuário do EDI. | Lista vazia; título "Monitor da Integração MGR"; colunas conforme o protótipo da seção 6.8 da documentação funcional, com Inf. PCP logo depois de Status. | TEST-018 | |
| B0-02 | Duplo clique na coluna de cor. | Legenda: Pendente (amarelo), Integrado (verde), Erro (vermelho) e Desconsiderado (azul). | TEST-018 | |
| B0-03 | Abrir o filtro. | Filtros por status e o filtro **Informação ao PCP**. | TEST-018 | |
| B0-04 | Importar um arquivo `.txt` vazio. | "O arquivo `<nome>` está vazio."; nenhum registro novo. | — | |
| B0-05 | MATA410: posicionar um pedido existente, digitado na Evog, e abrir o Histórico. | "O pedido `<número>` não foi gerado pela integração EDI e não tem histórico de alterações." | TEST-048 | |

### Bloco 1 — Pedido DELFOR, reimportação, alteração e histórico

Responsáveis: EDI, COM e CF. Entregas: 07/12/2026, 15/03/2027, 05/04/2027, 26/04/2027, 17/05/2027 e 07/06/2027.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B1-01 | Importar `M01` e conferir o registro antes do ciclo. | Pendente; Remetente MANUAL; Assunto IMPORTACAO MANUAL; GUI vazio. | TEST-018 | |
| B1-02 | Depois do ciclo, conferir o arquivo. | Integrado; Tipo DELFOR; Inf. PCP vazio; Resultado "Pedido `<PV-A>` gerado em 01/01 com 5 item(ns)"; em Visualizar, a grade Pedidos gerados com o PV-A (empresa 01, filial 01). | TEST-017 | |
| B1-03 | MATA410: consultar o PV-A. | Cliente GM; 5 itens do P1 com 1.040 e entregas 07/12/2026, 15/03/2027, 05/04/2027, 26/04/2027 e 17/05/2027 (a primeira, já passada, sem ajuste); pedido do cliente `4D5V0020` nos itens; preço da tabela e TES da regra; cabeçalho com ID EDI MGR = ID do arquivo, GUI EDI MGR vazio, Pedido EDI `4D5V0020` e Tipo EDI DELFOR; pedido sem liberação, mesmo com a pergunta da MATA410 configurada para liberar. | TEST-017, TEST-023 | |
| B1-04 | Importar `M01` de novo. | Integrado; "Nenhum pedido gerado ou alterado: 5 entrega(s) com quantidade igual à do pedido"; nenhum pedido novo; grade vazia. | TEST-025 | |
| B1-05 | Importar `M02`. | Integrado; Resultado: "Pedido PV-A alterado em 01/01: item 02 (produto P1, entrega 15/03/2027) de 1.040 para 980", "Pedido PV-A alterado em 01/01: item 03 (produto P1, entrega 05/04/2027) de 1.040 para 1.100", "Pedido `<PV-B>` gerado em 01/01 com 1 item(ns)" e "3 entrega(s) sem alteração: quantidade igual à do pedido". PV-A: itens 02 e 03 com 980 e 1.100, sem mudar preço, TES nem entrega; itens 01, 04 e 05 sem alteração. PV-B: 1 item de 07/06/2027 com 1.040. Grade: só o PV-B. | TEST-041 | |
| B1-06 | Histórico do PV-A. | Janela "Histórico de alterações do Pedido de Venda", com pedido, emissão, cliente e Pedido EDI `4D5V0020`; 2 linhas (itens 02 e 03): Qtd. Anterior 1.040, Variação -60 e +60, Saldo Final 980 e 1.100, Responsável "Processamento via EDI". Sem linhas de alteração manual em dobro. | TEST-048, TEST-050 | |
| B1-07 | Histórico do PV-B. | "O pedido `<PV-B>` não tem alterações registradas." | TEST-048 | |
| B1-08 | MATA410, usuário do COM: alterar o PV-A — item 04 de 1.040 para 1.000 e, no item 05, outro campo editável, sem mudar a quantidade — e confirmar. Abrir o Histórico. | Linha nova no topo: item 04, Qtd. Anterior 1.040, Variação -40, Saldo Final 1.000, Responsável = nome do usuário. Nenhuma linha para o item 05. | TEST-050 | |
| B1-09 | Alterar de novo a quantidade de um item do PV-A e sair sem confirmar. | Quantidade sem mudança; Histórico sem linha nova. | TEST-050 | |
| B1-10 | MATA410: copiar o PV-A e confirmar a cópia. Excluir a cópia em seguida. | Pedido novo com ID EDI MGR, GUI EDI MGR, Pedido EDI e Tipo EDI vazios; o PV-A mantém os seus. | TEST-024 | |

### Bloco 2 — DELJIT, vários pedidos do cliente e pedido manual

Responsáveis: EDI e COM. Entregas: 10/12/2026, 17/12/2026, 11/01/2027, 18/01/2027 e 25/01/2027 (e 15/03/2027, do PV-A).

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B2-01 | MATA410, usuário do COM: incluir um pedido manual (PV-MAN) do cliente GM com o P1, entrega 10/12/2026 e 500. Depois, alterar a quantidade para 600 e abrir o Histórico. | "O pedido `<PV-MAN>` não foi gerado pela integração EDI e não tem histórico de alterações." | TEST-048, TEST-050 | |
| B2-02 | Importar `M03`. | Integrado; Tipo DELJIT; "Pedido `<PV-C>` gerado em 01/01 com 2 item(ns)". PV-C: Tipo EDI DELJIT, Pedido EDI vazio, entregas 10/12/2026 e 17/12/2026 com 1.040. PV-MAN continua com 600. | TEST-003, TEST-044 | |
| B2-03 | Importar `M04`. | Integrado; "Pedido `<PV-D>` gerado em 01/01 com 1 item(ns)" e "Pedido `<PV-E>` gerado em 01/01 com 1 item(ns)"; PV-D com Pedido EDI `PEDTESTE01` (11/01/2027) e PV-E com `PEDTESTE02` (18/01/2027); grade com os dois pedidos. | TEST-028 | |
| B2-04 | Importar `M05`. | Integrado; "Pedido PV-A alterado em 01/01: item 02 (produto P1, entrega 15/03/2027) de 980 para 900" e "Pedido `<PV-F>` gerado em 01/01 com 1 item(ns)". O PV-A continua com Tipo EDI DELFOR e Pedido EDI `4D5V0020`; o PV-F (25/01/2027) é DELJIT; nenhum pedido novo para 15/03/2027. | TEST-045 | |
| B2-05 | Histórico do PV-A. | 4 linhas, da mais recente para a mais antiga: item 02 (980 → 900, "Processamento via EDI"), item 04 (alteração manual do B1-08) e itens 02 e 03 do B1-05. | TEST-048 | |

### Bloco 3 — Tipos de release e layout

Responsáveis: EDI e CT.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B3-01 | Importar `M06` (tipo 3 — Atraso). | Desconsiderado (azul); Tipo Atraso; "Tipo de release 3 não configurado para gerar pedido (GK_MGRTPRL)"; nenhum pedido. | TEST-038 | |
| B3-02 | Reprocessar o arquivo do B3-01. | "Somente registros com erro podem ser reprocessados". | TEST-018 | |
| B3-03 | Mudar o `GK_MGRTPRL` para `2` e importar `M01`. Depois, voltar o `GK_MGRTPRL` para `1,2`. | Desconsiderado; "Tipo de release 1 não configurado para gerar pedido (GK_MGRTPRL)"; nenhum pedido. | TEST-039 | |
| B3-04 | Importar `M07` (linha de 100 posições). | Erro; "Layout não reconhecido: linha 1 com 100 posições". | TEST-019 | |
| B3-05 | Importar `M08` (tipo de release 9). | Erro; "Layout não reconhecido: tipo de release 9 na linha 1". | — | |
| B3-06 | Importar `M09` (data de entrega inválida). | Erro; "Inconsistência de layout na data de entrega: linha 1 com a data '20271340'". | — | |
| B3-07 | Importar `M10` (cópia do `GM PED.txt`: entrega 11/12/2026 com quantidade zero, sem pedido nessa data). | Integrado; Inf. PCP vazio; "Observação: entrega cancelada no arquivo (quantidade zero) sem pedido: produto P1, entrega 11/12/2026. Linha ignorada."; nenhum pedido. | TEST-004 | |
| B3-08 | Importar `M11` (120 entregas, de 01/08/2027 a 28/11/2027). | Integrado; "Pedido `<PV-G>` gerado em 01/01 com 120 item(ns)"; itens numerados de 01 a 99 e depois 9A, 9B... | TEST-040 | |

### Bloco 4 — Erros de cadastro e reprocessamento

Responsáveis: EDI, COM, FIS e CT. O arquivo `M12` traz dois pedidos do cliente: `PEDERRO01` (item `26306724`, entrega 01/02/2027) e `PEDERRO02` (item `99999999`, ainda sem amarração, entrega 08/02/2027). Em cada passo, uma alteração de cadastro e o Reprocessar do `M12`; desfazer a alteração antes do passo seguinte, como indicado. A partir do B4-04, o pedido `PEDERRO02` sempre traz também "Item cliente 99999999 sem amarração Produto x Cliente (SA7)", que só é corrigido no B4-13.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B4-01 | Limpar o Cod.Cli EDI do cliente GM na empresa 01 e importar `M12`. Depois, devolver o código `MZ7`. | Erro; para os dois pedidos, "Cliente não encontrado/ambíguo para o código EDI MZ7 (A1_ZIDEDI)". | TEST-005 | |
| B4-02 | Informar `MZ7` no Cod.Cli EDI do segundo cliente (CAD-09) e Reprocessar. Depois, limpar o código do segundo cliente. | Erro; "Cliente não encontrado/ambíguo para o código EDI MZ7 (A1_ZIDEDI)". | TEST-027 | |
| B4-03 | Limpar o Emp/Fil Prod do cliente GM e Reprocessar. Depois, devolver `0101`. | Erro; "Cliente `<código>`/`<loja>` sem empresa/filial produtora válida (A1_ZFILPRD)". | TEST-021 | |
| B4-04 | Bloquear o cliente GM e Reprocessar. Depois, desbloquear. | Erro; "Cliente `<código>`/`<loja>` bloqueado em 01/01". | TEST-037 | |
| B4-05 | Retirar o preço do P1 da tabela do cliente e Reprocessar. Depois, devolver o preço. | Erro; "Produto `<P1>` sem preço na tabela `<tabela>`". | TEST-007 | |
| B4-06 | Limpar o `GK_MGROPER` da empresa 01 e Reprocessar. Depois, devolver o valor. | Erro; "Parâmetro GK_MGROPER não preenchido em 01/01". | TEST-008 | |
| B4-07 | Desativar a regra de TES Inteligente do P1 e Reprocessar. Depois, reativá-la. | Erro; "Sem TES Inteligente (SFM) para a operação `<operação>`, cliente `<código>`/`<loja>`..."; nenhum pedido. | TEST-033 | |
| B4-08 | Incluir uma segunda amarração do cliente GM com o item `26306724`, agora para o P2, e Reprocessar. Depois, excluir essa amarração. | Erro; "Item cliente 26306724 ambíguo na SA7:" seguido de P1 e P2. | TEST-026 | |
| B4-09 | Bloquear a TES da regra e Reprocessar. Depois, desbloqueá-la. | Erro; "Erro na inclusão do pedido em 01/01:" seguido do texto da MATA410; nenhum pedido gravado. | TEST-009 | |
| B4-10 | Reprocessar, com os cadastros corretos. | Erro, porque o `PEDERRO02` continua sem amarração; Resultado com "Pedido `<PV-H>` gerado em 01/01 com 1 item(ns)" e "Item cliente 99999999 sem amarração Produto x Cliente (SA7)"; grade com o PV-H. | TEST-029 | |
| B4-11 | Importar `M03` de novo. | Integrado; "Nenhum pedido gerado ou alterado: 2 entrega(s) com quantidade igual à do pedido". O passo cria um arquivo integrado mais recente do remetente MANUAL. | TEST-025 | |
| B4-12 | Reprocessar o `M12` e responder **Não** ao aviso. | Antes da confirmação: "Existe arquivo mais recente do mesmo remetente já integrado: `<M03>`, de `<data>`. Reprocessar este arquivo pode voltar quantidades antigas nos pedidos. Confirma?". Com Não, nada é processado e o `M12` continua com Erro. | TEST-051 | |
| B4-13 | Incluir a amarração do cliente GM com o item `99999999` para o P2. Reprocessar o `M12`, respondendo Sim ao aviso e à confirmação "Confirma o reprocessamento do arquivo `<M12>`? Pedidos já gerados ou alterados não se repetem.". | "Arquivo `<M12>` reprocessado. Status: Integrado."; Resultado com "Pedido do grupo MZ7/PEDERRO01 já gerado anteriormente" e "Pedido `<PV-I>` gerado em 01/01 com 1 item(ns)"; grade com PV-H e PV-I; nenhum pedido em dobro. | TEST-029, TEST-051 | |
| B4-14 | Reprocessar o `M12`, agora Integrado. | "Somente registros com erro podem ser reprocessados". | TEST-018 | |

### Bloco 5 — Empresa/filial produtora

Responsáveis: EDI, COM e CT. Entregas: 01/03/2027, 08/03/2027, 22/03/2027 e 29/03/2027.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B5-01 | Cliente GM na empresa 01 com Emp/Fil Prod = `0102`. Importar `M13`. | Integrado; no console, "ID `<id>` grupo MZ7/4D5V0020 -> thread em 01/02"; "Pedido `<PV-J>` gerado em 01/02 com 2 item(ns)"; grade com empresa 01 e filial 02; PV-J na MATA410 da filial 02. | TEST-035 | |
| B5-02 | Emp/Fil Prod = `0201`. Importar `M14`. | Integrado; "Pedido `<PV-K>` gerado em 02/01 com 2 item(ns)"; grade com empresa 02 e filial 01; PV-K na MATA410 da empresa 02, com preço e TES da 02/01; o arquivo e a grade continuam na empresa 01. | TEST-022 | |
| B5-03 | Bloquear o cliente GM na empresa 01 (lá ele só serve de DE-PARA). Importar `M15`. Abrir o Histórico do PV-K na MATA410 da empresa 02. | Integrado; "Pedido PV-K alterado em 02/01: item 01 (produto P1, entrega 22/03/2027) de 1.040 para 980" e "1 entrega(s) sem alteração: quantidade igual à do pedido"; Histórico com a linha da alteração e Responsável "Processamento via EDI". | TEST-036, TEST-049 | |
| B5-04 | Bloquear o cliente GM na empresa 02. Importar `M14`. | Erro; "Cliente `<código>`/`<loja>` bloqueado em 02/01"; PV-K sem mudança. | TEST-037 | |
| B5-05 | Desbloquear o cliente na empresa 02 e Reprocessar o arquivo do B5-04. | Integrado; "Pedido PV-K alterado em 02/01: item 01 (...) de 980 para 1.040"; Histórico do PV-K com Responsável "Processamento via EDI (`<usuário>`)". | TEST-042, TEST-049 | |
| B5-06 | Abrir o monitor na filial 02 da empresa 01 e, depois, na empresa 02. | Filial 02: os mesmos arquivos e pedidos (tabelas compartilhadas). Empresa 02: monitor vazio, porque os arquivos ficam sempre na empresa 01. | TEST-031 | |
| B5-07 | Devolver o cliente GM da empresa 01 para Emp/Fil Prod `0101` e desbloqueá-lo. | Cadastro como no CAD-01. | — | |

### Bloco 6 — Ordens de produção e informação ao PCP

Responsáveis: PCP, EDI e CT. Entregas: 05/07/2027 (item A), 12/07/2027 (item B) e 19/07/2027 (item C). Toda OP deste bloco é aberta a partir do pedido de venda, para ficar vinculada ao item. "Apontar parcial" é apontar produção sem encerrar a OP.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B6-01 | Importar `OP_A_1000`. | "Pedido `<PV-L>` gerado em 01/01 com 1 item(ns)", com 1.000. | — | |
| B6-02 | PCP: abrir a OP1 de 1.000 para o item do PV-L, sem apontamento. Importar `OP_A_800`. | Erro; PV-L continua com 1.000; Resultado: "Pedido PV-L/item 01 (produto P1, entrega 05/07/2027) não alterado: OP em aberto. É necessário excluir a OP no PCP e reprocessar o arquivo.", "OP para exclusão: `<OP1>`", "Qtd. da OP: 1.000", "Qtd. no novo EDI: 800", "Qtd. produzida: 0" e "Ação do PCP: Produzir 800". Inf. PCP vazio. | TEST-042 | |
| B6-03 | PCP: excluir a OP1. Reprocessar o `OP_A_800`. | Integrado; "Pedido PV-L alterado em 01/01: item 01 (produto P1, entrega 05/07/2027) de 1.000 para 800"; Histórico com Responsável "Processamento via EDI (`<usuário>`)". | TEST-042 | |
| B6-04 | Importar `OP_A_1000`. | PV-L de 800 para 1.000. | — | |
| B6-05 | PCP: abrir a OP2 de 1.000 para o item, apontar 300 (parcial) e tentar excluir a OP2. Importar `OP_A_800`. | A exclusão da OP2 é recusada (Help `MA650INI`). Arquivo com Erro: "...É necessário encerrar a OP no PCP e reprocessar o arquivo.", "OP para encerramento: `<OP2>`", "Qtd. da OP: 1.000", "Qtd. no novo EDI: 800", "Qtd. produzida: 300" e "Ação do PCP: Encerrar a OP e produzir mais 500 em OP nova". | TEST-052 | |
| B6-06 | PCP: encerrar a OP2 e, **antes** de reprocessar, abrir a OP3 de 500 para o item, sem apontamento. Reprocessar o arquivo do B6-05. | Erro de novo: "...É necessário excluir a OP no PCP e reprocessar o arquivo.", "OP para exclusão: `<OP3>`", "Qtd. da OP: 800", "Qtd. no novo EDI: 800", "Qtd. produzida: 300" e "Ação do PCP: Excluir a OP e produzir mais 500 em OP nova". | TEST-053 | |
| B6-07 | PCP: excluir a OP3. Reprocessar. | Integrado; "Pedido PV-L alterado em 01/01: item 01 (...) de 1.000 para 800" e o bloco "Informação ao PCP: pedido PV-L/item 01 (produto P1, entrega 05/07/2027) alterado com OP já encerrada.", "OP encerrada: `<OP2>`", "Qtd. da OP: 300", "Qtd. no novo EDI: 800", "Qtd. produzida: 300" e "Ação do PCP: Produzir mais 500 em OP nova". Inf. PCP Sim; o arquivo aparece no filtro Informação ao PCP; o Resultado mantém os erros anteriores. | TEST-053, TEST-055 | |
| B6-08 | PCP: abrir a OP4 de 500 para o item e apontar 200 (parcial). Importar `OP_A_900`. | Erro; só a OP4 em "OP para encerramento"; "Qtd. da OP: 800", "Qtd. no novo EDI: 900", "Qtd. produzida: 500" e "Ação do PCP: Encerrar a OP e produzir mais 400 em OP nova". Este arquivo fica com Erro até o fim do teste. | TEST-054 | |
| B6-09 | Importar `OP_B_1000`. | "Pedido `<PV-M>` gerado em 01/01 com 1 item(ns)", com 1.000. | — | |
| B6-10 | PCP: abrir a OP5 de 1.000 para o item e apontar 800 (parcial). Importar `OP_B_800`. | Erro; "Qtd. da OP: 1.000", "Qtd. produzida: 800" e "Ação do PCP: Encerrar a OP". | TEST-052 | |
| B6-11 | PCP: apontar mais 100 (parcial). Reprocessar. | Erro; "Qtd. produzida: 900" e "Ação do PCP: Encerrar e manter 100 em estoque". | TEST-052 | |
| B6-12 | PCP: apontar mais 100 como parcial (a OP continua em aberto com 1.000 produzidas). Reprocessar. | Erro; "Qtd. produzida: 1.000" e "Ação do PCP: Manter 200 em estoque excedente". | TEST-052 | |
| B6-13 | PCP: encerrar a OP5. Reprocessar. | Integrado; "...de 1.000 para 800" e o bloco "Informação ao PCP: ...alterado com OP já encerrada.", "OP encerrada: `<OP5>`", "Qtd. da OP: 1.000", "Qtd. no novo EDI: 800", "Qtd. produzida: 1.000" e "Ação do PCP: Manter 200 em estoque excedente"; Inf. PCP Sim. | TEST-053 | |
| B6-14 | Importar `OP_B_1200`. | Integrado; "...de 800 para 1.200" e o bloco com "Ação do PCP: Produzir mais 200 em OP nova"; Inf. PCP Sim. | TEST-053 | |
| B6-15 | Importar `OP_B_1000`. | Integrado; "...de 1.200 para 1.000", sem bloco; Inf. PCP vazio; o arquivo não aparece no filtro Informação ao PCP. | TEST-053, TEST-055 | |
| B6-16 | Importar `OP_C_1000`. | "Pedido `<PV-N>` gerado em 01/01 com 1 item(ns)", com 1.000. | — | |
| B6-17 | PCP: abrir a OP6 de 1.000 para o item e apontar só perda de 20. Importar `OP_C_800`. | Erro; "OP para encerramento: `<OP6>`", "Qtd. produzida: 0" e "Ação do PCP: Produzir 800". | TEST-052 | |
| B6-18 | PCP: apontar 280 boas (parcial). Reprocessar. | Erro; "Qtd. produzida: 280" (a perda não conta) e "Ação do PCP: Encerrar a OP e produzir mais 520 em OP nova". | TEST-052 | |
| B6-19 | PCP: abrir uma OP de 1.040 para o item 05 do PV-A, sem apontamento. Importar `M02`. Depois, excluir essa OP. | Integrado, sem erro: "Pedido PV-A alterado em 01/01: item 02 (produto P1, entrega 15/03/2027) de 900 para 980", "Pedido PV-A alterado em 01/01: item 04 (produto P1, entrega 26/04/2027) de 1.000 para 1.040" e "4 entrega(s) sem alteração: quantidade igual à do pedido". A OP do item 05 não impede a alteração dos outros itens. | TEST-043 | |
| B6-20 | Importar `OP_2GRUPOS` (pedido `GRUPO01` com 500 em 05/07/2027; pedido `GRUPO02` com 900 em 12/07/2027). | Erro e Inf. PCP Sim: o arquivo aparece no filtro de Erro e no filtro Informação ao PCP. Item A: "Pedido PV-L/item 01 (...) não alterado: OP em aberto. É necessário encerrar a OP no PCP e reprocessar o arquivo.", "OP para encerramento: `<OP4>`", "Qtd. da OP: 800", "Qtd. no novo EDI: 500", "Qtd. produzida: 500" e "Ação do PCP: Encerrar a OP". Item B: "Pedido PV-M alterado em 01/01: item 01 (produto P1, entrega 12/07/2027) de 1.000 para 900" e o bloco com "Ação do PCP: Manter 100 em estoque excedente". | TEST-055 | |
| B6-21 | (Opcional, duas sessões) Sessão 1: Informação tratada no `OP_2GRUPOS`, sem responder à confirmação. Sessão 2: o PCP encerra a OP4 e reprocessa o `OP_2GRUPOS`. Sessão 1: responder Sim. | "O arquivo foi processado de novo enquanto a confirmação estava aberta. Confira a pasta Resultado antes de marcar a informação como tratada."; Inf. PCP continua Sim. | TEST-056 | |
| B6-22 | Se o B6-21 não foi feito: o PCP encerra a OP4 e Reprocessar o `OP_2GRUPOS`. Conferir o resultado. | Integrado; "Pedido PV-L alterado em 01/01: item 01 (...) de 800 para 500", sem bloco, e "Nenhum pedido gerado ou alterado: 1 entrega(s) com quantidade igual à do pedido" (item B, já alterado no B6-20); Inf. PCP continua Sim, porque a informação do item B ainda não foi tratada. | TEST-055 | |

### Bloco 7 — Pedido faturado

Responsáveis: COM, FIS e EDI. Entrega: 26/07/2027.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B7-01 | Importar `FAT_1040`. | "Pedido `<PV-O>` gerado em 01/01 com 1 item(ns)", com 1.040. | — | |
| B7-02 | COM e FIS: liberar 400 do item do PV-O e emitir a nota (série de homologação). Importar `FAT_0`. | Integrado; pedido sem mudança; bloco "Informação ao PCP: entrega cancelada no arquivo (quantidade zero) para o pedido PV-O/item 01 (produto P1, entrega 26/07/2027). O pedido não foi alterado.", "Qtd. do pedido: 1.040", "Qtd. faturada: 400" e "OP vinculada: nenhuma"; Inf. PCP Sim. | TEST-059 | |
| B7-03 | Importar `FAT_980`. | Integrado; "...de 1.040 para 980" (580 a entregar); Histórico com Variação -60. | TEST-047 | |
| B7-04 | Importar `FAT_300`. | Erro; "Pedido PV-O/item 01 já tem 400 faturada(s), mais que a quantidade do arquivo (300)"; nada alterado. | TEST-047 | |
| B7-05 | Importar `FAT_400`. | Integrado; "...de 980 para 400"; item sem saldo a entregar. | TEST-047 | |
| B7-06 | Importar `FAT_0`. | Integrado; "Observação: entrega cancelada no arquivo (quantidade zero) para o pedido PV-O/item 01 (produto P1, entrega 26/07/2027), já faturado por completo. Nada a cancelar."; Inf. PCP vazio. | TEST-059 | |
| B7-07 | Com o `MV_ALTPED` = `S` (PAR-10), importar `FAT_1200`. | Integrado; "...de 400 para 1.200" (800 a entregar): a MATA410 aceita a alteração do pedido inteiro faturado. | TEST-047 | |
| B7-08 | COM: eliminar o resíduo do item do PV-O (MATA500). Importar `FAT_0`. | Integrado; "Observação: entrega cancelada no arquivo (quantidade zero) sem pedido: produto P1, entrega 26/07/2027. Linha ignorada."; Inf. PCP vazio. | TEST-059 | |
| B7-09 | Importar `FAT_1100`. | Integrado; "Pedido `<PV-P>` gerado em 01/01 com 1 item(ns)": o item eliminado por resíduo é ignorado. | TEST-047 | |
| B7-10 | (Opcional — CT, só em homologação) Copiar o PV-P (cópia PV-COP) e preencher por SQL o ID EDI MGR (`C5_ZIDZZ0`) da cópia com o ID do `FAT_1100`, simulando dois pedidos EDI na mesma entrega. Importar `FAT_1000` e, depois, `FAT_0`. Excluir o PV-COP no fim. | `FAT_1000`: Erro, "Mais de um pedido EDI com o produto P1 e entrega 26/07/2027:" seguido dos dois pedidos. `FAT_0`: Integrado, com um bloco de entrega cancelada para cada pedido. | TEST-047, TEST-059 | |

### Bloco 8 — Entrega cancelada e marcação da informação ao PCP

Responsáveis: PCP e EDI. Entregas: 06/12/2027, 13/12/2027 e 20/12/2027.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B8-01 | Importar `CAN_BASE`. | "Pedido `<PV-Q>` gerado em 01/01 com 3 item(ns)", com 1.040 cada. | — | |
| B8-02 | Importar `CAN_0` (entrega de 13/12/2027 com quantidade zero). | Integrado; "Nenhum pedido gerado ou alterado: 2 entrega(s) com quantidade igual à do pedido" e o bloco "Informação ao PCP: entrega cancelada no arquivo (quantidade zero) para o pedido PV-Q/item 02 (produto P1, entrega 13/12/2027). O pedido não foi alterado.", "Qtd. do pedido: 1.040", "Qtd. faturada: 0" e "OP vinculada: nenhuma"; o item 02 continua com 1.040; Inf. PCP Sim; arquivo no filtro Informação ao PCP. | TEST-057 | |
| B8-03 | Usuário do PCP: Informação tratada no `CAN_0`; responder Não. Repetir e responder Sim. | Confirmação "Marcar como tratada a informação ao PCP do arquivo `<CAN_0>`? Último processamento: `<data>` `<hora>`. O arquivo sai do filtro Informação ao PCP.". Com Não, nada muda. Com Sim: "Informação ao PCP do arquivo `<CAN_0>` marcada como tratada."; Inf. PCP Tratada; status, data e hora do processamento sem mudança; Resultado termina com a data, a hora e "Informação ao PCP tratada por `<usuário>`"; o arquivo sai do filtro. | TEST-056 | |
| B8-04 | Informação tratada de novo no `CAN_0` e num arquivo com Inf. PCP vazio (ex.: `M01`). | "Somente arquivos com informação ao PCP podem ser marcados como tratados". | TEST-056 | |
| B8-05 | Desfazer informação tratada no `CAN_0`; responder Sim. | Confirmação "Desfazer a informação tratada do arquivo `<CAN_0>`? O arquivo volta para o filtro Informação ao PCP."; depois, "Informação ao PCP do arquivo `<CAN_0>` de volta ao filtro Informação ao PCP."; Inf. PCP Sim; Resultado com "Informação tratada desfeita por `<usuário>`". | TEST-056 | |
| B8-06 | Desfazer informação tratada de novo no `CAN_0`, agora com Inf. PCP Sim. | "Somente informações ao PCP já tratadas podem ser desfeitas". | TEST-056 | |
| B8-07 | Usuário do EDI: Informação tratada no `CAN_0`. | Tratada, com "Informação ao PCP tratada por `<usuário do EDI>`". | TEST-056 | |
| B8-08 | (Opcional, duas sessões) Abrir nas duas sessões a confirmação do Desfazer no `CAN_0`; responder Sim na sessão 2 e depois na sessão 1. Marcar de novo como tratada no fim. | Sessão 1: "A marcação do arquivo mudou enquanto a confirmação estava aberta. Confira a pasta Resultado."; uma só linha "Informação tratada desfeita" no Resultado. | TEST-056 | |
| B8-09 | PCP: abrir a OP7 de 1.040 para o item 02 do PV-Q e apontar 300 (parcial). Importar `CAN_0`. | Integrado, sem erro; pedido sem mudança; bloco com "OP em aberto: `<OP7>`", "Qtd. da OP: 1.040" e "Qtd. produzida: 300"; a OP7 não muda; o arquivo novo também fica com Inf. PCP Sim. | TEST-058, TEST-059 | |
| B8-10 | PCP: encerrar a OP7. Importar `CAN_0`. | Bloco com "OP encerrada: `<OP7>`", "Qtd. da OP: 300" e "Qtd. produzida: 300". | TEST-058 | |
| B8-11 | Importar `CAN_0_ALT` (item 02 zerado e item 03 com 1.100). | Integrado; "Pedido PV-Q alterado em 01/01: item 03 (produto P1, entrega 20/12/2027) de 1.040 para 1.100", "1 entrega(s) sem alteração: quantidade igual à do pedido" e, depois, o bloco do item 02. | TEST-058 | |
| B8-12 | Excluir a amarração do item `99999999` (incluída no B4-13). Importar `CAN_0_SEMSA7` (item `99999999` em 06/12/2027 com 1.040; item `26306724` em 13/12/2027 com zero). | Erro; "Item cliente 99999999 sem amarração Produto x Cliente (SA7)"; sem o bloco do cancelamento; Inf. PCP vazio. | TEST-058 | |
| B8-13 | Incluir de novo a amarração `99999999` → P2. Reprocessar. | Integrado; "Pedido `<PV-R>` gerado em 01/01 com 1 item(ns)" e o bloco do item 02 do PV-Q; Inf. PCP Sim. | TEST-058 | |

### Bloco 9 — Concorrência e travas

Responsáveis: COM e CT.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B9-01 | Usuário do COM: abrir o PV-A em alteração na MATA410 e manter a tela aberta. Importar `TST21` (entrega 05/04/2027 com 1.000). | Erro com "Erro na alteração do pedido PV-A em 01/01:" seguido do texto da MATA410 sobre o pedido em uso; PV-A sem mudança; Histórico sem linha nova. | TEST-046 | |
| B9-02 | Fechar a MATA410 sem gravar. Reprocessar o `TST21`. | Integrado; "Pedido PV-A alterado em 01/01: item 03 (produto P1, entrega 05/04/2027) de 1.100 para 1.000"; Histórico com Responsável "Processamento via EDI (`<usuário>`)". | TEST-046 | |
| B9-03 | (Opcional — CT) Criar uma validação de usuário temporária no campo de entrega do item do pedido (`C6_ENTREG`) que recuse 14/06/2027 e importar `TST22` (15/03/2027 com 950 e 14/06/2027 com 1.040). Depois, retirar a validação e Reprocessar. | Primeiro: Erro com o texto da inclusão recusada; o item 02 do PV-A continua com 980 (a alteração foi desfeita); sem histórico novo. Depois: Integrado; item 02 de 980 para 950 e "Pedido `<PV-S>` gerado em 01/01 com 1 item(ns)". | TEST-046 | |
| B9-04 | Importar `M11_ALT` (as 120 entregas do PV-G com 1.000). Enquanto o console mostra "processando ID `<id>`" desse arquivo, Reprocessar um arquivo com Erro (ex.: `M07`). Se o processamento terminar antes, repetir com o `M11` (volta para 1.040). | "O processamento automático dos arquivos está em execução. Tente novamente em alguns minutos."; se o processamento passar do intervalo do agendamento, o console mostra "[processaPedidosMGR] `<data/hora>` rotina já está em execução - Empresa 01 / Filial 01". No fim, o arquivo Integrado e as 120 entregas do PV-G alteradas. | TEST-015 | |

### Bloco 10 — Recepção pela MGRNET (Etapa 1)

Responsáveis: EDI, TI e CT. Antes de começar: PRE-11 autorizada pela Evog; PAR-02 a PAR-04 preenchidos; arquivo da GM disponível na MGRNET (o EDI confere no portal).

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B10-01 | Executar a Etapa 1 uma vez: SmartClient com o programa inicial `U_JBUSCAARQUIVOSMGR` (sem parâmetros, roda em 01/01) ou ativando o agendamento do SCH-03. | No console: "[buscaArquivosMGR] `<data/hora>` ambiente preparado - Empresa 01 / Filial 01", o início, para cada arquivo "GUI `<gui>` (`<arquivo>`, `<n>` bytes) gravado na ZZ0 com ID `<id>`" e "fim - listados: N, baixados: N, gravados: N, confirmados: N, com erro: 0". No monitor: arquivos Pendentes com GUI, Remetente e Assunto da MGRNET. | TEST-020 | |
| B10-02 | Executar a Etapa 1 de novo. | "nenhum arquivo disponível na MGRNET" (ou só os arquivos que chegaram depois): os arquivos do B10-01 não voltam. | TEST-014, TEST-020 | |
| B10-03 | Aguardar o ciclo da Etapa 2. | Cada arquivo processado conforme o conteúdo (Integrado, Erro ou Desconsiderado). EDI e COM conferem os pedidos gerados ou alterados com a programação da GM. | TEST-020 | |
| B10-04 | Limpar o `GK_MGRVER` e executar a Etapa 1. Depois, devolver `Client.3566.1`. | No console: "parâmetros GK_MGRUSR, GK_MGRPSW ou GK_MGRVER não preenchidos. Execução encerrada."; nada gravado. | — | |
| B10-05 | Mudar o `GK_MGRURL` para um endereço inexistente (ex.: `https://api.mgrnet.invalid`) e executar a Etapa 1. Depois, devolver `https://api.mgrnet.com.br`. | No console: "falha no GetFileInfo: ..." depois das tentativas do `GK_MGRTENT`; nada gravado na ZZ0. | — | |
| B10-06 | TI (quem conhece a senha): procurar o texto da senha no `console.log`, nos arquivos de `\mgr\logs\` e no campo Resultado da ZZ0 (consulta no banco). | 0 ocorrências. Não registrar a busca, com a senha, em evidência ou chamado. | TEST-016 | |
| B10-07 | (Opcional — CT) Testes com um servidor simulado da MGRNET, apontando o `GK_MGRURL` para ele: falha no GetFile, falha na gravação e GUI já existente. | Conforme o TEST-011 ao TEST-013. | TEST-011 a TEST-013 | |

> Arquivo real baixado em homologação que precise gerar pedido na produção: copiar o texto de Visualizar > Conteúdo para um `.txt` (ANSI, com as quebras de linha) e importá-lo na produção pelo Importar arquivo, depois da implantação (PROD-12).

### Bloco 11 — Agendamentos definitivos e ponta a ponta

Responsáveis: TI e EDI.

| ID | Ação | Resultado esperado | Ref. | OK |
|---|---|---|---|---|
| B11-01 | Excluir o agendamento da Etapa 2 e incluí-lo de novo a cada 15 minutos (no job: `RefreshRate=900`). | Execuções a cada 15 minutos no console. | — | |
| B11-02 | Ativar o agendamento da Etapa 1 a cada 15 minutos. | Execuções a cada 15 minutos, com início e fim no console. | — | |
| B11-03 | Acompanhar dois ciclos de cada etapa. | Sem erro no console; "rotina já está em execução" só quando um ciclo dura mais que o intervalo. | TEST-015 | |
| B11-04 | Ponta a ponta: com um arquivo novo da GM na MGRNET, aguardar os agendamentos, sem ação manual. | Arquivo recebido pela Etapa 1 (Pendente) e processado pela Etapa 2 (Integrado), com o pedido gerado ou alterado; quando houver alteração, Responsável "Processamento via EDI" no histórico. | TEST-020 | |

### Encerramento e aceite

| ID | Item | OK |
|---|---|---|
| ENC-01 | Todos os passos com OK, ou NOK com decisão registrada no Apêndice C. | |
| ENC-02 | Evidências organizadas por ID de passo e entregues à Evog. | |
| ENC-03 | Arquivos que ficam com Erro ou Desconsiderado de propósito registrados como esperados (ex.: B3-01, B3-03 a B3-06, B6-08). | |
| ENC-04 | Limpeza opcional dos pedidos de teste da homologação, por decisão da Evog. | |

| Área | Nome | Data | Assinatura |
|---|---|---|---|
| EDI | | | |
| PCP | | | |
| Fiscal | | | |
| Comercial | | | |
| TI | | | |
| Consultoria (implantação) | | | |

## 12. Implantação em produção

| ID | Atividade | Resp. | OK |
|---|---|---|---|
| PROD-01 | Backup do banco e do RPO de produção; janela exclusiva para o compatibilizador. | TI | |
| PROD-02 | Aplicar o mesmo pacote compilado e validado em homologação (FON-03), observando a PRE-07 para os pontos de entrada. | CT | |
| PROD-03 | Executar o `U_UPDMGR01` nas empresas 01 e 02 e conferir o log (DIC-01 a DIC-04), antes de preencher os parâmetros. | CT | |
| PROD-04 | Parâmetros da seção 7 com os valores de produção: credenciais preenchidas pelo responsável da PRE-05, `GK_MGROPER` por empresa/filial e `MV_ALTPED`; acesso ao Configurador restrito. | CT, TI | |
| PROD-05 | Cadastros de todos os clientes EDI e itens, conforme a seção 14 da documentação funcional: Cod.Cli EDI e Emp/Fil Prod na empresa 01; em cada empresa/filial produtora, cliente ativo com condição de pagamento e tabela de preço, amarração Produto x Cliente para todos os itens, preços e regras de TES Inteligente. | COM, FIS | |
| PROD-06 | Menus da seção 9 para os grupos do EDI e do PCP. | TI | |
| PROD-07 | Agendamentos da seção 10 a cada 15 minutos: primeiro a Etapa 2, depois a Etapa 1. | TI | |
| PROD-08 | Não importar na produção os arquivos da massa de teste. | EDI | |
| PROD-09 | Acompanhar as 3 primeiras execuções de cada etapa no console e os primeiros arquivos reais no monitor, conferindo os pedidos com o EDI. | CT, EDI | |
| PROD-10 | No fim do primeiro dia, repetir na produção a busca da senha do B10-06. | TI | |
| PROD-11 | PCP orientado a conferir todo dia o filtro Informação ao PCP e a marcar cada informação como tratada depois de seguir a ação (seção 7 da documentação funcional). | CF, PCP | |
| PROD-12 | Arquivos da GM baixados em homologação que devam gerar pedido na produção: importar pelo monitor (nota do Bloco 10). | EDI | |

## Apêndice A — Massa de teste

Todos os arquivos derivam de `Docs/GM PEM.txt` (DELFOR, 5 linhas de 562 posições) e `Docs/GM PED.txt` (DELJIT, 1 linha de 632 posições). Para criar cada arquivo, copiar a linha-base e trocar só as posições da tabela abaixo, mantendo o tamanho da linha (no mínimo 334 posições), a quebra de linha CRLF e a codificação ANSI. Guardar fora do repositório (PRE-09).

| Campo | Posições | Tamanho | Conteúdo |
|---|---|---|---|
| 5 — tipo de release | 021 | 1 | 1 = DELFOR, 2 = DELJIT, 3 = Atraso |
| 11 — pedido do cliente | 076 a 087 | 12 | alinhado à esquerda, completado com espaços |
| 24 — item do cliente | 224 a 253 | 30 | alinhado à esquerda, completado com espaços |
| 27 — data de entrega | 285 a 292 | 8 | AAAAMMDD |
| 29 — quantidade | 295 a 311 | 17 | 13 inteiros e 4 decimais, sem vírgula |

Quantidades no campo 29:

| Quantidade | Campo 29 | Quantidade | Campo 29 |
|---|---|---|---|
| 0 | `00000000000000000` | 950 | `00000000009500000` |
| 300 | `00000000003000000` | 980 | `00000000009800000` |
| 400 | `00000000004000000` | 1.000 | `00000000010000000` |
| 500 | `00000000005000000` | 1.040 | `00000000010400000` |
| 800 | `00000000008000000` | 1.100 | `00000000011000000` |
| 900 | `00000000009000000` | 1.200 | `00000000012000000` |

Linhas-base: **L-PEM** = linha 1 do `GM PEM.txt` (tipo 1, pedido `4D5V0020`, item `26306724`, entrega 20261207, 1.040); **L-PED** = a linha do `GM PED.txt` (tipo 2, pedido vazio, item `26306724`, entrega 20261211, quantidade 0). Na tabela, só o que muda em relação à base.

| Arquivo | Conteúdo | Bloco |
|---|---|---|
| `M01` | Cópia do `GM PEM.txt`, sem alteração | B1, B3 |
| `M02` | `GM PEM.txt` com a linha 2 = 980 e a linha 3 = 1.100, mais uma linha 6 = cópia da linha 5 com entrega 20270607 | B1, B6 |
| `M03` | L-PED × 2: entregas 20261210 e 20261217, com 1.040 | B2, B4 |
| `M04` | L-PED × 2: pedido `PEDTESTE01`, entrega 20270111, 1.040; pedido `PEDTESTE02`, entrega 20270118, 1.040 | B2 |
| `M05` | L-PED × 2: entrega 20270315 com 900; entrega 20270125 com 1.040 | B2 |
| `M06` | `M03` com o campo 5 = 3 nas duas linhas | B3 |
| `M07` | As 100 primeiras posições da L-PEM | B3 |
| `M08` | L-PEM com o campo 5 = 9 | B3 |
| `M09` | L-PEM com entrega 20271340 | B3 |
| `M10` | Cópia do `GM PED.txt`, sem alteração | B3 |
| `M11` | L-PEM × 120: pedido `PED120`, uma entrega por dia de 20270801 a 20271128, com 1.040 | B3, B9 |
| `M11_ALT` | `M11` com 1.000 em todas as linhas | B9 |
| `M12` | L-PEM × 2: pedido `PEDERRO01`, entrega 20270201; pedido `PEDERRO02`, item `99999999`, entrega 20270208; 1.040 | B4 |
| `M13` | L-PEM × 2: entregas 20270301 e 20270308, com 1.040 | B5 |
| `M14` | L-PEM × 2: entregas 20270322 e 20270329, com 1.040 | B5 |
| `M15` | `M14` com a linha 1 = 980 | B5 |
| `OP_A_1000`, `OP_A_800`, `OP_A_900` | L-PEM: entrega 20270705 com 1.000, 800 e 900 | B6 |
| `OP_B_1000`, `OP_B_800`, `OP_B_1200` | L-PEM: entrega 20270712 com 1.000, 800 e 1.200 | B6 |
| `OP_C_1000`, `OP_C_800` | L-PEM: entrega 20270719 com 1.000 e 800 | B6 |
| `OP_2GRUPOS` | L-PEM × 2: pedido `GRUPO01`, entrega 20270705, 500; pedido `GRUPO02`, entrega 20270712, 900 | B6 |
| `FAT_1040`, `FAT_0`, `FAT_980`, `FAT_300`, `FAT_400`, `FAT_1200`, `FAT_1100`, `FAT_1000` | L-PEM: entrega 20270726 com a quantidade do nome | B7 |
| `CAN_BASE` | L-PEM × 3: entregas 20271206, 20271213 e 20271220, com 1.040 | B8 |
| `CAN_0` | `CAN_BASE` com a linha 2 = 0 | B8 |
| `CAN_0_ALT` | `CAN_0` com a linha 3 = 1.100 | B8 |
| `CAN_0_SEMSA7` | L-PEM × 2: item `99999999`, entrega 20271206, 1.040; entrega 20271213 com 0 | B8 |
| `TST21` | Linha 3 do `GM PEM.txt` (entrega 20270405) com 1.000 | B9 |
| `TST22` | L-PEM × 2: entrega 20270315 com 950; entrega 20270614 com 1.040 (opcional) | B9 |

Equivalência com os arquivos citados no plano técnico: `M02` = "GM PEM - teste alteracao", `M03` = "GM PED - teste 2 datas", `M04` = "GM PED - teste 2 pedidos", `M06` = "GM PED - teste atraso", `M11` = "GM PEM - teste 120 linhas", `CAN_0` e `CAN_0_ALT` = "GM PEM - teste cancelamento" e "...cancelamento e alteracao", com as datas próprias deste roteiro.

## Apêndice B — Registro da execução

| Rótulo | Passo | Número real (pedido, OP ou ID do arquivo) | Observação |
|---|---|---|---|
| Pacote compilado | FON-03 | | |
| Cliente GM (código/loja) | CAD-01 | | |
| P1 / P2 | CAD-02, CAD-03 | | |
| PV-A | B1-02 | | |
| PV-B | B1-05 | | |
| PV-MAN | B2-01 | | |
| PV-C | B2-02 | | |
| PV-D / PV-E | B2-03 | | |
| PV-F | B2-04 | | |
| PV-G | B3-08 | | |
| PV-H | B4-10 | | |
| PV-I | B4-13 | | |
| PV-J (01/02) | B5-01 | | |
| PV-K (02/01) | B5-02 | | |
| PV-L | B6-01 | | |
| PV-M | B6-09 | | |
| PV-N | B6-16 | | |
| PV-O | B7-01 | | |
| PV-P | B7-09 | | |
| PV-COP (opcional) | B7-10 | | |
| PV-Q | B8-01 | | |
| PV-R | B8-13 | | |
| PV-S (opcional) | B9-03 | | |
| OP1 a OP6 | B6 | | |
| OP7 | B8-09 | | |
| IDs dos arquivos importados | todos | | anotar nome e ID a cada importação |

## Apêndice C — Ocorrências

| Nº | Passo | Descrição | Evidência | Responsável | Situação |
|---|---|---|---|---|---|
| | | | | | |

## Controle de versões

| Versão | Data | Descrição |
|---|---|---|
| 1.0 | 23/12/2026 | Versão inicial: implantação (fontes, dicionário, parâmetros, cadastros, menus e agendamentos), roteiro de validação em 12 blocos (0 a 11) e passos para a produção. |

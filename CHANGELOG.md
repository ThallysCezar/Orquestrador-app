# Histórico de versões

Formato: o que muda para quem usa. Datas só onde o histórico do código as confirma (o repositório do código começa em 24/10/2026;
as versões 0.1 a 0.3 são anteriores a ele).

## 0.13.0 (28/11/2026)
- **A estante agora fica embaixo do músico.** Cada músico vira uma coluna (o círculo, o nome e a estante logo abaixo), e a banda inteira
  cabe na tela: com o Maestro e 5 agentes, todos ficam numa fileira só, em arco.
- **Estante mini mais enxuta.** Mostra o estado como uma dinâmica de partitura (f trabalhando, p ocioso, *tacet* parado, a fermata
  quando ele espera você), há quanto tempo está assim e as 3 últimas linhas do terminal. Um clique abre a estante grande, com o terminal de
  verdade. Quando o agente espera você, a estante fica amarela com o botão "Ver e responder".
- **Aumentar sem atropelar.** A estante grande abre embaixo do músico e cresce para os dois lados; os vizinhos só se afastam, a banda não
  muda de forma.
- **Modo "Tocando" no botão Pedestal** (Nenhum, Maestro, Tocando, Todos): o Maestro fica sempre com a estante, e os outros só aparecem com
  a deles enquanto estão trabalhando, esperando você ou com erro (e por mais 15 segundos depois de parar, para dar tempo de ler o fim).
  Quem está parado fica só com o músico; passe o mouse no estado dele para ver o que fez por último, e clique para fixar a estante à vista
  (o alfinete na estante e o botão direito também fixam ou soltam).
- **Setas mais discretas.** As linhas entre os músicos ficaram retas, finas e apagadas, passando por baixo das estantes.
- **"Ajustar à tela" não corta mais as estantes.**
- Não conferido: Claude Code, Antigravity e OpenCode rodando de verdade no modo "Tocando" (conferido com um terminal comum).

## 0.12.0 (28/11/2026)
- **Pedestal: o terminal ao vivo no canvas.** Cada músico pode ter uma estante de partitura ao lado, com o terminal do agente rodando ao
  vivo, para acompanhar o que cada um faz (e intervir: dá para clicar, rolar e digitar ali) sem abrir o painel. A estante mostra o nome e o
  estado, e tem botões para copiar o texto do terminal, abrir no painel do músico e guardar o pedestal. Dá para aumentar pelo canto.
- **Botão "Pedestal" na barra da banda:** Nenhum, Maestro (só o do Maestro) ou Todos, para o andar inteiro; em "Todos", agentes novos já
  chegam com o deles. Para um músico só, use o botão direito nele: "Abrir terminal no pedestal" ou "Guardar o pedestal".
- Com pedestais abertos pelo botão da barra, a forma da banda se rearruma para as estantes não cobrirem os vizinhos.
- Cada agente tem um terminal só: enquanto o painel do músico estiver aberto, o terminal fica no painel e o pedestal avisa; ao fechar o
  painel, ele volta para a estante.
- O estado embaixo do nome de cada músico agora aparece numa pílula.
- Não conferido: Claude Code, Antigravity e OpenCode rodando dentro do pedestal (a estante tem cerca de 60 colunas; se ficar apertado,
  aumente pelo canto). Conferido com terminais comuns no app de desenvolvimento.

## 0.11.0 (28/11/2026)
- **O canvas virou a banda.** Cada agente é um músico (a arte nova, com 22 instrumentos; o Maestro é o regente) e o canvas mostra só os
  músicos e as setas de mensagem. Clique num músico para abrir o painel dele: à esquerda o **kit** (a CLI, a partitura .md com o papel do
  agente e a estante de pastas, onde um clique troca entre escrita e consulta) e à direita o terminal.
- **Formas da banda.** No topo do canvas escolha Orquestra, Círculo, Pódio ou Livre; os músicos se arrumam em volta do Maestro, por naipe.
  Ao criar o Maestro você já escolhe a forma, e agentes novos entram nela.
- **O kit anda com o agente.** Excluir, copiar e colar ou mudar o agente de andar leva junto a partitura e as pastas que só ele usa.
- **Setas retas entre músicos.** As setas automáticas agora vão em linha reta de um círculo ao outro, sem os degraus de antes, e não passam
  por cima do nome. Setas que você ajustou à mão continuam como estão.
- **Links do terminal clicáveis.** Um clique num link abre no navegador, inclusive o link de login que o Antigravity quebra em várias linhas.
- **Antigravity no Linux guarda o login.** Antes o agente pedia para entrar toda vez, porque não alcançava o chaveiro do sistema; agora o
  login fica salvo e o navegador abre sozinho.
- Barra de cima mais enxuta: a pílula mostra "N agentes" e só os números que não são zero.
- Não conferido: o login do Antigravity num Linux de verdade (não havia Antigravity para Linux no teste) e a banda com agentes rodando no
  app instalado (conferida no modo web e no app de desenvolvimento).

## 0.10.7 (27/11/2026)
- **OpenCode usa as suas configurações e os seus logins.** Antes cada agente OpenCode abria "zerado", sem os provedores da sua
  configuração e sem os logins (era preciso conectar, por exemplo, a DeepSeek em cada agente). Agora cada agente recebe a sua configuração
  global (`~/.config/opencode`), e na versão 2.x os logins são copiados do seu OpenCode ao abrir o terminal. O servidor do Orquestra, as
  permissões e os plugins continuam sendo os do app. Chaves que existem só em variáveis de ambiente ainda não passam para o agente.
- **Agentes do Maestro em círculo.** Os agentes que o Maestro pede (`request_agent`) agora nascem ao redor dele, em vez de numa fila que
  crescia para a direita sem fim.
- **Lista de agentes.** Clique na pílula "N agentes" na barra de cima (ou Ctrl+Shift+A) para abrir uma lista recolhível com todos os
  agentes, de todos os andares, com o estado de cada um e quem espera você. Clicar num agente leva até ele no canvas. A lista fica fechada
  por padrão: o canvas continua sendo o principal. (Antes essa pílula abria o Git & Worktrees, que segue no botão ao lado.)
- **Agente em círculo.** Um terminal pode ser recolhido num círculo com um músico (violino, piano, trompete, harpa e outros; o Maestro é o
  regente). O anel mostra o estado: gira enquanto trabalha e pisca em amarelo quando espera você. O terminal continua rodando e volta com
  dois cliques. Recolha pelo clique direito, pelo painel "Editar terminal" (onde se escolhe o músico) ou pela lista de agentes ("Recolher o
  andar em círculos"). O regente balança a batuta quando despacha uma tarefa.
- Não conferido: o OpenCode com a conta DeepSeek real (testado com uma chave falsa) e o modo em círculo com agentes rodando no app instalado
  (a tela foi conferida no modo web).

## 0.10.6 (14/11/2026)
- **O Maestro pode pedir agentes novos.** Quando falta alguém para o trabalho, o Maestro usa a ferramenta `request_agent`: ela **não cria
  nada**, só aparece um cartão "Novo agente" em "Aguardando por mim", com a CLI, as pastas e o briefing. Ao clicar em **Criar agente**, o app cria
  o terminal, a nota de briefing e as setas e abre o terminal; **Rejeitar** avisa o Maestro. As pastas só podem ser as que o próprio Maestro
  enxerga (e nunca com mais escrita do que ele tem), no máximo 12 agentes por workspace e 5 pedidos esperando. Nem "Aprovar todas" nem
  "Permissões Totais" aprovam esse pedido.
- Vale para Maestros abertos depois da atualização. O pedido não é gravado em disco: se o app fechar antes da sua decisão, o Maestro pede de novo.
- Não conferido com um Maestro de verdade numa CLI (a tela foi conferida no modo web).

## 0.10.5 (06/11/2026)
- **Shift+Enter dá nova linha nos terminais.** Antes ele enviava a mensagem (o terminal do app não distinguia Shift+Enter de Enter). Agora
  você escreve várias linhas, com listas e exemplos, e envia só com Enter. Conferido no Claude Code, no OpenCode e no Antigravity (`agy`).
- **Colar imagem no terminal.** Com uma imagem na área de transferência (um print, por exemplo), Ctrl+V grava um PNG na pasta do workspace
  (`.orquestra/colados`, guarda as 30 mais recentes) e coloca o caminho no prompt. O Claude Code e o OpenCode mostram como anexo; o `agy` lê o
  arquivo pelo caminho.
- **Setas animadas.** Enquanto um agente trabalha, pontos correm pela seta que o liga ao outro bloco, no sentido do fluxo (a tarefa indo,
  ou o agente escrevendo/lendo a pasta). Somem com "reduzir movimento" ligado no sistema.
- **Maestro para projetos grandes** (o texto já vinha na 0.10.4): só vale para Maestros abertos depois da atualização.
- Não conferido: o Linux com as CLIs reais (só com um terminal de teste); a leitura da imagem pelo Claude Code e pelo OpenCode depois de enviar.

## 0.10.4 (05/11/2026)
- **Maestro para projetos grandes.** O protocolo do Maestro ganhou um modo em que o plano e o andamento ficam em arquivos (`plano/00-visao.md`,
  uma `plano/NN-etapa.md` por etapa e `plano/estado.md`), e não só na conversa. Cada etapa é despachada citando apenas o caminho do arquivo, e o
  Maestro mantém o `estado.md` em dia (inclusive as suas preferências). Assim dá para usar **Começar do zero** no Maestro quando o contexto
  enche: ele lê o `estado.md` e continua de onde parou, sem reenviar uma conversa enorme a cada prompt.
- Vale para Maestros que forem abertos depois da atualização (o arquivo de instruções é regravado na partida). Não conferido com um Maestro real.

## 0.10.3 (05/11/2026)
- **OpenCode avisa quando pede permissão.** Se o pedido de permissão não chegasse à fila "Aguardando por mim" (um amigo no Linux viu o OpenCode
  travar esperando, sem nenhum aviso), o app agora reconhece o diálogo no terminal e mostra o cartão "esperando você" com o comando e a notificação.
  Se o pedido já chegou à fila, não aparece cartão repetido.
- **OpenCode: sem "aba nova" a cada tarefa.** Com "conversa nova por tarefa" ligada, o app deixa de fechar e reabrir o OpenCode: ele limpa a conversa
  na mesma janela do terminal (`/clear`).
- **Permissões Totais por terminal.** Além da opção do workspace, cada terminal tem a sua (ao criar o agente e no painel do bloco). Ela vale mais que
  a do workspace. No Antigravity e no OpenCode vale ao abrir o terminal; ao ligar a opção do workspace, o app oferece reiniciar os terminais abertos.
- **"Conversa nova por tarefa" vem desligada por padrão.** Os agentes ficam abertos entre as tarefas (o contexto cresce); dá para ligar nas
  Configurações do workspace.
- **Erro de atualização mais claro.** Quando a verificação da assinatura do instalador falha, a mensagem diz se foi o PowerShell que travou ou se o
  certificado não confere, e mostra um detalhe técnico. O erro real também fica gravado em `updater.log` (pasta de dados do Orquestra).
- Não conferido: o aviso do OpenCode e o `/clear` num Linux de verdade (o texto do diálogo foi conferido no OpenCode 2.2.5 do Windows).

## 0.10.2 (04/11/2026)
- **Linux: dá para adicionar pastas.** O bloco de pasta e as pastas permitidas do workspace só aceitavam caminho do Windows (`C:\...`), e no
  Linux um caminho como `/home/voce/projeto` dava "Use um caminho completo". Agora os dois formatos valem, e os exemplos mostram o formato
  do seu sistema.
- **Linux: a janela mostra o ícone do Orquestra** na barra de tarefas, no lugar do ícone genérico.
- Não conferido numa máquina Linux com o app instalado.

## 0.10.1 (01/11/2026)
- **Ver quem é o Maestro de longe:** o bloco do Maestro tem uma batuta antes do nome e a borda roxa. Ao clicar no bloco, o painel mostra a
  etiqueta **Maestro**.
- **Trocar o Maestro com um clique:** clique com o botão direito em qualquer agente (ou abra o painel do bloco) e escolha **Tornar Maestro**.
  Continua havendo um só Maestro por workspace: o anterior volta a ser um agente comum. Um terminal comum não pode ser o Maestro. Se o novo ou
  o antigo estiver rodando, o app oferece reiniciar os dois para o papel novo valer (a conversa continua).
- Não conferido no app instalado: o reinício dos dois terminais com agentes rodando de verdade.

## 0.10.0 (31/10/2026)
- **Ver resultado do Maestro:** quando o Maestro devolve a resposta, o botão **Ver resultado** (no cartão "Esperando você" e no bloco dele) abre o
  resultado final da rodada: o que os agentes acionados deixaram nas pastas, desde o seu pedido. HTML, Markdown e PDF abrem com pré-visualização;
  código mostra as diferenças (ou o conteúdo, quando o arquivo é novo). Cada arquivo aparece uma vez, no estado final, com quem o fez. Os arquivos
  internos do app (instruções e configuração dos agentes) ficam de fora. Fechar o app esquece a rodada.
- **"O que mudou" também mostra código:** no painel de um agente, clicar num arquivo de código mostra as diferenças do turno.
- **Agentes nesta máquina:** uma tela mostra quais CLIs (Claude Code, Antigravity, OpenCode) estão instaladas e a versão de cada uma. As que não estão
  instaladas aparecem indisponíveis ao criar um agente, com o comando de instalação.
- **Mapa de conexões:** um resumo de quem fala com quem em cada andar e de quem o Maestro enxerga. Clicar num agente leva até ele.
- **O Maestro explica quem não vê:** quando um agente fica fora do alcance (sem seta, outro andar, terminal comum), o Maestro diz o motivo.
- **Avisos do Antigravity (agy):** o pedido de confirmação de comando no terminal gera um aviso e um cartão com o comando, mesmo depois de uma pausa
  longa. O botão **Aceitar (Enter)** do cartão confirma a opção padrão sem abrir o terminal (no agy, isso é "Yes, run command").
- Não conferido no app instalado: a rodada completa do "Ver resultado" com agentes de verdade (testado com git real e no navegador).

## 0.9.7 (31/10/2026)
- **Funciona com o OpenCode 2.x:** quem atualizou o OpenCode para a versão 2 via `@opencode/cli` (comando `opencode --version` mostra `v2.x`) via o erro
  `ECONNREFUSED` no servidor MCP "orquestra" ou "`-m` não é reconhecido" ao iniciar o agente pelo bloco do Orquestra. Os dois estão corrigidos:
  cada terminal OpenCode 2.x agora roda com um servidor próprio (a 2.x compartilhava um serviço em segundo plano que guardava a porta e o token da
  primeira execução) e o modelo escolhido no bloco passa a valer. A versão 1.x segue como antes.
- **Permissões do OpenCode 2.x na fila:** os pedidos de `Bash`, edição e web, e também o acesso a pastas fora da do agente, aparecem em "Aguardando
  por mim", e o aviso de "trabalhando" e "ocioso" do terminal funciona.
- Fora desta versão: os logins de provedores com chave (só os modelos gratuitos `opencode/*` foram testados na 2.x; para os outros, use `opencode auth login`
  dentro do terminal do agente) e o Ollama local na 2.x.

## 0.9.6 (31/10/2026)
- **Fluxos em JSON, para copiar, colar e pedir a uma IA:** um pedaço do canvas (blocos e setas) vira um texto JSON que você pode colar em outro
  workspace ou entregar a uma IA para criar, corrigir ou melhorar um fluxo. Na paleta de comandos (`Ctrl+K`): **Copiar seleção como fluxo (JSON)**,
  **Colar fluxo (JSON)** e **Copiar guia do formato de fluxo para IA** (a explicação do formato, com exemplo). O menu de clique direito do canvas
  vazio também tem **Colar fluxo** e **Copiar guia**.
- **Colar é seguro:** o texto colado é tratado como não confiável. Caminhos de pasta não vêm junto (você escolhe a pasta de cada bloco depois), mensagens
  entre agentes nunca são aprovadas sozinhas por um JSON colado, e só pode haver um Maestro. Se o JSON tiver erro, o app mostra o que corrigir e o botão
  **Copiar erros** já monta o pedido para você devolver à IA.
- O guia do formato também está em `docs/formato-de-fluxo.md` no código do app.
- Ainda não conferido com uma IA de verdade gerando um fluxo no app instalado.

## 0.9.5 (31/10/2026)
- **O X da aba fecha a aba de verdade:** antes ele só trocava de aba. Agora a aba sai da barra, o workspace continua na lista do menu
  **Orquestra** e os agentes dele seguem rodando. Abrir o workspace de novo pelo menu traz a aba de volta. A última aba aberta não tem X.

## 0.9.4 (30/10/2026)
As versões 0.9.2 e 0.9.3 não foram publicadas; esta reúne tudo o que mudou desde a 0.9.1.
- **Aviso "Esperando você":** quando um agente termina a vez com uma pergunta em texto (por exemplo, o Maestro perguntando "Você aprova este
  plano?"), aparece um cartão na fila **Aguardando por mim**, com as últimas linhas do terminal, notificação do sistema e número no ícone.
  **Abrir terminal** leva ao agente; **Dispensar** tira o aviso. Ele some sozinho quando você responde ou o agente volta a trabalhar.
  O texto do cartão vem da tela do terminal, então também funciona com TUIs de tela cheia como o OpenCode.
- **Item novo na fila avisa dentro do app:** se a fila estava recolhida ela reabre e pisca, e aparece um aviso rápido. Antes só tocava a
  notificação do Windows, e só com o app em segundo plano.
- **O que mudou, por agente:** botão "O que mudou" no cartão para ver os arquivos alterados pelo agente, com prévia de HTML, Markdown e PDF
  (somente leitura, em um protocolo isolado).
- **Copiar e colar entre workspaces:** Ctrl+C num workspace e Ctrl+V em outro agora funciona, e as setas entre os blocos copiados vão junto.
- **Menu da aba (clique direito):** "Excluir workspace…" e "Duplicar…" não faziam nada porque o menu fechava antes do clique. Corrigido.
- **Abas no lugar:** clicar numa aba não a joga mais para o começo nem embaralha as outras.
- **Seta ajustada à mão fica onde você soltou:** ao arrastar a ponta de uma seta para outro lado do bloco, ela não volta mais para o lado antigo.
- **Terminais sempre vivos:** todo terminal em execução continua atualizando em qualquer zoom do canvas.
- Ainda não conferido com o `agy` e o `claude` reais: o painel "O que mudou" e o aviso dentro do app com a janela em foco.

## 0.9.1 (27/10/2026)
- **Réguas de alinhamento melhores:** ao arrastar um bloco, ou vários selecionados de uma vez, o conjunto encaixa nos outros pela borda
  (inclusive lado a lado) e pelo meio, e todas as réguas que coincidem aparecem juntas. O meio de uma zona não atrai, as bordas dela sim.
- **Setas que contornam os blocos:** a seta automática que passaria por cima de um bloco agora dá a volta por ele, com uma folga.
- **Seta ajustada por você é sua:** mover um bloco não apaga mais os pontos que você ajustou na seta. Só o **Organizar** os descarta.
- **Permissões Totais também no Antigravity:** com a opção ligada no workspace, o `agy` inicia com `--dangerously-skip-permissions`
  (por sessão; nenhuma configuração do Antigravity é alterada). Ainda não conferido numa execução real com login.

## 0.9.0 (27/10/2026)
- **Ctrl+Z e Ctrl+Shift+Z (ou Ctrl+Y) funcionam em tudo:** criar, mover, apagar, ligar, redimensionar e desenhar podem ser desfeitos e
  refeitos (até 100 passos). Um arrasto conta como um passo só. O zoom, a posição da tela e as configurações do workspace não entram
  nisso, então desfazer nunca liga nem desliga uma permissão. Desfazer a exclusão de um agente devolve o bloco, mas o worktree dele
  já tinha sido descartado (ele ganha um novo ao iniciar).
- **Desenhos editáveis:** clique num desenho para selecioná-lo; arraste para mover (Shift trava num eixo); use as alças para
  redimensionar (Shift no canto mantém a proporção); linhas e setas têm as duas pontas editáveis. **Delete** apaga, e a caixa de
  seleção do canvas também pega desenhos.
- **Linha reta de verdade:** ao desenhar ou ajustar uma linha ou seta, perto da horizontal ou da vertical ela encaixa sozinha (sem a
  mão ir para o lado); com **Shift** o ângulo trava em passos de 15 graus. Shift em retângulo, losango e círculo faz quadrado e círculo perfeitos.
- **Seleção por caixa mais precisa:** só entra o que está **inteiro** dentro da caixa. Encostar a ponta num terminal não seleciona mais a zona dele.
- **Editor de notas:** sair com alterações (pelo X, por Esc ou clicando fora) pergunta **Salvar, Descartar ou Continuar editando**. Sem
  alterações, fecha direto.

## 0.8.4 (26/10/2026)
- **"Criar Terminal" espera os modelos carregarem:** a lista de modelos do Antigravity e do OpenCode vem da própria CLI e pode demorar
  alguns segundos. Nesse tempo o botão ficava ativo e, ao clicar, o terminal era criado sem modelo e dava problema. Agora o botão fica
  desativado ("Carregando modelos…") até a lista chegar. Vale também para os outros formulários com escolha de modelo.
- A lista de modelos ficou mais rápida: abrir o seletor de novo reaproveita a lista já lida e atualiza em segundo plano, em vez de esperar tudo de novo.

## 0.8.3 (26/10/2026)
- **Antigravity (`agy`) antigo volta a abrir o terminal:** com versões mais antigas do `agy`, o terminal abria só com a lista de opções dele
  e encerrava ("flags provided but not defined: -effort"). Agora o app confere quais opções a CLI instalada aceita e só envia o esforço de
  raciocínio se ela tiver essa opção. Quando ela não tem, o terminal mostra um aviso e segue sem ele. Para usar o esforço, atualize a CLI (`agy update`).

## 0.8.2 (26/10/2026)
- **Linux: o AppImage voltou a abrir.** Os AppImages das versões 0.6.0 a 0.8.1 saíram sem um componente necessário e fechavam na
  abertura com o erro "Cannot find module 'electron-updater'". Quem baixou o Linux dessas versões deve baixar esta. O Windows não foi afetado.
- **Setas:** arrastar um trecho de uma seta passa a funcionar também quando o mouse sai de cima dela; um clique na seta só a seleciona,
  e o menu fica no botão direito. O destaque da ferramenta ativa na barra de ferramentas ficou igual ao da barra de andares.

## 0.8.1 (26/10/2026)
- **Setas sem diagonais:** ao mover um bloco, as setas ligadas a ele voltam ao caminho automático (antes, os pontos de desvio que você tinha
  posto ficavam no lugar antigo e a seta virava uma diagonal esquisita). Setas já salvas com pontos antigos também passam a ser desenhadas
  só com linhas retas.
- **Menu de andares reformulado:** cada andar aparece numa lista com o número, o andar atual marcado, ações de subir, descer, renomear e
  excluir agrupadas, e o botão "+ Novo andar" no fim. Funciona nos temas claro e escuro (o botão "+ Novo andar" estava difícil de ler no tema claro).

## 0.8.0 (26/10/2026)
- **Pasta em formato de cartão:** cada pasta do canvas agora mostra o tipo (repositório Git, documentos ou Maestro), a subpasta de saída,
  o **caminho real no disco** (com botões para copiar e abrir a pasta), os agentes ligados a ela com a permissão de cada um (`rw` ou `ro`)
  e quantos arquivos foram alterados. Clicar nas alterações abre o explorador de Git e Worktrees.
- O terminal de cada agente mostra, no rodapé, a pasta ou as pastas ligadas a ele (ou "sem pasta").
- O cartão acompanha o tema claro e o escuro. Workspaces antigos continuam funcionando: o cartão ajusta a própria altura, e o "Organizar" já conta com ele.

## 0.6.3 (26/10/2026)
- **Editor de notas dividindo a tela:** o editor lateral deixou de cobrir o canvas e agora empurra o canvas para o lado, para você
  ver os dois ao mesmo tempo.
- **Quebra de linha automática** no editor, com botão *Wrap* e atalho `Alt+Z`; os números de linha acompanham as linhas quebradas.

## 0.7.1 (26/10/2026)
- **Controles de andar no canto inferior esquerdo:** o seletor de andar (com o número), o botão "+ Andar", a vista empilhada, o mapa
  e o ajuste à tela agora ficam juntos numa barra no canto inferior esquerdo, no mesmo estilo da barra de ferramentas. A pílula do andar
  saiu da barra superior.
- Em janelas estreitas (abaixo de uns 1180 px) a barra de andares sobe para ficar acima da barra de ferramentas, sem cobrir os botões
  Terminal e Nota.
- Tema claro: o número do andar atual e os selos amarelos ficaram legíveis.

## 0.7.0 (26/10/2026)
- **Ícones novos:** todos os emojis da interface foram trocados por um único conjunto de ícones, no mesmo estilo e com a mesma
  aparência no Windows e no Linux. As bolinhas de status (ligados, ociosos, parados) agora são desenhadas pelo app.
- **Tema claro corrigido:** o comando que você aprova na fila estava quase invisível, e os botões Aprovar e Permitir, a barra superior,
  os selos e vários menus também. Agora todos os textos têm contraste legível nos dois temas.
- **Nome do agente visível no tema claro** (antes ficava escuro sobre o bloco escuro do terminal).
- **Editor de notas:** a barra de status inferior ficou legível (o texto azul sobre azul sumia nos dois temas).
- Tamanhos de letra e cantos arredondados padronizados em toda a interface (diferenças pequenas, de até 2 px).

## 0.6.2 (26/10/2026)
- **Ícone novo:** uma batuta ligando dois terminais, com formas mais grossas para continuar legível em tamanhos pequenos.
- A verificação automática de atualizações agora acontece cerca de 3 segundos depois de abrir o app (antes, 20 s).

## 0.6.1 (26/10/2026)
- Versão de teste do ciclo de atualização automática: não traz mudança de funcionalidade. Quem está na 0.6.0 deve receber o aviso
  de versão nova e conseguir atualizar por dentro do app.

## 0.6.0 (26/10/2026)
- **Atualização automática:** o app verifica as Releases deste repositório ao abrir e a cada poucas horas, e avisa quando há versão nova
  (**Baixar e instalar**, **Ver novidades**, **Depois**). Nada é baixado nem instalado sem a sua confirmação; o app confere a
  integridade (SHA-512) e a assinatura do instalador. Dá para desligar em *Configurações do app*, e há "Verificar atualizações" na paleta (`Ctrl+K`).
  Versões anteriores à 0.6.0 não se atualizam sozinhas: instale esta uma vez à mão.
- Paleta de comandos (`Ctrl+K`), modo foco no agente e visão espacial dos andares.
- Visualizador de diff do worktree de cada agente e merge de um clique, com confirmação.
- Novo ícone do app.
- Correção: criar o primeiro workspace podia deixar a tela em branco (ordem dos hooks do React).

## 0.5.1 (26/10/2026)
- **Editor lateral de notas** em Markdown (código, prévia ou dividido; `Ctrl+S` salva). Avisa quando a nota está ligada a um
  arquivo `.md`, porque nesse caso o agente lê o arquivo, não o texto do editor.
- Barra de espaço volta a ativar botões e links focados.

## 0.5.0 (26/10/2026)
- Setas ortogonais com vértices arrastáveis, âncora automática ou manual em cada ponta e estilo de seta por workspace.
- Linhas-guia e encaixe ao mover e redimensionar; camadas (trazer para frente / enviar para trás).
- Menu de contexto do canvas (copiar, colar, duplicar) e **modelos de canvas** prontos.
- Explorador de Git e Worktrees.
- Correções da revisão: "Organizar" descarta vértices manuais antigos e `Ctrl+Z` restaura a seta inteira; modelos criam setas
  com aprovação (`ask`); copiar um Maestro não cria um segundo; a cópia de uma nota não herda o arquivo.

## 0.4.x (24 a 26/10/2026)
- **0.4.3 — "Organizar" reescrito:** cada nota fica à esquerda do seu agente e cada pasta logo abaixo; usa o tamanho real dos
  blocos; escolhe os lados das setas; `Ctrl+Z` desfaz por 20 s.
- **0.4.2 / 0.4.1:** endurecimento do desenho das setas depois de um relato de setas que sumiam (causa ainda não reproduzida).
- **0.4.0 — Permissões Totais** (opcional, com confirmação) e "aprovar tudo" na fila (sem as mensagens seguradas por limite).

## 0.3.x (24/10/2026)
- Interface nova: barra superior em seções, modais novos, cores de nota, terminal que inicia ao criar, texto inline.
- Revisão: só modelos que existem aparecem nos seletores; o terminal comum (`shell`) deixou de ser tratado como agente.

## 0.2.x
- Controle de contexto: conversa nova por tarefa, limite de tamanho de mensagem, selo no terminal, `/compact`.
- Seletor (dropdown) de modelos reais de cada CLI; permissões do OpenCode na fila; fluxo misto das três CLIs.
- Abas e painel ao lado; instalador assinado; versão Linux; modelos de workspace; reprodução do histórico; tema claro.

## 0.1.0
- Primeira versão instalável: canvas, terminais reais, broker de mensagens via MCP, fila "Aguardando por mim", worktrees.

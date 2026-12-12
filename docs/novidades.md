# Novidades

## 3.9.8.32 — 11/12/2026 {#v3-9-8-32}

**Os ícones da extensão vão para a barra de ícones do SEI.** O selo sai do alto da árvore, que fica livre. As ações
viram ícones ao lado dos do SEI: **Etapa**, **Gerar documento**, **Verificar antes de enviar** e **Preencher próxima
peça** no SEI CFC; **Etapa**, **Analisar**, **Pendências** e **Gerar documento** no SEI CFC Gelic.

- Passe o mouse no ícone **Etapa** para ver a etapa e, no SEI CFC, quantas peças obrigatórias estão prontas.
- O clique no ícone **Etapa** abre o painel com o próximo passo, o roteiro da instrução, os motivos da etapa, os
  documentos reconhecidos, o PCA e a IA. Esc ou um clique fora fecham.
- O **✓** ou o **✗** do vínculo com o PCA fica no canto do ícone **Etapa**.
- Depois de uma atualização, um ponto laranja no ícone **Etapa** avisa das novidades.

## 3.9.8.31 — 11/12/2026 {#v3-9-8-31}

Base atualizada para o **SEI Pro 3.9.8** (atualização automática). Nas extensões do CFC, nada muda além da base.

O que chega do SEI Pro:

**SEI Pro 3.9.8**

- **Melhorado — abrir um processo ou o editor ficou mais leve para o SEI.** Antes, o SEI Pro carregava cada processo uma segunda vez, escondido, para ler os dados dele (de 7 a 9 cargas a cada abertura do processo e outras tantas a cada abertura do editor). Agora os dados vêm da própria tela e do que o SEI Pro já guardou, sem essa carga escondida. Isso reduz a espera, as falhas intermitentes e o risco de o órgão bloquear o SEI Pro por excesso de acessos.
- **Melhorado — no editor, os campos dinâmicos, a citação de documentos e os Personalizados usam os dados da árvore do processo de onde o editor foi aberto.** Quando a lista de documentos do processo não estiver toda à vista (pastas fechadas na árvore), o editor avisa e oferece o botão *Carregar todos*, que lê as pastas só quando você clica. Os Personalizados passam a gravar só o campo alterado e não apagam mais as outras marcações das Observações.
- **Melhorado — envio de documentos externos refeito.** Arrastar arquivos para a árvore, o item *Enviar Documento Externo* do menu da árvore e o botão do Controle de Processos abrem uma janela nova de envio. No Controle, o envio para vários processos lista os processos e pede confirmação antes de começar, e cada processo é aberto pelo link da própria linha.
- **Melhorado — Controle de Processos sem a carga escondida:** as marcas da lista (especificação, nomes, urgência, processo trancado), a barra de ações (abrir em nova aba, prazo, tipo, não visualizado, reabertura programada e atalhos) e o contador da aba continuam, agora pelo que está na tela. A lista de acompanhamentos especiais fica guardada e só é lida de novo no botão *Atualizar acompanhamentos*. A Grade do Controle passa a ser o caminho para agrupar, filtrar e montar o quadro: a lista nativa volta a ser a do SEI, com só os realces leves, e a opção de agrupar a lista nativa sai.
- **Melhorado — na Pesquisa do SEI, retirar a paginação vira o botão *Carregar todas as páginas*, por clique.** A rolagem infinita continua (equivale a clicar em *Próxima*) e respeita a opção de desligar as consultas automáticas. Visualização rápida e baixar documentos da Pesquisa continuam.
- **Melhorado — o que o SEI Pro faz em todas as telas do SEI foi refeito:** ordenar e filtrar tabelas, copiar e baixar, Shift para marcar um intervalo de caixas (também no Controle de Processos), caixas de seleção com busca, troca de unidade pela barra, cor do marcador do usuário, itens e ordem do menu do SEI e barra de comandos fixa. Os valores padrão ao iniciar um processo, que antes só funcionavam no SEI 3, passam a valer também no SEI 4 e 5.
- **Melhorado — a barra da visualização do documento foi refeita:** nova aba, baixar em HTML ou DOCX, Exportar para o Google Docs, código de integridade (hash, com comparação com um arquivo do seu computador), vídeo, zoom de imagem, linha numerada e certidão de sigilo. Os links da barra abrem a aba certa também no SEI 5.
- **Removido — Atividades, Projetos (versão antiga), Prescrições e o login pelo Google**, que dependiam de um servidor que não está mais em uso. Saem também das Configurações. A Política de Privacidade foi atualizada (versão 3.8).
- **Removido — campos dinâmicos de formulário, as opções do SEI Pro dentro da tela Configurações do SEI (use a página de opções da extensão) e o atalho *Incluir Documento* na barra do SEI 3.**
- **Novo — SEI Pro nas telas do usuário externo**: o Estilo Avançado e o preenchimento automático da senha passam a valer também no login e na assinatura do usuário externo.
- **Corrigido — o botão de marca de minuta no editor do SEI 4.1** às vezes não achava o editor e não fazia nada.
- **Corrigido — no Firefox, o Agente de IA não abria pelo item do menu do SEI nem pelo botão da barra do documento.** Agora ele abre numa aba ao lado da do SEI.
- **Corrigido — no SEI 3, voltam a funcionar as Ações em Lote (excluir, assinar e dar ciência), os Documentos em Lote com um processo novo por linha, o aviso de atribuição e o endereço amigável do processo.** A Grade do Controle passa a ocupar a largura toda, o Documento de abertura do processo é reconhecido na árvore e os botões do editor voltam a ter imagem.
- **Corrigido — "Marcar como não visualizado" no Controle de Processos voltou a funcionar.** Em vez de devolver o processo à sua unidade, o SEI Pro dava erro e, no SEI 3, podia enviá-lo para outra unidade de nome parecido. Agora, como na versão anterior, o processo volta para a sua unidade e aparece em vermelho, sem sair dela.
- **Corrigido — no SEI 3, o menu do SEI deixava de abrir ("smartmenus is not a function")** quando o SEI Pro trocava o jQuery da página, na extensão e, principalmente, no Módulo SEI Pro. Os complementos do jQuery do SEI agora passam para o jQuery novo no momento da troca.
- **Corrigido — no SEI 3, com o Estilo Avançado no tema escuro, textos ficavam pretos sobre fundo escuro**, e redimensionar a árvore do processo no layout clássico não funcionava.
- **Corrigido — Ações em Lote e Agente de IA exigiam hipótese legal no nível de acesso Restrito mesmo nos SEIs em que o órgão não a exige.**
- **Corrigido — o item *Pesquisar Link Permanente* do menu do SEI** só abria com o pacote Processos em Lote ativo.
- **Corrigido — a certidão não era criada quando as opções do SEI Pro nunca tinham sido salvas** (instalação nova), e a árvore não recarregava sozinha depois de criar a certidão ou outro documento pelo SEI Pro.

**SEI Pro 3.9.7**

- **Novo — com o Estilo Avançado ligado, a tela de login do SEI ganha o mesmo visual**: a cor escolhida para a barra desce como uma faixa no alto da tela e o acesso fica num cartão no centro, com campos, botão e link no visual do SEI Pro, no modo claro ou escuro. Vale no SEI 3, 4 e 5. No modo escuro, a logo do órgão fica sobre um fundo claro para continuar legível. Com o Estilo Avançado desligado, o login fica como o SEI o entrega.
- **Novo — o Módulo SEI Pro passa a funcionar também no SEI 3** (testado no SEI 3.1.7, com PHP 5.6). Antes ele ficava desligado abaixo do SEI 4.0. O Agente de IA pelo servidor do órgão continua exigindo o SEI 5.
- **Corrigido — com o Módulo SEI Pro, a inicialização do SEI Pro parava no meio no Controle de Processos** ("Cannot set properties of undefined") nos SEIs com jQuery antigo, como o SEI 3 e o SEI 4.0: ao trazer a sua versão do jQuery, o SEI Pro deixava para trás a ordenação das tabelas, que tinha sido carregada antes.
- **Corrigido — a mini barra de formatação do editor mostrava o estilo antigo depois de um desfazer** feito com ela aberta. Agora o estilo e os botões da barra acompanham o documento.
- **Corrigido — no SEI 3, as tabelas do Controle de Processos passam a ordenar e filtrar sempre.** Antes, em parte dos carregamentos, a ordenação não entrava, porque a biblioteca de ordenação era carregada antes de o jQuery terminar de subir.
- **Corrigido — o editor de imagem deixa de buscar traduções nos servidores do fornecedor da biblioteca (Scaleflex)** e passa a usar a versão oficial dela. A seta do menu de recorte, que aparecia como caracteres estranhos, voltou ao normal.
- **Melhorado — bibliotecas de terceiros trocadas pelos arquivos oficiais das respectivas versões**, como exige a loja de extensões do Firefox. Nada muda no uso.

**SEI Pro 3.9.6**

- **Novo — Módulo SEI Pro: o SEI Pro instalado no servidor do SEI, para todos os usuários do órgão, sem extensão no navegador.** A equipe de TI instala o módulo no SEI (4.0 ou mais recente), e as telas do SEI passam a chegar com o SEI Pro desta mesma versão, em qualquer navegador. No SEI 5, o órgão pode ainda ligar o Agente de IA pelo serviço de IA contratado por ele, com a chave guardada no servidor e não no navegador de cada um. Onde o módulo está instalado, a extensão percebe e se recolhe, para nada aparecer em dobro. Algumas funções que dependem da extensão, como as rotinas agendadas do Agente, ficam de fora: veja as limitações. A instalação, a configuração e a documentação técnica para os administradores do SEI estão no repositório do módulo.
- **Novo — ícones novos para os botões do SEI Pro na barra do editor do SEI 5**, no mesmo traço e no mesmo tamanho dos ícones nativos do editor. Valem sempre no SEI 5, com ou sem o Estilo Avançado, que só ajusta a cor e o traço ao conjunto escolhido. No SEI 4 os botões continuam com os ícones de antes. O botão "Ver o texto como folha de papel", que aparecia como um quadrado preto, ganhou ícone próprio. Desenhos de @willmedina87.
- **Novo — mini barra de formatação ao selecionar texto no editor** (SEI 4 e 5, desligada de fábrica). Com a opção ligada nas Configurações, ao selecionar um trecho aparece uma barra com estilo do parágrafo, recuo, listas, negrito, itálico, sublinhado, alinhamento, cor de fundo e cor do texto. Ela não aparece nas partes somente leitura do documento (como o Cabeçalho). Contribuição de @willmedina87.
- **Novo — estilos mais usados no topo da lista de estilos do editor** (desligado de fábrica). Com a opção ligada, os estilos que você mais usa aparecem primeiro, e os demais seguem na ordem do catálogo do órgão. A contagem fica só no seu navegador. Contribuição de @willmedina87.
- **Novo — Exportar para o Google Docs** na visualização do documento (desligado de fábrica). Com a opção ligada, um botão copia o documento para a área de transferência e abre um documento novo no Google Docs, onde é só colar. Por segurança, o botão não aparece em documento ou processo sigiloso, e em documento restrito pede confirmação antes de copiar. Veja a Política de Privacidade. Contribuição de @willmedina87.
- **Melhorado — o Baixar documento (DOCX) ficou mais fiel ao documento do SEI**: tabelas com bordas, larguras, células mescladas e sombreamento; a numeração automática do SEI (itens, parágrafos numerados, incisos e alíneas) passa a sair no Word; e o arquivo deixa de levar o código de estilos da página. Contribuição de @willmedina87.
- **Novo — reordenar os processos dentro da mesma coluna no Quadro da Grade do Controle**, arrastando o cartão para cima ou para baixo. A ordem fica guardada só neste computador e o "Restaurar ordem" volta ao normal. Contribuição de @willmedina87.
- **Corrigido — ao remover a marca d'água de minuta, sobrava no documento o código que desenhava a marca.** Agora ele sai junto. Contribuição de @willmedina87.
- **Corrigido — mensagens de erro no console do navegador, sem efeito no uso**: ao excluir um processo da lista de um bloco, quando a conexão com a janela do Agente se encerrava e ao baixar o documento em DOCX. Correção de @willmedina87.
- **Novo — Documento de abertura do processo**, como o *Termo de Abertura de Processo Eletrônico* (desligado de fábrica). Nas Configurações, seção *Árvore e Visualização de Documentos*, informe o nº SEI de um documento do tipo que você quer e clique em *Identificar tipo* (o mesmo vale para os tipos de processo, pelo número de um processo). Ao abrir um processo **recém-criado**, o SEI Pro **oferece** criar o documento, com um clique (em todos os tipos de processo ou só nos escolhidos). Há também um **botão na barra do processo**, ao lado do *Incluir Documento*, que o cria num processo já existente e o põe em primeiro na árvore. Nada é enviado ao SEI antes do seu clique. Contribuição do IPPLAM (Maringá/PR), veja os Créditos.
- **Novo — Bloquear células da tabela contra edição** (SEI 5). Botão direito numa célula ou em várias selecionadas: *Bloquear célula* e *Desbloquear célula*. A célula bloqueada não aceita digitação, colagem nem formatação de texto, nem a exclusão da linha ou da coluna em que está. Serve para modelos e formulários e para proteger dados já conferidos. É uma proteção contra engano, não uma trava de segurança. A marca é gravada na célula como `contenteditable="false"`. No SEI 5 ela só é mantida por quem usa o SEI Pro. Contribuição do IPPLAM (Maringá/PR).
- **Novo — lápis de edição na capa do processo** (*SEI Pro Lab*). Especificação, tipo, nível de acesso, assuntos, interessados e observações ganham um lápis ao lado do valor, que abre a mesma janela de edição dos painéis abaixo da árvore. Cada marcador também ganha o seu lápis, e, sem marcador, o lápis abre a janela de adicionar. Os lápis só aparecem com o processo aberto na unidade e sem sigilo. Nenhuma consulta a mais ao SEI.
- **Melhorado — aviso de que o filtro vale só para a página na tela.** No Controle de Processos com a lista paginada, a caixa *Filtrar processos...* alcança só os processos da página atual. Agora, com um filtro ativo, um aviso abaixo dela explica isso e indica a opção Remover paginação de processos e, se estiver ligado, o Novo Controle de Processos. (#91)
- **Corrigido — no SEI 5, os itens do SEI Pro no botão direito do editor não faziam nada** (*Duplicar Tabela*, *Classificar A → Z*, *Bloquear célula*...): o menu fechava ao apertar o botão do mouse, antes de o clique chegar ao item. Correção do IPPLAM (Maringá/PR).
- **Corrigido — Tabela com colunas em % não criava a tabela no SEI 5.0.4** ("setHeadingRowsCount is not a function"): o editor desse SEI é mais antigo, e a linha de cabeçalho agora é gravada do jeito que ele entende. Correção do IPPLAM (Maringá/PR).
- **Corrigido — botões da barra de ações:** no Controle de Processos, *Enviar documentos em processos* e os demais botões de ação em lote sumiam ao tirar o mouse dos processos marcados em **Gerados**. Agora ficam enquanto houver processo marcado. Correção do IPPLAM (Maringá/PR).
- **Corrigido — com o Estilo Avançado, os nomes do menu lateral do SEI 5 eram cortados no meio da palavra** ("Acompanham-ento Especial", "Base de Conheciment-o"). Agora quebram só entre palavras. Correção de @adrianocortezz.
- **Corrigido — no Novo Controle de Processos, processos sigilosos apareciam sem os marcadores e sem o prazo**, que o próprio SEI mostra (ele esconde só a especificação). Agora aparecem. Os marcadores de um processo sigiloso continuam sem edição pela grade e não podem ser arrastados no Quadro, e a etiqueta "sigiloso", que aparecia cortada, virou um cadeado vermelho. Apontamento do grupo SEI Lab.
- **Corrigido — Enviar documentos em processos falhava do 2º processo em diante** com o aviso "Link para incluir documento não encontrado". Na mesma ferramenta, o *Nome na Árvore* saía com `%20` no lugar dos espaços. (#151) (#85)
- **Corrigido — a pesquisa do menu lateral do SEI parava de funcionar** ("collapse is not a function") nos SEIs com jQuery mais antigo: ao trazer a sua versão do jQuery, o SEI Pro deixava para trás complementos da página que a pesquisa usa. (#111)
- **Corrigido — a caixa *Filtrar processos...* voltava vazia depois de trocar de página** em *Processos sem atribuição*, não visualizados, tipo e marcador, embora o filtro continuasse aplicado.
- **Corrigido — a janela de avisos que o SEI mostra depois do login abria duas vezes**, uma sobre a outra.
- **Corrigido — imagens inseridas no editor perdiam definição** com a redução da qualidade das imagens ligada: a imagem era reduzida em várias passadas até o tamanho exibido e podia ficar ilegível, e no SEI 4 as imagens já salvas eram comprimidas de novo a cada edição. Agora cada imagem é recodificada uma única vez, até o dobro da largura exibida (para continuar nítida ao ampliar e imprimir), e só a imagem inserida ou trocada passa pela compressão. (#95)
- **Corrigido — o número do processo sumia do topo da árvore** quando a extensão SEI+Trello estava instalada junto com o SEI Pro. (#137)
- **Corrigido — o arquivo enviado arrastando para a árvore continuava com o nome do arquivo**, e não o do documento, até recarregar a página, nos processos com pastas (SEI 4). Agora o nome é trocado logo depois do envio. (#108)
- **Corrigido — com o Estilo Avançado, a impressão do documento (e o "Salvar como PDF" do navegador) saía com o efeito de folha da tela**: borda arredondada, sombra e margem interna em volta do texto. Agora a folha fica só na tela, e o documento impresso sai como no SEI sem a extensão. Com o tema escuro, a impressão sai em papel branco com as cores originais do documento, e o botão "Ver original" não aparece no papel.

**SEI Pro 3.9.5**

- **Novo — Aviso de processo atribuído** (Chrome e Edge, desligado de fábrica). Nas opções da extensão, seção Controle de Processos, a chave "Avisar quando um processo for atribuído a mim" faz o navegador mostrar uma notificação na área de trabalho quando um processo passa a estar atribuído a você. Com a aba do Controle aberta, mesmo em segundo plano, o SEI Pro atualiza a tela a cada 30 minutos (ou 15 ou 60), de segunda a sexta, numa faixa de horário que você escolhe, de até 10 horas. A notificação mostra o número e o tipo do processo (no sigiloso, só o número), e um clique nela traz a aba do Controle para a frente. A atualização não acontece com o computador ocioso ou bloqueado, para a sessão do SEI expirar normalmente, nem quando há algo em andamento na tela, como um lote, uma janela aberta ou um processo marcado. Com duas abas do Controle, só uma atualiza. Ao ligar a chave, o navegador pede permissão para notificações e para saber se o computador está em uso. Pedido feito no grupo SEI Lab.
- **Melhorado — o painel Bloco Interno da árvore mostra o nome do bloco** (*SEI Pro Lab*, Chrome e Edge; o painel vem desligado). Serve para conferir, antes de concluir um processo, se ele já está guardado num bloco. Ao clicar em **Carregar do histórico**, a leitura para no bloco mais recente e mostra o número e o nome (*148 · CERTIDÕES 2026*), com menos consultas ao SEI do que antes. **Ver todos** lista todos os blocos e **Atualizar** consulta de novo. O painel só consulta o SEI quando você clica.
  - O histórico do SEI usa a mesma frase para bloco interno e bloco de reunião. Por isso, o número que o SEI Pro não encontra na lista de blocos internos aparece à parte, como **não confirmado**: pode ser de reunião, concluído ou estar fora do filtro da lista.
  - A capa do processo mostra os blocos confirmados.
  - Corrigido: a retirada do processo de um bloco fazia sumir a inclusão em outro.
- **Novo — Tabela com colunas em %** (SEI 5). Um botão novo no grupo de tabelas do editor cria ou ajusta a tabela com a largura de cada coluna em porcentagem, para sair igual na tela, na impressão e no "Gerar PDF". Tem posição na página (esquerda, centro ou direita), temas do SEI com zebra pela 1ª coluna, cores e bordas personalizadas, bordas que aparecem no "Gerar PDF", limpeza de tabela colada e texto pelos estilos do órgão. Contribuição do IPPLAM (Maringá/PR), veja os Créditos.
- **Melhorado — o Quadro da Grade do Controle ficou mais completo.** Por marcador, o Quadro some com as colunas vazias (quem quiser arrastar um cartão para um marcador que ninguém tem ainda liga **Colunas vazias** na barra do Quadro), ordena as colunas da maior para a menor e põe o processo só no **último marcador** adicionado, lendo a data de cada marcador no SEI quando há mais de um. As colunas podem ser **reordenadas arrastando o cabeçalho**, **recolhidas** com o botão − / + e a **largura** vai de 200 a 500 px, tudo guardado na visão. Os cartões mostram a especificação e a anotação em destaque, com o **checklist da anotação clicável** (marca e desmarca direto no SEI) e a anotação editável sem entrar no processo. Contribuição de @willmedina87, veja os Créditos.
- **Novo — Prazos nos cartões do Quadro**, tanto no Quadro novo quanto no do legado agrupado por marcadores. O prazo dos processos Gerados clonados no agrupamento por marcadores também passou a ser lido. Contribuição de @willmedina87.
- **Novo — Grade do Controle: botão "CSV completo"**, que baixa o `ListaProcessos_SEIPro` com as mesmas 21 colunas da visão nativa, para quem alimenta painéis com ele. O "Exportar CSV" continua levando as colunas da visão. Os cartões do Quadro passam a mostrar a exclamação de documento novo e os outros marcadores do processo. Contribuição de @willmedina87.
- **Corrigido — o "Enviar ao processo" das Ferramentas de PDF falhava em alguns casos**: com várias abas do SEI abertas passa a usar a última em que você mexeu, e encontra o tipo "Externo" mesmo quando a tela abre filtrada em "Mais usados". Contribuição de @willmedina87.
- **Corrigido — o botão "Exibir Menu do Sistema" do Estilo Avançado não abria o menu recolhido (SEI 4.1 e 5).** O SEI lê o `title` e a largura do menu ao clicar, e o tooltip do Estilo Avançado e a borda do menu recolhido atrapalhavam. Correção de @willmedina87.
- **Corrigido — erro "Extension context invalidated" no console** quando a extensão é recarregada com abas do SEI abertas. Correção de @willmedina87.
- **Novo — Gerar documento com modelo limpo** (SEI 5, desligado de fábrica). Na tela Gerar Documento, com Documento Modelo, o botão "Salvar com modelo limpo" gera o documento sem herdar a formatação do Google Docs e do editor antigo: o texto fica, e os estilos passam a ser os do órgão. Contribuição do IPPLAM (Maringá/PR).
- **Corrigido — no SEI 5.0.5 o editor não achava nenhum estilo do órgão**, porque a lista chega em `infra.estilo` e não na raiz da configuração. As funções que dependem dos estilos voltam a enxergá-los.
- **Corrigido — os botões de tabela do SEI Pro se sobrepunham na barra do editor do SEI 5** quando ela quebrava de linha, e só "Adicionar estilo à tabela" aparecia. Agora eles ficam num grupo próprio, logo depois do "Inserir tabela".
- **Melhorado — o Comparador de Documentos ficou muito mais rápido e não trava mais a tela.** Num documento de teste de cerca de 120 KB (300 parágrafos), a comparação que levava mais de um minuto e meio passou a levar menos de um segundo. O cálculo agora roda em segundo plano, o documento B é lido com uma consulta ao SEI (eram três) e a janela ganhou o visual novo, com busca na lista de documentos. O resultado é o mesmo de antes: o texto retirado em vermelho riscado e o acrescentado em azul sublinhado
- **Melhorado — o "Criar Novo Documento" do comparador cria o documento como restrito quando o processo ou um dos dois documentos comparados é restrito**, com a mesma hipótese legal, para a comparação não ficar mais aberta do que os documentos que ela mostra.
- **Removido — a ferramenta antiga de Projetos que usava o Google Spreadsheets como base de dados.** Ela já estava descontinuada, porque a API do Google que a sustentava foi desativada. Saem também o botão "Conectar Base de Dados" da barra do SEI, a opção "Sincronizar Base de Processos", o botão de salvar formulário na planilha e as páginas de ajuda antigas. Quem tinha chaves de Google guardadas nas configurações não perde nada: elas continuam preservadas, só deixaram de ser usadas
- **Removido — código antigo que servia de reserva para Favoritos, Processos em lote e Documentos em lote.** Os módulos novos já cuidavam dessas funções; o que ficou era só peso. O botão "Processos em lote" do menu e o "Documentos em lote" da barra seguem abrindo os módulos novos
- **Corrigido — notas de rodapé apareciam como "[?]" no SEI 5.** Se o cursor estava fora do corpo do documento (por exemplo, no Cabeçalho), a marca da nota ficava como [?] e o texto do rodapé era descartado. O mesmo acontecia na segunda nota inserida em seguida, porque o editor devolvia o cursor ao Cabeçalho depois de numerar a primeira. Agora a nota é sempre inserida no corpo, o cursor é preservado e as notas são numeradas corretamente.
- **Novo — Estilo Avançado: tom do fundo e conjunto de ícones.** Além do branco e do grafite, dá para escolher gelo, creme ou sépia no modo claro e azul-noite, preto, sépia escuro ou musgo no escuro, ou uma cor livre. Os cartões, as bordas e a letra são calculados a partir do tom para o texto e os links continuarem legíveis, inclusive nas janelas do SEI Pro. Os ícones podem ser os modernos, Duotom, Pastilhas ou os originais do SEI, e o modo escuro deixa de exigir os ícones novos. Arrastar o seletor de cor não trava mais a gravação da configuração. Contribuição de @cainaogg.
- **Novo — Proteção contra abas antigas do SEI** (desligada de fábrica). Depois de entrar de novo no SEI, as abas abertas antes desse login ganham um aviso, para que um link da sessão anterior não derrube o login novo com "Hash inválido". Liga-se nas Configurações, logo abaixo de "Autopreencher senha". Contribuição de @cainaogg.
- **Corrigido — no editor do SEI 5, o texto de documentos longos passava por cima do rodapé** na tela de edição. Contribuição de @cainaogg.
- **Corrigido — no SEI 5.0.6, o que se digitava no campo "Número" sumia embaixo do campo "Nome na Árvore"** ao incluir ou alterar um documento. Contribuição de @cainaogg.
- **Corrigido — no editor do SEI 5 com Cabeçalho somente leitura, não dava para clicar nem digitar no Corpo do Texto**: o cursor ficava preso no Cabeçalho. Contribuição de @cainaogg.
- **Corrigido — alguns botões do SEI Pro na barra do editor do SEI 5 apareciam vazios, sem ícone.** Contribuição de @cainaogg.
- **Corrigido — com o computador no modo escuro, campos do SEI (como "Unidades", no Enviar Processo) ficavam com letra branca sobre fundo claro.** Contribuição de @cainaogg.
- **Corrigido — com "Autopreencher senha" ligado, o campo de senha do login e da assinatura aparecia com letra enorme.** Contribuição de @cainaogg.
- **Melhorado — Estilo Avançado: a barra do editor do SEI 5 fica em cartões por grupo**, como no SEI 4, com os ícones do SEI Pro do mesmo tamanho dos nativos. As seções do documento ficam numa única folha de papel, que escurece junto com o tema escuro (antes ficava branca, com o texto branco por cima). O editor aberto acompanha o interruptor do Estilo Avançado.
- **Corrigido — no editor do SEI 5, o menu do botão direito do SEI Pro fechava antes do clique**, e nenhum item funcionava com o mouse. "Classificar" passou a gravar a nova ordem no documento, e "Duplicar Tabela" não põe mais a cópia dentro de uma célula.
- **Corrigido — no modo escuro do editor, alguns trechos ficavam com texto branco sobre fundo claro**: citação de legislação, parágrafo bloqueado, marca de sigilo e caixas de alerta. "Copiar formatação" também deixou de levar a cor do tema escuro para o documento.
- **Melhorado — as funções do SEI Pro no editor foram reescritas**, com várias correções pequenas:
  - numa seção somente leitura, a função avisa em vez de dizer que deu certo;
  - "Adicionar link de legislação" avisa quando o serviço está fora do ar;
  - os links que funcionam como botão respondem a Enter e Espaço;
  - o QR Code só fecha a janela depois de inserido;
  - no SEI 5, sumário e referência interna não disputam mais a mesma âncora;
  - o estilo de tabela não se acumula a cada aplicação.
- **Corrigido — Ações em lote mostrava "A aba do SEI não respondeu a tempo (árvore)"** em processos grandes num servidor lento. A leitura da árvore passou a ter até 2 minutos.
- **Novo — Base de Conhecimento em pastas** (*SEI Pro Lab*, desligada de fábrica). A lista da Base de Conhecimento ganha uma árvore de pastas e subpastas ao lado, a coluna "Pasta" com filtro, busca, arrastar e soltar e o "Nova" que já cria o item dentro da pasta selecionada. A organização é da unidade e fica num Texto Padrão, como em Projetos e Demandas; os itens continuam sendo criados e editados nas telas do SEI. Contribuição de Kauã Amado (@kwamado), da equipe do SINST-INMETRO, veja os Créditos.

**SEI Pro 3.9.4**

- **Corrigido — a caixa de controle de processos não lia o tipo e a especificação no SEI 4.0.x**, e mostrava tudo em "Sem tipo" na Grade do Controle. O SEI 4.0 não traz esses dados no formato que o SEI 4.1 e o 5 usam, só no texto de ajuda do número do processo. Correção de @laestacheski, a partir de um relato no SEI do IFPR.
- **Corrigido — o seletor de arquivo da Sincronização não abria** nos Monitorados, nos Projetos e nas Demandas, com o erro "Third party iframes are not allowed to show a file picker". Agora, quando isso acontece, o SEI Pro abre uma janela própria para escolher o arquivo.
- **Corrigido — o envio de documento externo, por arrastar na árvore ou pelo "Enviar ao processo" das Ferramentas de PDF, podia escolher sozinho um tipo de documento errado** quando o nome dele só continha a palavra "anexo" (por exemplo, "DFI - Controle de Anexo"). Agora só um tipo chamado exatamente "Anexo" é escolhido sem perguntar.
- **Corrigido (Estilo Avançado antigo) — a lupa e o X de "Documentos do processo" na janela de e-mail iam para o topo da página**, ao lado do campo "Para", em vez de ficarem ao lado da lista de documentos.
- **Corrigido — o domínio `.rio` (SEI Rio) não era reconhecido pela extensão**, e o Chrome nem oferecia a opção de permitir o SEI Pro nesse domínio.

**SEI Pro 3.9.3**

- **Novo — o Agente de IA enxerga as figuras dos documentos** (*SEI Pro Lab*). Até aqui, o agente só sabia que havia um gráfico porque lia a legenda. Agora gráficos, mapas, tabelas em imagem e fotos, tanto de PDFs quanto de documentos do editor do SEI, aparecem marcados no texto que ele lê. Logotipos, brasões e cabeçalhos repetidos ficam de fora. Quando a resposta depende de uma figura, o agente pede para vê-la, e **nada é enviado sem a sua permissão**: o painel mostra a miniatura e oferece **Enviar esta imagem**, **Enviar as imagens desta conversa** ou **Não enviar**.
  - A imagem segue para o serviço de IA como está, porque a anonimização trata só texto. Por isso a pergunta vem com a miniatura.
  - A imagem vai numa chamada à parte, sem acesso a nenhuma ferramenta do agente. A descrição que volta passa pela mesma verificação de integridade do texto dos documentos.
  - Documento **sigiloso** nunca envia imagem. Em documento **restrito**, a pergunta é feita a cada imagem. **Rotinas** e o **agente auxiliar** não enviam imagens.
  - É preciso um modelo que aceite imagem; o modelo auxiliar basta. Sem ele, o agente avisa e responde só com o texto.
- **Novo — conversas salvas mostram o modelo e o gasto na moeda do painel.** A lista de conversas salvas do agente passou a mostrar qual modelo de IA foi usado em cada conversa. O custo aparece em reais ou em dólares, como no topo do painel.
- **Corrigido — o gasto da conversa não somava o agente auxiliar.** Quando o agente delegava uma leitura ao auxiliar, o custo dele sumia do total ou era contado duas vezes. O resumo automático das conversas longas também não entrava. Agora o total soma tudo.
- **Corrigido — o agente ainda mascarava coordenadas como telefone.** Num quadro de coordenadas, como "7470277.6260" ou "692182.0730", os números decimais com ponto eram confundidos com telefone ou título de eleitor, e o agente recebia "[TELEFONE_29]" no lugar dos valores. Números decimais assim não são mais lidos como dado pessoal. Telefones continuam mascarados, inclusive os escritos com ponto, como "(61) 3411.4000". O Tarjar, nas Ferramentas de PDF, ganhou a mesma correção.

**SEI Pro 3.9.2**

**Corrigido — o Agente de IA mascarava números de tabela como telefone** (*SEI Pro Lab*). Numa tabela com percentuais e volumes (por exemplo, "9,5% · 19.000 · 28.500"), os números de células vizinhas eram lidos juntos e confundidos com um celular, e o agente recebia "[TELEFONE_11]" no lugar dos valores. Percentuais, vírgulas e números com separador de milhar não se juntam mais. A mesma correção fechou uma falha no sentido oposto: **telefones listados em sequência, separados por vírgula, não eram mascarados** e chegavam ao modelo de IA como estavam. Agora cada um vira um rótulo. A detecção automática do Tarjar, nas Ferramentas de PDF, usa o mesmo detector e ganhou as duas correções.

**Corrigido — aviso falso de "texto escondido" na verificação de integridade.** Fichas e formulários copiados de páginas da web apareciam como "letra branca sobre fundo branco" (o que estava declarado era o *fundo* branco), e textos colados do navegador apareciam como "caixa de tamanho zero". A verificação agora lê cada propriedade de estilo pelo nome exato e só aponta o que realmente some da tela. Letra branca sobre fundo colorido, como num cabeçalho de tabela, também deixou de ser apontada. Os esconderijos de verdade continuam sendo detectados: letra branca sobre fundo branco, fonte minúscula, texto transparente ou fora da tela.

**SEI Pro 3.9.1**

**Corrigido — pacote da 3.9 recusado pela Chrome Web Store** (*SEI Pro Lab*). A revisão automática da loja encontrou, dentro do leitor de texto de imagens (OCR) usado pelo Agente de IA e pelas Ferramentas de PDF, endereços de download de um servidor externo que a extensão nunca usou, e recusou a 3.9. Esses endereços foram retirados do pacote. **Nada muda no uso**: o OCR continua rodando no seu computador, com os arquivos que já vêm na extensão, e nenhum código é baixado da internet. Esta versão traz tudo o que a 3.9 trouxe.

**SEI Pro 3.9**

**Novo — árvore do processo refeita** (*SEI Pro Lab*, Chrome e Edge). A árvore, a capa do processo e o menu do documento ganharam uma versão nova, mais rápida e que não depende mais da janela oculta que o SEI Pro mantinha aberta por trás da tela.

- **Capa do processo** com faixa de cards (árvore e histórico), **alerta de processo parado** (por padrão, 15 dias sem andamento; a opção *Dias para o alerta de processo parado* aceita 0 para desligar), **copiar resumo** e QR Code próprio. Nos processos com pastas fechadas, a capa **estima** o total de documentos e diz "nas pastas abertas" quando o número é parcial; o botão **Contar tudo** abre as pastas, uma por vez, para a contagem exata.
- **Filtro da árvore:** uma lupa ao lado dos monitorados abre a busca, com os atalhos **Não assinados**, **Externos** e **Cancelados**. O filtro só esconde linhas (nada é alterado no processo), carrega as pastas fechadas com **progresso, parar e tentar de novo**, e fechar a lupa limpa o filtro. Vem **ligado** e pode ser desligado nas Configurações.
- **Menu da árvore agrupado** em *Copiar*, *Abrir* e *Ações*, no lugar do menu rápido antigo, e **Personalizar menu rápido** em tela nova: quatro abas, interruptores, busca, ordem e **restaurar padrão**, aplicada na hora no menu, nos ícones fixos e nos painéis. As suas escolhas anteriores continuam valendo.
- **Gantt do processo** desenhado pelo próprio SEI Pro: janela com progresso e cancelamento da coleta, tempo por unidade, **exportar CSV** e **imprimir**. O histórico lido fica guardado por 30 minutos, então abrir de novo é imediato.
- **Painéis** na mesma escala de tamanhos do SEI, com os títulos iguais ao *Consultar Andamento* nativo. A **anotação** agora é editada **no próprio painel**, num post-it (sem abrir janela): o texto cresce com o conteúdo, tem contador, lista de tarefas com **Enter** e **Alt+setas**, e grava ao sair do campo; se der erro, o texto não se perde.
- **Edição pelos painéis:** *assuntos* e *interessados* podem ser editados direto no painel (os de outra unidade ficam protegidos), e os seletores de atribuição, marcador, grupo, tipo e hipótese legal ganharam **busca** (o marcador aparece com a etiqueta na cor).
- **Aviso de documentos não assinados** ao Enviar Processo a partir da árvore e **título da aba** do processo, sem a janela oculta.
- Os ícones de ação rápida ao lado do documento ficaram **maiores e alinhados** com o texto, e o menu rápido do documento não deixa mais um vão que fazia o mouse cruzar o documento de baixo.

**Novo — abrir em outra aba e copiar o número.** Ao lado do número de cada processo da **grade do Controle**, do **Histórico** (janela e aba lateral) e dos **Monitorados** há agora dois botões: abrir em **nova aba** e **copiar o número** (com confirmação por 1,5 segundo).

**Novo — listas com altura limitada e alça para redimensionar.** A grade do Controle (68% da altura da tela), os Monitorados, as Demandas e as listas dos Projetos passaram a ter **cabeçalho fixo e rolagem interna**, com uma alça no fim para ajustar a altura (arrastando, pelo teclado, ou duplo clique para ajustar ao conteúdo). A altura escolhida é lembrada.

**Também nesta versão**
- **Corrigido — Documentos em Lote:** o número do processo não quebra mais em duas linhas, a tabela da Verificação não muda de altura nem de largura ao verificar de novo, o botão de arquivo ficou no padrão visual, o Resultado cabe sem rolagem lateral, *processo de destino* mostra o processo já criado também nas linhas pendentes (e fica vazio só nas que ficaram de fora), e a prévia não traz mais o rodapé "Criado por…" do modelo.
- **Corrigido — filtro "Processos sem atribuição"** (Controle de Processos): a escolha não se perdia mais quando a tabela ainda estava sendo montada, e escolher o filtro de novo agora funciona.
- **Corrigido — editor do SEI 5:** os botões de fonte não ficam mais dentro do menu *Transformar o texto* (tampavam os vizinhos), dois botões soltos do menu de tabela voltaram à barra, e **Ativar estilo avançado** não faz mais os ícones sumirem.
- **Corrigido — Demandas:** editar uma demanda que já tem processo vinculado voltava a travar ao abrir a janela; agora abre, e qualquer erro ao abrir aparece na tela em vez de passar em silêncio.
- **Corrigido — prescrições:** o selo de prazo voltou a responder ao clique.
- **Ajuste — árvore sem o Atividades:** os nomes (`__`) não dependem mais do módulo de Atividades para aparecer.
- **Ícones novos:** *Hashcode* (folha com cadeado) e *duplicar* (folha com "+"), agora distintos do copiar.
- **Segurança — DOM seguro:** o SEI Pro passou a montar as telas sem inserir HTML cru na página, o que também deixa o pacote do **Firefox** sem código fora do escopo da loja. Nada muda no uso.
- **Política de privacidade 3.6:** a consulta de legislação usa agora um servidor do projeto, no Brasil (Hostinger), com registro mínimo e **sem guardar o IP**.

**SEI Pro 3.8**

**Novo — Documentos em Lote refeito** (*SEI Pro Lab*, Chrome e Edge). A "mala direta" do SEI ganhou uma janela nova, no mesmo estilo dos outros painéis do SEI Pro, com tema claro e escuro, e uma novidade grande: cada documento pode ser gravado **no processo indicado em uma coluna da planilha**, e não só no processo aberto na tela.

- **Processo de destino.** Na etapa *Cruzamento* você escolhe onde criar os documentos: no processo da tela (como antes), em um processo novo por linha (como antes) ou **no processo cujo número está em uma coluna do CSV**. Dá para mandar um documento diferente para cada processo de uma só vez.
- **Verificação antes de gravar.** Nenhum documento é criado antes de o SEI Pro conferir cada processo da planilha, uma vez só: se existe, se está **aberto na sua unidade**, se não é sigiloso e se o tipo do documento pode ser criado ali. A tabela mostra a situação de cada um, com **Abrir em nova aba** (para receber ou reabrir o processo) e **Verificar de novo**.
- **Grave só as linhas válidas.** O botão diz quantas linhas serão gravadas e quantas ficam de fora. Depois de corrigir os processos com problema, **Gravar as que ficaram de fora** cria o que faltou, no mesmo lote.
- **Prévia.** Mostra o documento de cada linha já preenchido, com o nome na árvore e a descrição finais, e **marca** os campos `##...##` que ficariam sem valor. Se o texto do modelo cita o número do processo do modelo e o documento vai para outro processo, avisa: o SEI copia o texto como está, inclusive o "Processo nº ... / Interessado: ...".
- **Uma linha que falha não derruba o lote.** O erro aparece no resultado e a ferramenta segue. Um pedido que o SEI pode ter concluído mesmo sem confirmar aparece como **incerto**: nunca é repetido sozinho, para não criar documento em duplicidade.
- **Retomar de onde parou.** O andamento é guardado a cada documento. Se a janela fechar ou a sessão cair, **Continuar de onde parou** cria só o que falta; **Repetir só as que falharam** refaz apenas o que, com certeza, não foi criado.
- **Nível de acesso e hipótese legal por linha**, em colunas opcionais da planilha (sem a coluna, os documentos saem públicos, como antes).
- **Resultado completo.** Cada linha mostra o processo de destino, o nome, o número SEI e o link do documento. Dá para **copiar** (com links clicáveis), **baixar em CSV** e **gerar links permanentes** dos documentos criados. Quando os documentos foram criados no processo da tela, a árvore é recarregada ao final.
- **Privacidade.** O andamento do lote fica só neste navegador, por até 7 dias após o último uso, e é apagado ao concluir ou descartar; o texto do modelo não é guardado. Cada lote aceita até 2000 linhas e 2 MB de dados.
- **Correção embutida:** travessão, aspas curvas e o símbolo € vindos da planilha eram gravados como "?" nos documentos do SEI 5 (editor novo); agora saem certos.

**Também nesta versão**
- **Novo — Menu Suspenso refeito** (*SEI Pro Lab*): o menu abre **por cima do conteúdo**, sem empurrar a tela, pelo ícone ☰; fecha ao clicar fora ou com **Esc**; respeita a barra de ações fixa e não pisca aberto ao trocar de tela.

**SEI Pro 3.7**

**Novo — Agente de IA: backup em arquivo e anexo de PDF.**

- **Backup em arquivo:** o agente inteiro — conversas, memória, instruções, skills, regras, rotinas, conectores e fluxos — num `.json` numa pasta do OneDrive ou do Google Drive, gravado sozinho a cada mudança, com **Exportar** e **Importar**. Ler o arquivo sempre mescla, nunca apaga. A chave do serviço e os tokens dos conectores só entram se você marcar a opção; conector e rotina que chegam pelo arquivo vêm desligados.
- **Anexar PDF:** o PDF é lido no seu computador, página por página, com OCR nas páginas digitalizadas, e só o texto vai ao serviço de IA. Mostra o andamento, dá para cancelar e avisa quando o OCR pode deixar o computador lento.
- **Serviço compatível e Ollama:** as listas de **Endereço** e **Modelo** voltam a abrir de novo depois de escolhidas (com a opção *Outro* para digitar), e o **403** de um servidor local passa a explicar como liberar `OLLAMA_ORIGINS`, em vez de dizer que a chave foi recusada. Contribuição de Manoel Fernandes (#182).

**Também nesta versão**
- **Corrigido — Estilo Avançado:** os botões do canto (largura total, nova aba, baixar HTML/DOCX) apareciam sobre formulários como *Incluir em Bloco*; agora só aparecem quando a tela mostra um documento.

**SEI Pro 3.6**

**Novo — Ações em Lote refeitas** (*SEI Pro Lab*, Chrome e Edge). O antigo "Iniciar ações em lote" da árvore do processo agora se chama **Ações em Lote** e ganhou uma janela nova, no mesmo estilo dos painéis do SEI Pro, com tema claro e escuro.

- **Mais ações.** Além de dar ciência, excluir, cancelar assinatura, baixar, alterar o nível de acesso, assinar e duplicar, agora dá para **cancelar documento** (com motivo), **incluir em bloco de assinatura** (existente ou novo, criado uma vez só para o lote), **alterar dados** (descrição, observação, interessados e assuntos, com *Acrescentar*, *Remover* ou *Substituir*), **mover para outro processo** e **baixar tudo num ZIP** ou **num PDF único** gerado pelo próprio SEI.
- **Várias ações de uma vez.** Monte uma fila — por exemplo, alterar dados, incluir em bloco e assinar — e cada documento passa pelas etapas em ordem. Se uma etapa falha, as seguintes daquele documento ficam de fora.
- **Seleção inteligente.** Filtros por tipo, unidade, assinatura, nível, origem e período, e os atalhos *Não assinados da minha unidade*, *Assinados por mim* e *Externos*. Cada botão mostra quantos documentos selecionados aceitam a ação.
- **Prévia antes de executar.** Mostra, documento por documento, o que vai mudar (campo a campo) e quem será pulado e por quê. Excluir, cancelar e mover pedem confirmação.
- **Pausar, minimizar e retomar.** O lote é salvo a cada etapa: se a janela fechar ou a sessão cair, dá para continuar de onde parou, sem repetir o que já foi feito. Uma etapa que o SEI não confirmou aparece como **Confira** e nunca é repetida sozinha. Senha errada pausa o lote no primeiro documento, para não bloquear sua conta, e a senha nunca é guardada.
- **Resultado** com situação de cada etapa, **Copiar**, **Baixar CSV** e **Tentar de novo só as falhas**. No fim, a árvore do processo é recarregada.
- **Mudança:** documentos e processos **sigilosos** ficam de fora das Ações em Lote (aparecem na lista como pulados, com o motivo).

**Também nesta versão**
- **Ajuste — nome:** o botão da árvore e o menu rápido passam a dizer **Ações em Lote** em todas as versões do SEI Pro. A configuração do menu rápido que você já tinha salvo continua valendo.

**SEI Pro 3.5**

**Novo — agrupar o Novo Controle de Processos por datas e unidade de envio** (*SEI Pro Lab*, Chrome e Edge). O que o agrupamento do SEI Pro antigo fazia, refeito: Data de autuação, Data de recebimento, Data de envio e Unidade de envio.

- **Avisa antes de consultar.** O SEI não mostra essas datas na lista: para agrupar, o SEI Pro abre o andamento de cada processo. O aviso diz quantos serão consultados e o que fica de fora (não visualizados e sigilosos), e a consulta só começa depois que você confirma.
- **Cache de 24 horas.** Ao recarregar a página, o agrupamento reaparece sem consultar de novo. Uma faixa mostra há quanto tempo foi a consulta e traz o botão **Atualizar**.
- **Com progresso e cancelamento.** Os grupos vão se completando enquanto a consulta corre, e ela para sozinha se a sessão do SEI cair.
- **Sem os iframes ocultos do legado:** a consulta é direta e só de leitura, sem guardar nada na página do SEI.

**SEI Pro 3.4**

**Novo — Pesquisar Link Permanente e Processos em Lote refeitos** (*SEI Pro Lab*, Chrome e Edge), no mesmo estilo dos painéis do SEI Pro, com tema claro e escuro.

**Pesquisar Link Permanente**
- **Status por linha:** cada número aparece como *Encontrado*, *Não encontrado*, *Sem acesso* ou *Erro*, e o botão **Tentar de novo só as que falharam** repete apenas o que falhou.
- **Cole o texto como estiver:** um e-mail, um parágrafo ou uma planilha. O módulo reconhece os números de processo e os números SEI, tira as repetições e mostra o que entendeu antes de pesquisar.
- **Copiar com links:** o número vai com o link por baixo, e cola clicável no Teams, no Outlook e no Word. Continua o **Baixar CSV**.
- **Pesquisa em paralelo:** três de cada vez, com a lista aparecendo conforme chega.

**Processos em Lote**
- **Prévia antes de criar:** mostra repetidas, linhas vazias, texto cortado em 100 caracteres e caracteres trocados (o travessão do Word vira hífen), com **Remover repetidas**. Um nível de acesso que o módulo não reconhece trava a prévia, em vez de criar o processo com outro nível.
- **Colunas da planilha:** especificação, interessado, observação e nível de acesso por linha, com cabeçalho opcional. *(A coluna de interessado é lida, mas ainda não é aplicada.)*
- **Retomar de onde parou:** o lote fica salvo a cada processo. Se a janela fechar ou a sessão cair, ao reabrir dá para **continuar sem recriar** o que já tem número. Se parecer que outra aba do SEI está rodando o mesmo lote, o módulo avisa.
- **Minimizar:** a janela vira uma pastilha de progresso no canto e a tela do SEI fica livre para leitura. Há **Pausar**, **Continuar** e **Cancelar**, e a pausa entre processos se ajusta sozinha quando o SEI fica lento.
- **Sem duplicar processo:** se o SEI não confirmar uma criação (a rede caiu, a resposta veio estranha), o processo aparece como **incerto** e o SEI Pro **não tenta de novo**; confira no Controle de Processos.
- **Resultado:** tabela com número SEI e link, **Copiar com links**, **Baixar CSV**, **Tentar de novo as falhas** e **Gerar links permanentes destes processos** (abre o Pesquisar Link Permanente já preenchido).
- **Modelos salvos:** guarde o tipo, o nível, a hipótese legal, a pausa e as ações depois da criação sob um nome, e aplique de novo quando quiser. Nunca guarda as linhas.
- **Depois de criar:** nos processos criados com número confirmado, **incluir em bloco interno**, **aplicar marcador** e **acompanhar**, cada ação opcional. Repetir é seguro: o que já estava aparece como *já estava*, e uma inclusão que o SEI não confirmou nunca é reenviada ao mesmo bloco.

**Também nesta versão**
- **Corrigido — Pesquisa rápida com o Novo Controle de Processos:** com a grade ligada, digitar na pesquisa rápida não filtrava nada. Agora o termo filtra a grade (sem criar filtro salvo) e aparece na linha de status; sem a grade, tudo funciona como antes.
- **Corrigido — hipótese legal padrão:** a lista agora é lida do SEI quando você abre um processo (no máximo a cada 12 horas), e as Configurações só montam a escolha a partir dela. Antes dependia de um botão dentro do editor de documentos, que saiu. Se estiver vazia, as Configurações pedem para abrir um processo no SEI.
- **Corrigido — Documentos em Lote:** com nível de acesso público, o SEI recusava o documento com *Hipótese Legal não aplicável ao protocolo*, porque a hipótese pré-selecionada pelo tipo ia junto. Agora ela não é enviada nesse caso.
- **Ajuste — convite para avaliar nas lojas:** o texto do convite é sorteado a cada abertura, em vez de um por dia.

## 3.3.0.30 — 16/10/2026 {#v3-3-0-30}

Base atualizada para o **SEI Pro 3.3** (atualização automática). Nas extensões do CFC, nada muda além da base.

O que chega do SEI Pro:

**SEI Pro 3.3**

**Novo — Estilo Avançado refeito do zero** (*SEI Pro Lab*, Chrome e Edge). O visual novo do SEI, no mesmo estilo dos painéis do SEI Pro, com **cor da barra superior à sua escolha** e um **modo escuro feito do jeito certo**. **Vem desligado**: ligue pela chave do canto superior direito do SEI, ou pelo ícone de paleta ao lado dela, que abre a janela **Aparência do SEI**. Onde o novo existe, o estilo anterior fica desativado.

- **Cor da barra superior:** 18 cores prontas (inclusive **Rosa**, Magenta, Índigo, Turquesa, Terracota, Oliva, Cobre e Azul-petróleo) e **cor livre**. A cor ajusta o texto para continuar legível. A janela tem prévia ao vivo e as mesmas opções ficam nas Configurações, na seção **Aparência**, sincronizadas.
- **Claro, Escuro e Automático.** O modo escuro cobre o sistema inteiro (menu, tabelas, formulários, janelas, árvore do processo, painéis do SEI Pro) e, opcionalmente, o **texto dos documentos**, com um botão **Ver original** para conferir antes de assinar.
- **Ligar o Estilo Avançado liga também o Novo Controle de Processos**, e a grade abre na hora se você estiver no Controle de Processos.
- **Barra superior com duas alturas:** mais alta no topo, **compacta ao rolar**, com transição suave. Compacta, o nome do órgão passa para **junto da logo do SEI**, e a barra de ações fixa gruda logo abaixo.
- **Barra de ações:** os ícones nativos do SEI ficam como sempre; os botões do SEI Pro (monitorar, PDF, ação e documentos em lote, comparar, histórico, certidão) ganharam desenho próprio, colorido como os nativos. O **Agente de IA**, o **Estúdio de Fluxo** e o **Monitorados** mantêm o ícone de sempre.
- **Novo botão de Histórico de Processos Visitados** na barra de ações, ao lado do Estúdio de Fluxo (no Controle e dentro do processo).
- **Documento numa caixa só**, em formato de página, com o botão **Largura total** (alterna entre a página estreita e a largura inteira; o navegador lembra), e os botões **Abrir em nova aba**, **Baixar HTML** e **Baixar DOCX** agora com **rótulo** e no mesmo estilo. Ao rolar o documento, ficam só os ícones, à direita.
- **Árvore do processo:** divisor vertical com alça, selo da unidade em pílula alinhado aos ícones de copiar, respiro acima do número do processo, divisores de seção suaves e menu suspenso dos documentos sem quebra de texto.
- **Mais respiro** no campo *Pesquisar no Menu* e entre rótulos e campos dos formulários internos; tooltips próprios nos botões; transições suaves nos botões e estados de hover.
- **Tudo é só visual:** nada é gravado nos documentos e o editor não é adaptado.

**SEI Pro 3.2.4**

- **Corrigido — Agente de IA:** ao enviar um documento a conector em outro computador, o caminho de outro arquivo baixado que aparecesse no mesmo pedido ia sem máscara. Agora só o próprio documento enviado deixa de ser mascarado; o resto do pedido segue mascarado como em qualquer conector.

**SEI Pro 3.2.3**

- **Novo — Agente de IA entrega documentos a conector em outro computador.** Antes, o agente baixava o documento e passava ao conector só o caminho do arquivo, que um servidor em outra máquina não consegue abrir. Agora, quando o conector aceita receber o arquivo, o SEI Pro confere se é o mesmo documento aprovado no download e envia o conteúdo, com o nome aprovado. **Você aprova cada envio**, mesmo com "Sempre permitir", e o cartão mostra o documento, o tamanho e o servidor. Ideia e primeira versão de Tavares (ANTAQ), para o conector do Sistema de Arrendamento.
- **Nome legível no download.** O agente escolhe o nome do arquivo a partir do documento (por exemplo, *Contrato de Cessão de Uso - Porto de Itaqui*), sempre com a extensão original e o número SEI.
- **Corrigido — Demandas:** editar uma demanda que já tinha processo vinculado reabria o diálogo em vez de salvar.
- **Ajuste — Novo Controle de Processos:** os marcadores e o prazo ficam com a mesma altura e alinhados na linha.

## 3.2.2.29 — 13/10/2026 {#v3-2-2-29}

- **Selo, PCA:** a linha do PCA ganha um check à vista. **✓** verde quando o número do processo está vinculado a um item
  do PCA (com o item e a situação), **✗** âmbar quando não está. Antes era um texto pequeno e cinza.
- O site explica melhor onde fica o **Ligar ao PCA…**: no fim do selo aberto, acima da árvore do processo.

## 3.2.2.28 — 13/10/2026 {#v3-2-2-28}

- **SEI CFC, Iniciar processo:** a classificação por assunto agora funciona como a do próprio SEI. Enquanto você digita,
  as opções aparecem logo abaixo do campo. Clique na certa, ou use as setas e Enter. Não há mais o botão **Buscar**.

## 3.2.2.27 — 13/10/2026 {#v3-2-2-27}

- **SEI CFC, Iniciar processo:** o diálogo pede a **classificação por assunto**, que o SEI exige e que alguns tipos de
  processo do CFC não trazem. Busque pelo código ou por uma palavra e escolha na lista. O assunto fica lembrado para o
  tipo de processo.
- Se o SEI recusar a criação do processo, o diálogo mostra a mensagem do próprio SEI.
- Trocar no diálogo uma escolha que veio preenchida (o tipo de processo lembrado, a via trazida do PCA) passa a valer
  na criação. Antes, a escolha preenchida podia continuar valendo.

## 3.2.2.26 — 13/10/2026 {#v3-2-2-26}

- **SEI CFC, Iniciar processo:** a lista de tipos de processo carrega no SEI do CFC, que escolhe o tipo por um
  formulário, e não por link. Os campos do diálogo ficam alinhados.

## 3.2.2.25 — 13/10/2026 {#v3-2-2-25}

- **SEI CFC:** o **Iniciar processo** aparece também com o Controle de Processos na visão detalhada do SEI.

## 3.2.2.24 — 13/10/2026 {#v3-2-2-24}

- **SEI CFC:** o botão **Iniciar processo** passa a ficar ao lado do título "Controle de Processos". Antes, com a grade
  nova do SEI Pro aberta, ele ficava escondido no SEI do CFC.

## 3.2.2.23 — 12/10/2026 {#v3-2-2-23}

- **SEI CFC: Configurar a IA (opcional).** Uma página própria com o OpenRouter e a Anthropic lado a lado, cada um com
  o passo a passo (conta, crédito, limite de gasto, chave e modelo). O que a extensão consegue conferir, ela confere:
  a chave, o modelo e, no OpenRouter, o limite de gasto da chave.
- O selo do SEI CFC ganha a linha **IA (opcional)**, com o serviço, a data do teste e o limite. O **Configurar** dessa
  linha e o das janelas das peças e da verificação abrem a página.

## 3.2.2.22 — 12/10/2026 {#v3-2-2-22}

**Base nova: SEI Pro 3.2.2** (era a 2.9). O que chega do SEI Pro:

- **Novo Controle de Processos:** uma grade no lugar da lista do SEI, com busca com operadores, filtros rápidos,
  agrupamento, quadro (Kanban), edição na linha e ações em lote de qualquer página. A opção vem ligada, mas a grade
  **só abre quando você clica no botão ao lado do título**. Clicar de novo volta à lista, e o navegador lembra a
  escolha.
- **Agente de IA:** conector MCP no próprio computador, download de documento para o conector (cada download com a
  sua aprovação, só documentos e imagens) e botão de copiar a resposta.

Nas extensões do CFC:

- Com a grade nova aberta, o **Iniciar processo** continua no alto do Controle de Processos.
- No **SEI CFC Gelic**, a etapa de cada processo, o **Calcular etapas**, os filtros por etapa e o **Atualizar PCA**
  aparecem na lista do SEI. Com a grade aberta, a barra da Gelic avisa para voltar à lista.
- A partir desta versão, o número da versão segue o do SEI Pro (3.2.2), mais a revisão das extensões do CFC (22).

## 2.9.0.21 — 12/10/2026 {#v2-9-0-21}

- **Verificar antes de enviar, com ou sem IA.** A IA passa a ser opcional:
  - **Verificar sem IA** confere só a presença dos requisitos (peças, assinaturas, datas, números, valores e
    validades), sem juízo sobre o conteúdo, e não custa nada;
  - **Verificar com IA** julga o conteúdo de cada item.

  Os dois modos gravam o checklist, e o documento diz se a verificação usou IA.
- Enquanto o tipo "Checklist de Conformidade" não existe no SEI do CFC, o checklist vai como **Despacho**, e a árvore
  mostra "Despacho de Conformidade". O roteiro reconhece esse título.

## 2.9.0.20 — 12/10/2026 {#v2-9-0-20}

- **SEI CFC: Verificar antes de enviar.** Antes de mandar o processo à Gelic, a unidade confere a instrução pelos mesmos
  critérios do DVI. A janela mostra cada item pendente com o que corrigir. Corrija nos autos e verifique de novo, ou
  justifique o item. Com tudo atendido ou justificado, grave no processo o **Checklist de Conformidade** (não
  assinado). Sem chave de IA, a verificação é parcial: só as checagens que não dependem de IA.

## 2.9.0.19 — 12/10/2026 {#v2-9-0-19}

- Primeira versão preparada para a Chrome Web Store. O código-fonte passa a ser público:
  https://github.com/sei-cfc/sei-cfc.
- Os exemplos que acompanham os modelos de documento passam a usar dados fictícios.

## 2.9.0.18 — 12/10/2026 {#v2-9-0-18}

Primeira versão com este site.

- **Base nova: SEI Pro 2.9.** Chegam o painel lateral com abas, os Processos Monitorados (os antigos Favoritos), o
  Controle de Prazos gravando no prazo do próprio SEI, a pesquisa rápida que filtra a página e o retorno de bloco de
  assinatura.
- **Demandas e Gerenciar Projetos do SEI Pro vêm desligadas** em instalação nova e para quem nunca salvou as
  Configurações do SEI Pro. Para ligar: Configurações do SEI Pro, aba Geral, seção Controle de Processos.
- **SEI CFC Gelic:** "Calcular etapas" e "Atualizar PCA" agem só sobre os processos à vista (filtro de etapa e
  pesquisa rápida).
- **No selo:** o link **Ajuda** leva a este site, e depois de cada atualização aparece **Novidades da versão**.
- Ao instalar, abre a página da extensão neste site, e não mais a do SEI Pro.

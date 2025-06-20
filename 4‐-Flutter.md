# 4.1 - Aplicativo Flutter:

No aplicativo, fizemos duas telas: uma onde aparece qual jogo queremos selecionar e outra apresentando a descrição do jogo.

# Tela Inicial:

Na tela inicial temos uma tela de fundo azul, uma AppBar com: ícone de menu, título: Jogos Inspiração, ícone de usuário, abaixo temos um título: Galeria de Jogos, uma lista de imagens representando os jogos abordados com o nome do jogo embaixo de cada imagem.  

# Tela de Informações:

Na tela de informações dos jogos temos um fundo azul de mesma coloração, uma AppBar com: uma seta de voltar, título: Jogo e ícone de usuário, a seguir tem uma capa do jogo e seu nome centralizado abaixo da capa, depois a descrição dos jogos: Direção/Produção, Empresa/Studio, Gênero, Lançamento, Sinopse, Elenco, Galeria de imagens, Trailer, Site Oficial e Rede Social.

# 4.2 - Widgets utilizados:

 

## Tela Inicial:

Widgets de texto: utilizamos widgets de texto para colocar o título da página e o nome do jogo, Direção/Produção, Empresa/Studio, Gênero, Lançamento, Sinopse, Elenco, Galeria de imagens, Trailer, Site Oficial e Rede Social. Para colocar as informações criamos uma classe (jogos) com todos os atributos necessários para alterar dependendo da imagem escolhida.<br>
Widgets de botão: utilizamos o método OnTap() para, quando clicado, executar um navigator.push quando clicado em uma imagem para encaminhar à página do jogo escolhido.<br>

## Tela Informações:

Widgets de texto: utilizamos widgets de texto para colocar o título da página, nome do jogo,. <br>
Widgets de botão: utilizamos o método OnTap() para, quando clicado, executar um navigator.Pop quando clicado em uma imagem para encaminhar à página anterior.<br>
Widget de scroll: utilizamos o método scroll

## Widgets em comum:
Widgets de imagem: utilizamos imagens por network, não necessitando baixar na aplicação as imagens para representar os jogos e a galeria de imagens.<br>
# 4.3 - código:

Main: Página inicial do flutter irá mandar rodar o arquivo/classe home ao inicializar.<br>

Home: Apresenta as informações da tela inicial.<br>

Jogos: Possui todos os atributos para utilizar na atualização das informações dos jogos.<br>
     
# 4.4 - vídeo:



https://github.com/user-attachments/assets/a17121bd-0d2f-4585-aebe-10639390ec41



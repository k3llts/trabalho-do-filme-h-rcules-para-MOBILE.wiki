# Tela Home

![PaginaMenu](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/Screenshot_4.png)

A Home é a porta de entrada do app. Assim que o usuário abre o aplicativo, ele vê o pôster do filme carregado com um Image.asset, o título exibido num Text (puxado do atributo titulo da classe Filme) e quatro botões ElevatedButton, um pra cada seção do app: Enredo, Elenco, Curiosidades e Dados Técnicos. Cada botão dispara um Navigator.push() levando para a tela correspondente. Não tem lista nem lógica complicada aqui, é só navegação.

# Tela Enredo

![PaginaEnredo](url)

Essa tela mostra a sinopse do filme e a ficha técnica junta. O título "Enredo" fica num Text simples. Logo abaixo, dentro de um SingleChildScrollView (pra caber texto longo sem estourar a tela), tem outro Text com o atributo sinopse da classe Filme. Em seguida uso uma ListView.builder percorrendo o Filme.dadosTecnicos (um mapa ou lista com ano, diretor, duração, gênero) e cada item vira um ListTile. No fim da tela coloco um TextButton que, ao ser tocado, abre o Filme.siteOficial usando o pacote url_launcher
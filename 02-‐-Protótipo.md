# **PAGINAS DO APP**

Aqui é explicado detalhadamente como sera realizado cada página da aplicação com visualização de uma prévia.

***

## Tela Home

![PaginaMenu](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/Screenshot_4.png)

A Home é a porta de entrada do app. No topo fica uma imagem de cena do filme, carregada com Image.asset a partir do atributo Filme.posterUrl, com o cabeçalho reutilizável CabecalhoHercules sobreposto mostrando o título "HÉRCULES". Logo abaixo da imagem tem um selo decorativo central — o raio dentro do círculo, uma imagem fixa do design carregada com Image.asset, só de enfeite, sem vir de dado nenhum. Na sequência vêm quatro botões, cada um combinando uma imagem-ícone do design (Image.asset) com o rótulo em texto, dentro de um ElevatedButton: Enredo, Dados Técnicos, Elenco e Curiosidades. Cada botão dispara um Navigator.push() levando pra tela correspondente. Enredo e Dados Técnicos são botões separados na Home, mas os dois levam pra mesma tela — a de Enredo, que mostra sinopse e ficha técnica juntas; o botão "Dados Técnicos" abre essa tela já rolada até a seção de dados técnicos. Não tem lista nem lógica complicada nessa tela, é só navegação.

***

## Tela Enredo

![PaginaEnredo](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/Screenshot_1.png)

No topo da tela fica o cabeçalho reutilizável CabecalhoHercules, com uma seta de voltar à esquerda (IconButton chamando Navigator.pop()) e o título "HÉRCULES" centralizado num Text, sobre uma faixa decorativa. Logo abaixo, dentro de um SingleChildScrollView — pra caber texto longo sem estourar a tela — tem o subtítulo "Enredo" num Text, seguido do texto da sinopse, outro Text puxando o atributo sinopse da classe Filme.

Na sequência aparece a faixa "Dados Técnicos", um Container com fundo destacado funcionando como separador de seção, e abaixo dela uma ListView.builder percorrendo Filme.dadosTecnicos. Cada item é um ListTile com uma imagem do design à esquerda, carregada com Image.asset dentro de um círculo — calendário pra Ano, cadeira de diretor pra Diretor, ampulheta pra Duração, máscaras de teatro pra Gênero. São imagens fixas, não vêm do JSON, servem só pra identificar visualmente cada linha. Ao lado da imagem vem o rótulo do dado (Ano, Diretor, Duração, Gênero) e o valor correspondente (1997, John Musker e Ron Clements, 93 min, Animação, Aventura, Comédia). Essas linhas são só informativas, sem seta de navegação.

Por fim, um botão "Site Oficial" — um ElevatedButton combinando a imagem do globo do design com o texto — fecha a tela e, ao ser tocado, abre Filme.siteOficial usando o pacote url_launcher.

***

## Tela Elenco

![PaginaElenco](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/Elenco.jpeg)

Traz o cabeçalho reutilizável CabecalhoHercules, com a seta de voltar e o título "ELENCO". Abaixo dele entra a primeira tela dinâmica de verdade: uma ListView.builder que percorre a lista List<Ator>, carregada do arquivo elenco.json. Cada item da lista é um ListTile, com a foto do ator num CircleAvatar puxando Ator.fotoUrl, o nome dele no título do ListTile (Ator.nome), o personagem que ele interpreta no subtítulo (Ator.personagem) e uma seta indicando que o card é clicável, colocada como trailing do ListTile usando uma imagem do design via Image.asset. Ao tocar em qualquer item, o onTap do ListTile chama Navigator.push() passando o objeto Ator selecionado pra tela de detalhe.

***

## Tela Detalhes do Ator

![PaginaDTAtores](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/DetalheAtores.jpeg)

Traz o cabeçalho reutilizável CabecalhoHercules, com o título "DETALHES DO ATOR" e a seta de voltar chamando Navigator.pop(). Logo abaixo vem a foto do ator, grande e emoldurada — Image.network puxando Ator.fotoUrl, dentro de um ClipOval, com a moldura dourada do design sobreposta por cima da foto usando um Stack. Em seguida, dentro de um Container de destaque, aparece o nome do ator em título grande (Text, Ator.nome) e, logo abaixo dele, o personagem que interpreta (Text, Ator.personagem), funcionando como subtítulo do nome. Depois vem o rótulo "Biografia" (Text de seção) seguido do texto da biografia (Text, Ator.biografia). Por fim, um botão "Visitar Site Oficial" — combinando a imagem do globo do design com o texto, dentro de um ElevatedButton — abre Ator.siteOficial, com o link do IMDb do ator, usando url_launcher.

***

## Tela Curiosidades

![PaginaCuriosidades](https://raw.githubusercontent.com/k3llts/trabalho-do-filme-h-rcules-para-MOBILE/main/wiki-assets/Curiosidades.jpeg)

Abre com o cabeçalho reutilizável CabecalhoHercules, com o título "CURIOSIDADES". O corpo é uma ListView.builder percorrendo List<Curiosidade>, carregada do JSON. Cada item é um Card com uma imagem do design à esquerda, dentro de um círculo, carregada via Image.asset — varia por curiosidade (louro, templo, raio, nota musical, máscaras, estrela), todas fixas do próprio design, sem vir do JSON — e o texto da curiosidade à direita (Text, campo texto de cada Curiosidade).


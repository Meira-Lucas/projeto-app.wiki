## BottomNavigationBar
É usado para criar uma barra de navegação na parte inferior de um aplicativo. <br>

Principais parâmetros 

- Text( 'index: "nome da aba") // add texto

- bottomNavigationBar: BottomNavigationBar() // barra de navegação no canto inferior da tela

- icon: Icon(Icons."nome do icon que irá utilizar") // parâmetro para add icon

- label: "nome abaixo do icon" // add nome abaixo do icon


## GestureDetector
Detecta toques do usuário em widgets filho e pode executar ações com base nesses toques. Por exemplo, na nossa aplicação tiveram elementos que ao clicar, abria outra tela, como nos personagens. <br>

Parâmetros:

- onTap: Uma função de retorno de chamada chamada quando o usuário toca no widget.

- onHorizontalDragStart: Uma função de retorno de chamada chamada quando o usuário inicia um gesto de arrastar horizontalmente.

## Container
É um widget versátil usado para layout, estilo e posicionamento de outros widgets. Ele é comumente usado para envolver outros widgets e aplicar decorações, como cor de fundo, bordas, preenchimento e margens. Além disso, o Container pode ser usado para controlar o tamanho, a altura e a largura do widget children. <br>

Parâmetros:

- alignment: Define a posição do conteúdo dentro do contêiner. Pode ser Alignment.topLeft, Alignment.center, Alignment.bottomRight, entre outros.

- padding: Define o espaçamento interno do contêiner em todos os lados.

- margin: Define o espaçamento externo do contêiner em todos os lados.

- color: Define a cor de fundo do contêiner.

- decoration: Define a decoração do contêiner, como cor de fundo, borda, sombra, entre outros.

- width: Define a largura do contêiner.

- height: Define a altura do contêiner.

- transform: Aplica uma transformação ao contêiner, como rotação, escala ou translação.

## Text
Usado para exibir texto formatado na tela. Ele permite personalizar várias propriedades do texto, como fonte, tamanho, cor e alinhamento. <br>

Principais parâmetros
- text: const text("texto que irá ser add") // parâmetro para add texto

## Image
É usado para exibir imagens na interface do aplicativo. Ele suporta diferentes formatos de imagem, como PNG, JPEG, GIF e outros. <br>

Principais parâmetros
- Const Image ( image.Network("end. da imagem") // add a imagem na tela
)

## ButtonBar
Para criar o menu. <br>

Parâmetros:

- alignment: Este parâmetro define o alinhamento horizontal dos botões dentro da ButtonBar.

- buttonHeight: Este parâmetro define a altura dos botões na ButtonBar. Se definido, todos os botões terão a mesma altura.

- buttonMinWidth: Este parâmetro define a largura mínima dos botões na ButtonBar. Se definido, garante que todos os botões tenham pelo menos essa largura.

- buttonPadding: Este parâmetro define o preenchimento interno dos botões na ButtonBar.

- children: Este parâmetro é uma lista de widgets que representam os botões na ButtonBar.

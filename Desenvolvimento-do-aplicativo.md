# Desenvolvimento explicação

## Vídeo com a execução do projeto

https://github.com/user-attachments/assets/64f5aa2b-c608-4100-80f1-7584048aa32b





## Tela main.dart

Arquivos (`Pla.dart`, `Cur.dart`, `Sob.dart`, `Per.dart`) que representam as telas de destino.
O aplicativo é inicializado com o widget `MainApp`, que define o tema e a tela inicial (`TelaMenu`).
Widget `MainApp` configura o tema com uma cor de fundo e define `TelaMenu` como a tela inicial.
Tela de Menu - `TelaMenu`
Contém um layout com imagens no topo e botões grandes centralizados.
Cada botão usa `Navigator.push` para redirecionar para uma nova tela (`Sob`, `Per`, `Pla`, `Cur`).
A tela também exibe uma imagem inferior (lâmpada).

Os botões são estilizados com uma cor dourada e têm bordas arredondadas, e o layout é centralizado com espaçamento entre os elementos.



```Dart
import 'package:flutter/material.dart';
import 'Pla.dart';
import 'Cur.dart';
import 'Sob.dart';
import 'Per.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        scaffoldBackgroundColor: Color.fromARGB(255, 126, 32, 116), // Define a cor de fundo como transparente
      ),
      home: const TelaMenu(),
    );
  }
}

class TelaMenu extends StatelessWidget {
  const TelaMenu({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Adiciona o conteúdo acima da imagem de fundo
          Center(
            child: Column(
              children: [
                // Adiciona a linha com as imagens e o título
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Image.network(
                      'img/genio.png',
                      width: 50, 
                    ),
                    const SizedBox(width: 10), // Espaçamento entre a imagem e o texto
                    const SizedBox(width: 10), // Espaçamento entre o texto e a imagem
                    Image.network(
                      'img/titulo.png',
                      width: 300, 
                      
                    ),
                    const SizedBox(width: 10), // Espaçamento entre o texto e a imagem
                    Image.network(
                      'img/genio.png',
                      width: 50, 
                    ),
                  ],
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Sob(),
                      ),
                    );
                  },
                    child: Text("S O B R E"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFF9B639)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Per(),
                      ),
                    );
                  },
                    child: Text("P E R S O N A G E N S"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFF9B639)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                    onPressed: () {
                      Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Pla(),
                      ),
                    );
                  },
                    child: Text("P L A T A F O R M A S"),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFF9B639)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)),  
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Cur(),
                      ),
                    );
                  },
                    child: Text('C U R I O S I D A D E S'),
                    style: ButtonStyle(
                      backgroundColor: MaterialStateProperty.all(Color(0xFFF9B639)), 
                      foregroundColor: MaterialStateProperty.all(Color(0xFFF1F2F2)), 
                      padding: MaterialStateProperty.all(EdgeInsets.symmetric(vertical: 25)), 
                      minimumSize: MaterialStateProperty.all(Size(320, 0)), 
                      shape: MaterialStateProperty.all(RoundedRectangleBorder(
                        borderRadius: BorderRadius.circular(10), 
                      )),
                  ),
                ),
                const SizedBox(height: 30),
                Image.network(
                  'img/lampada1.png',
                  width: 250,
                )
              ], 
            ),
          ),
        ],
      ),
    );
  }
}


```

### Composição da tela
A tela possui uma "AppBar", que é uma barra de aplicativos no topo com o título "Sobre". Tudo está dentro de um "SingleChildScrollView", permitindo que a tela seja rolável na vertical.
Os elementos são organizados em coluna com "SizedBox" para adicionar um espaçamento vertical. O título é uma imagem, logo abaixo possui mais uma. Em seguida possuem textos personalizados organizados em "Container", que é responsável por atribuir o fundo amarelo com borda arredondada.

![MAIN](https://github.com/user-attachments/assets/96daa115-671c-4b87-8295-d951b5d2a675)


## Tela Sobre
Esta tela (Des) exibe informações sobre o desenvolvimento do jogo "Aladdin" de 1993. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

```Dart
import 'package:flutter/material.dart';
import 'package:flutter/rendering.dart';
import 'package:flutter/widgets.dart';
import 'Sobre.dart';

final List<Sobre> sobre =[
  Sobre(
    titulo:'História',
    texto:'NO JOGO "ALADDIN" DE 1993,OS JOGADORES ASSUMEM O PAPEL DO PROTAGONISTA, ALADDIN, UM JOVEM LADRÃO QUE VIVE NAS RUAS DE AGRABAH, UMA CIDADE FICTÍCIA DO ORIENTE MÉDIO. A HISTÓRIA SEGUE DE PERTO O ENREDO DO FILME DA DISNEY, ONDE ALADDIN ENCONTRA UMA LÂMPADA MÁGICA CONTENDO UM GÊNIO QUE CONCEDE TRÊS DESEJOS. COM A AJUDA DO GÊNIO E DE SEU MACACO DE ESTIMAÇÃO, ABU,ALADDIN EMBARCA EM UMA JORNADA PARA GANHAR O CORAÇÃO DA PRINCESA JASMINE E DERROTAR O MALVADO FEITICEIRO JAFAR. OS JOGADORES ENFRENTAM VÁRIOS DESAFIOSE INIMIGOS ENQUANTO PERCORREM DIFERENTES NÍVEIS INSPIRADOS NO FILME.ELES PRECISAM CORRER,PULAR E LUTAR CONTRA GUARDAS DO PALÁCIO,CRIATURAS MÍSTICAS E OUTROS OBSTÁCULOS PARA AVANÇAR NA HISTÓRIA. ALÉM DISSO, O JOGO APRESENTA MINI-JOGOS E QUEBRACABEÇAS QUE COMPLEMENTAM A JOGABILIDADE PRINCIPAL.',
    imagem:'img/historiaimg.jpg',
  ),
  Sobre(
    titulo:'Desenvolvimento',
    texto:'O JOGO "ALADDIN" DE 1993 FOI DESENVOLVIDO PELA VIRGIN GAMES EM COLABORAÇÃO COM A DISNEY. O DESENVOLVIMENTO FOI LIDERADO POR DAVID PERRY, CONHECIDO POR SEU TRABALHO EM OUTROS JOGOS POPULARES DA ÉPOCA. A EQUIPE ENFRENTOU DESAFIOS TÉCNICOS PARA ADAPTAR A ANIMAÇÃO DO FILME PARA OS CONSOLES DE VIDEOGAME DA ÉPOCA, ESPECIALMENTE DEVIDO ÀS LIMITAÇÕES DE HARDWARE. ELES TAMBÉM TRABALHARAM DE PERTO COM A EQUIPE DE ANIMAÇÃO DA DISNEY PARA GARANTIR QUE O JOGO CAPTURASSE A ESSÊNCIA E O ESTILO VISUAL DO FILME. O RESULTADO FOI UM JOGO ACLAMADO PELA CRÍTICA E PELOS JOGADORES, QUE SE TORNOU UM CLÁSSICO DOS JOGOS DE PLATAFORMA DA ERA 16 BITS.',
    imagem:'img/game_historia.png',
  ),

];

class Sob extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('História'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: sobre.map((_sobre) {
              return Column(
                children: [
                  SizedBox(height: 35,),
                  Container(
                    width:800,
                    height:70,
                      padding: const EdgeInsets.fromLTRB(10,0,10,10),
                      decoration: BoxDecoration(
                        image: DecorationImage(
                          image: NetworkImage('img/fundoTitulos.png'),
                          fit:BoxFit.fill,
                        ),
                      ),
                    child: Center(
                      child: Text(
                        _sobre.titulo,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color:Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: 35),

                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: Image.network(
                      _sobre.imagem,
                      width: 250,
                    ),
                  ),

                  SizedBox(height: 35,),

                  Container(
                    padding: const EdgeInsets.all(10), // Padding interno do container do texto
                    decoration: BoxDecoration(
                      color: Color.fromARGB(255, 216, 150, 7), // Cor de fundo do container do texto
                      borderRadius: BorderRadius.circular(10), // Borda arredondada
                    ),
                    child: Text(
                      _sobre.texto, // Texto do botão
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 14,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ),

                  SizedBox(height: 10,),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}
```
### Composição da tela
Todos as telas de navegação vão possuir uma "AppBar". Ela possui a mesma estrutura do título sendo uma imagem, o texto organizado em um "Container" e finalizando com outra imagem, tudo isso organizado em uma coluna.

![SOBRE1](https://github.com/user-attachments/assets/308cd9c0-fb5d-4f43-9fa7-8d6e9b6202e8)
![SOBRE2](https://github.com/user-attachments/assets/69672a40-5adc-4eb6-92f9-d47ec6e5bdf3)



## Tela Plataformas
Este código cria uma tela que exibe um carrossel de plataformas de jogo usando o `CarouselSlider`.
Importações `carousel_slider`, além do arquivo `Plataformas.dart` que contém a classe `Plataformas`.
Lista de Plataformas Define uma lista de objetos `Plataformas` com nome e imagem para cada plataforma.
Tela `Pla`
   - Exibe uma `AppBar` com o título "Plataformas".
   - Usa o `CarouselSlider.builder` para mostrar as plataformas em um carrossel.
   - Cada item no carrossel exibe a imagem da plataforma e seu nome em destaque.

```Dart
import 'package:flutter/material.dart';
import 'Plataformas.dart';
import 'package:carousel_slider/carousel_slider.dart';

final List<Plataformas> plataforma = [
  Plataformas(
    nome: 'WINDOWS', 
    imagem: 'https://upload.wikimedia.org/wikipedia/pt/e/e0/Windows_logo.png',
  ),
  Plataformas(
    nome: 'SNES', 
    imagem: 'https://cdn.pixabay.com/photo/2020/05/24/12/13/snes-5214011_960_720.png',
  ),
  Plataformas(
    nome: 'GAME BOY', 
    imagem: 'img/game_boy.png',
  ),
  Plataformas(
    nome: 'GBA', 
    imagem: 'img/gba.png',
  ),
  Plataformas(
    nome: 'AMIGAOS', 
    imagem: 'https://upload.wikimedia.org/wikipedia/commons/thumb/d/da/Boing_Ball.svg/1200px-Boing_Ball.svg.png',
  ),
];

class Pla extends StatelessWidget {
  const Pla({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Plataformas'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: Column(
        children: [
          SizedBox(height: 20), // Espaço acima do carrossel
          CarouselSlider.builder(
            itemCount: plataforma.length,
            itemBuilder: (context, index, realIndex) {
              final _plataforma = plataforma[index];
              return Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Image.network(
                    _plataforma.imagem,
                    width: 250,
                    height: 250,
                    fit: BoxFit.contain,
                  ),
                  SizedBox(height: 40),
                  Container(
                    decoration: BoxDecoration(
                      color: const Color(0xFFF9B639), // Cor de fundo do nome da plataforma
                      borderRadius: BorderRadius.circular(10),
                    ),
                    padding: const EdgeInsets.all(8.0),
                    child: Text(
                      _plataforma.nome,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        fontSize: 25,
                        fontWeight: FontWeight.bold,
                        color: Colors.white, // Cor do texto
                      ),
                    ),
                  ),
                ],
              );
            },
            options: CarouselOptions(
              height: 500,
              enlargeCenterPage: true,
              autoPlay: true,
              autoPlayInterval: Duration(seconds: 3),
              autoPlayAnimationDuration: Duration(milliseconds: 800),
              enableInfiniteScroll: true,
              viewportFraction: 0.7,
            ),
          ),
        ],
      ),
    );
  }
}
```
### Composição da tela
A tela também possui uma "AppBar" e é organizada em uma coluna (Column), onde contém um carrossel de imagens que exibe diferentes plataformas de jogos. Cada item do carrossel possui uma imagem no topo e, logo abaixo, um texto estilizado dentro de um "Container", que exibe o nome da plataforma. O carrossel é exibido centralizado e passa automaticamente entre as plataformas em intervalos regulares.


![PLA](https://github.com/user-attachments/assets/a9fcd2ca-99c2-43ec-97b5-4fda61603175)


## Tela curiosidade
Dados: Cria uma lista de curiosidades com título e texto.
Interface: O widget principal é uma tela (`Scaffold`) com uma `AppBar` e um corpo (`SingleChildScrollView`) que contém:
Um título centralizado com imagem de fundo.
Uma lista de curiosidades exibida como cartões. Cada curiosidade tem um título e um texto estilizados, organizados em colunas.

```Dart
import 'package:flutter/material.dart';
import 'Curiosidade.dart';

final List<Curiosidade> curiosidade = [
  Curiosidade(
    titulo: 'VOZ FAMILIAR', 
    texto: 'SCOTT WEINGER, O DUBLADOR DE ALADDIN NOFILME, TAMBÉM EMPRESTOU SUA VOZ PARA OPERSONAGEM NO JOGO, TRAZENDO AUTENTICIDADE PARA A EXPERIÊNCIA DOS FÃS',
  ),
  Curiosidade(
    titulo: 'EASTER EGG', 
    texto: 'O JOGO ESTAVA REPLETO DE SEGREDOS E EASTER EGGS, COMO O FAMOSO TRUQUE DE "SELEÇÃO DE NÍVEL" QUE PERMITIA AOS JOGADORES ACESSAR QUALQUER FASE DO JOGO A QUALQUER MOMENTO.',
  ),
  Curiosidade(
    titulo: 'CENAS DO FILME', 
    texto: 'ALGUNS NÍVEIS DO JOGO FORAM PROJETADOS PARA RECRIAR CENAS ICÔNICAS DO FILME, PERMITINDO AOS JOGADORES REVIVER MOMENTOS MEMORÁVEIS DA HISTÓRIA DE ALADDIN DE UMA MANEIRA INTERATIVA',
  ),
];

class Cur extends StatelessWidget {
  const Cur({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Curiosidades'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              SizedBox(height: 35),

              Container(
                width:800,
                height:70,
                  padding: const EdgeInsets.fromLTRB(10,0,10,10),
                  decoration: BoxDecoration(
                    image: DecorationImage(
                      image: NetworkImage('img/fundoTitulos.png'),
                      fit:BoxFit.fill,
                    ),
                  ),
                child: Center(
                  child: Text(
                    'CURIOSIDADES',
                    style: TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 30,
                      color:Color(0xFFF1F2F2),
                    ),
                  ),
                ),
              ),

              SizedBox(height: 40),

              Column(
                children: curiosidade.map((_curiosidade){
                  return Column(
                    children: [
                      Container(
                        padding: const EdgeInsets.all(10), // Padding interno do container do texto
                        decoration: BoxDecoration(
                          color: Color.fromARGB(255, 216, 150, 7), // Cor de fundo do container do texto
                          borderRadius: BorderRadius.circular(10), // Borda arredondada
                        ),
                        child: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Container(
                              padding: const EdgeInsets.all(8.0),
                              decoration: BoxDecoration(
                                color: Color.fromARGB(255, 194, 132, 0), // Cor de fundo do título
                                borderRadius: BorderRadius.circular(10),
                              ),
                              child: Center(
                                child: Text(
                                  _curiosidade.titulo,
                                  style: TextStyle(
                                    fontSize: 16,
                                    fontWeight: FontWeight.bold,
                                    color: Colors.white, // Cor do texto do título
                                  ),
                                ),
                              ),
                            ),

                            SizedBox(height: 10,),

                            Text(
                              _curiosidade.texto,
                              textAlign: TextAlign.center, // Alinha o texto no centro
                              style: TextStyle(
                                fontSize: 12,
                                fontWeight: FontWeight.bold,
                                color: Color(0xFFF1F2F2), // Cor do texto
                              ),
                            ),
                          ],
                        ),
                      ),
                      SizedBox(height: 35),
                    ], 
                  );   
                }).toList(),
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```
### Composição da tela
A tela também possui uma "AppBar" e é organizada em uma coluna (Column). No topo, há um título centralizado dentro de um "Container" com imagem de fundo. Abaixo do título, várias curiosidades são exibidas, cada uma dentro de um "Container" estilizado com cor de fundo e bordas arredondadas. Cada curiosidade contém um título em destaque e um texto explicativo logo abaixo. Esses elementos são organizados verticalmente com espaçamento entre eles.

![CUR](https://github.com/user-attachments/assets/5b399119-d364-469a-88b2-8c3e6c1255c3)


## Tela Personagens
Lista de Personagens define uma lista de objetos `Personagem`, cada um com nome, história, aparência e imagem.
Tela `Per`
Exibe uma `AppBar` com o título "Personagens".
Usa um `SingleChildScrollView` para permitir a rolagem da lista de personagens.
Cada personagem é exibido com o nome estilizado dentro de um `Container` e sua imagem logo abaixo.
Ao clicar na imagem, o usuário é levado para outra tela (`DescricaoPersonagem`), que exibe mais detalhes sobre a história e aparência do personagem.
Tela `DescricaoPersonagem`
Contém a descrição detalhada do personagem dividido em "História" e "Aparência", cada um estilizado com títulos em destaque dentro de `Containers`.


```Dart
import 'package:flutter/material.dart';
import 'Personagem.dart';

final List<Personagem> personagem = [
  Personagem(
    nome:'Aladdin',
    historia:'Aladdin , também conhecido como Príncipe Ali Ababwa , é o principal protagonista da franquia Aladdin . Um ex-rato de rua da cidade de Agrabah , Aladdin passou grande parte de sua juventude lutando por comida e se esquivando de guardas com seus companheiros macacos e papagaios, Abu e Iago. Embora otimista, a educação pobre de Aladdin o deixou com uma insegurança severa, fazendo-o se sentir inútil e indigno de amor, especificamente o da Princesa Jasmine. ',
    aparencia:'Aladdin é um jovem tradicionalmente bonito, esbelto e ligeiramente musculoso, com ombros largos, pele bronzeada, sem mamilos, cabelo preto bagunçado, sobrancelhas grossas e olhos castanhos.',
    imagem:'img/persoimg/aladdin.jpg',
  ),
  Personagem(
    nome:'Jasmine',
    historia:'Jasmine é a filha de dezesseis anos do rico sultão de Agrabah. Não querendo se casar com nenhum dos príncipes esnobes e egocêntricos que seu pai sugere, ela foge de casa, mas nunca tendo saído do palácio antes, ela inadvertidamente se mete em problemas quando dá uma maçã a um garoto sem pagar por ela. Antes que o comerciante possa puni-la amputando sua mão, um moleque de rua chamado Aladdin rapidamente intervém e a salva alegando que Jasmine é sua irmã.',
    aparencia:'Jasmine é uma jovem garota árabe e princesa de Agrabah, cuja aparência pode ser resumida em simplesmente "linda". Ela é mais conhecida por seu rosto bonito, sorriso encantador e linda voz para cantar.',
    imagem:'img/persoimg/jasmine.jpg',
  ),
  Personagem(
    nome:'Genie',
    historia:'O Gênio é o tritagonista. Eventualmente, sua lâmpada é colocada na Caverna das Maravilhas , onde é encontrada por Aladdin. Aladdin (apelidado de "Al" por Gênio) engana Gênio para libertar a si mesmo e Abu da Caverna das Maravilhas sem ter que desejar isso. Aladdin usa seu primeiro desejo para se tornar um príncipe para impressionar Jasmine , mas não antes de prometer a Gênio que o libertará da lâmpada usando seu terceiro desejo.',
    aparencia:'Genie foi visto em várias formas, incluindo algumas imitações notáveis. Sua aparência padrão, no entanto, é um homem azul, de peito largo, com três dedos e cabelo preto preso em um rabo de cavalo e uma barba com um redemoinho que se projeta no queixo.',
    imagem:'img/persoimg/genio.jpg',
  ),
  Personagem(
    nome:'Jafar',
    historia:'Jafar é apresentado como o sinistro Vizir Real do Sultão de Agrabah que deseja poder sobre Agrabah. Ele é a segunda autoridade mais poderosa em Agrabah, respondendo apenas ao Sultão. Ele está sempre acompanhado por seu papagaio de estimação sarcástico e tortuoso, Iago.',
    aparencia:'Jafar é um homem alto e esbelto, vestido com roupas extravagantes, sempre visto carregando um cajado dourado, com olhos de rubi e cabeça de cobra para complementar seus poderes mágicos. Jafar tem um cavanhaque preto e torcido e um bigode fraco, bem como delineador cinza.',
    imagem:'img/persoimg/jafar.jpg',
  ),
  Personagem(
    nome:'Iago',
    historia:'Jafar pegou Iago no bazar de Agrabah e o criou como seu cúmplice no crime, ensinando-o a falar fluentemente. ( Aladdin: O Retorno de Jafar ) Ele e Jafar permaneceram juntos desde então, com Jafar frequentemente viajando pelo mundo em busca de lendas e informações sobre Gênios , bem como encontrando conhecimento e relíquias que lhe dariam a habilidade de se tornar um feiticeiro poderoso, tudo o que Iago mantinha de olho enquanto se certificava de lembrar de cada pedaço de informação para Jafar.',
    aparencia:'Iago é um pássaro papagaio muito mesquinho e normalmente se alia a quem mais o beneficia. Ele é caracterizado pelo uso frequente de sarcasmo mordaz, bem como por uma sagacidade afiada. E ele também é conhecido como indelicado, agressivo, rabugento, desagradável, tenaz, despreocupado, erudito, generoso, idealista, malandro e descortês.',
    imagem:'img/persoimg/iago.jpg',
  ),
];

class Per extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Personagens'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: personagem.map((_personagem) {
              return Column(
                children: [
                  SizedBox(height: 30,),

                  Container(
                    width:800,
                    height:70,
                      padding: const EdgeInsets.fromLTRB(10,0,10,10),
                      decoration: BoxDecoration(
                        image: DecorationImage(
                          image: NetworkImage('img/fundoTitulos.png'),
                          fit:BoxFit.fill,
                        ),
                      ),
                    child: Center(
                      child: Text(
                        _personagem.nome,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color:Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),

                  SizedBox(height: 30,),

                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: GestureDetector(
                      onTap: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) {
                                return DescricaoPersonagem(personagem: _personagem);
                            },
                          ),
                        );
                      },
                      child: Image.network(
                        _personagem.imagem,
                        width: 300,
                      ),
                    ),
                  ),

                  SizedBox(height: 30,),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}


class DescricaoPersonagem extends StatelessWidget {
  final Personagem personagem;

  DescricaoPersonagem({required this.personagem});


  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Descrição do Personagem'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [

              SizedBox(height: 30,),

              Container(
                width:800,
                height:70,
                  padding: const EdgeInsets.fromLTRB(10,0,10,10),
                  decoration: BoxDecoration(
                    image: DecorationImage(
                      image: NetworkImage('img/fundoTitulos.png'),
                      fit:BoxFit.fill,
                    ),
                  ),
                child: Center(
                  child: Text(
                    personagem.nome,
                    style: TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 30,
                      color:Color(0xFFF1F2F2),
                    ),
                  ),
                ),
              ),

              SizedBox(height: 50,),

              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color.fromARGB(255, 216, 150, 7), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      padding: const EdgeInsets.all(8.0),
                      decoration: BoxDecoration(
                        color: Color.fromARGB(255, 194, 132, 0), // Cor de fundo do título
                        borderRadius: BorderRadius.circular(10),
                      ),
                      child: Center(
                        child: Text(
                          'HISTÓRIA',
                          style: TextStyle(
                            fontSize: 22,
                            fontWeight: FontWeight.bold,
                            color: Colors.white, // Cor do texto do título
                          ),
                        ),
                      ),
                    ),
                    SizedBox(height: 10,),
                    Text(
                      personagem.historia,
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ],
                ),
              ),

              SizedBox(height: 30,),

              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color.fromARGB(255, 216, 150, 7), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      padding: const EdgeInsets.all(8.0),
                      decoration: BoxDecoration(
                        color: Color.fromARGB(255, 194, 132, 0), // Cor de fundo do título
                        borderRadius: BorderRadius.circular(10),
                      ),
                      child: Center(
                        child: Text(
                          'APARÊNCIA',
                          style: TextStyle(
                            fontSize: 22,
                            fontWeight: FontWeight.bold,
                            color: Colors.white, // Cor do texto do título
                          ),
                        ),
                      ),
                    ),

                    SizedBox(height: 10,),

                    Text(
                      personagem.aparencia,
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ],
                ),
              ),

              SizedBox(height: 30,),
            ],
          ),
        ),
      ),
    );
  }
}

```
### Composição da tela
A tela também possui uma "AppBar" e é organizada em uma coluna (Column). Cada personagem é exibido com seu nome dentro de um "Container" estilizado com uma imagem de fundo. Abaixo do nome, há uma imagem do personagem que, ao ser clicada, leva a uma nova tela onde os detalhes da história e aparência do personagem são apresentados. Esses detalhes estão dentro de "Containers" estilizados com títulos em destaque e textos explicativos logo abaixo, tudo alinhado ao centro.


![PER1](https://github.com/user-attachments/assets/3d4d5b68-cbc7-4fb7-8500-1325adb8dedd)
![PER2](https://github.com/user-attachments/assets/8248826e-193a-477f-bec5-b3648c0adae6)
![PER3](https://github.com/user-attachments/assets/a02befec-4007-4562-96ae-740fc8a6e420)


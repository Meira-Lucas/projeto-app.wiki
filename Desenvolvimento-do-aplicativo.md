# Desenvolvimento explicação

## Vídeo com a execução do projeto


https://github.com/Meira-Lucas/projeto-app/assets/127851983/a230d664-79aa-41c0-ae47-e051d854f4ae

## Tela main.dart
Essa tela exibe o menu inicial (TelaMenu). O menu contém botões que navegam para diferentes páginas: His, Des, Pla, e Cur. Cada botão é estilizado e posiciona-se em uma coluna central. As imagens são carregadas da pasta img que foi adicionada ao projeto.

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
A tela possui uma "AppBar", que é uma barra de aplicativos no topo com o título "História". Tudo está dentro de um "SingleChildScrollView", permitindo que a tela seja rolável na vertical.
Os elementos são organizados em coluna com "SizedBox" para adicionar um espaçamento vertical. O título é uma imagem, logo abaixo possui mais uma. Em seguida possuem textos personalizados organizados em "Container", que é responsável por atribuir o fundo amarelo com borda arredondada.

![imgdenis2](https://github.com/Meira-Lucas/projeto-app/assets/127851983/eae28f12-633f-4aa8-baa2-6a2c792b1c4f)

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

![imgdenis3](https://github.com/Meira-Lucas/projeto-app/assets/127851983/027504ae-146c-49e4-ab5b-51a6daf856b6)

## Tela Plataformas
Essa tela (Pla) exibe informações sobre as diferentes plataformas em que o jogo "Aladdin" de 1993 foi lançado. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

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
A tela também possui uma "AppBar" e é organizada em linhas (row), onde em cada linha possui duas colunas (Column). Cada coluna tem uma imagem, logo abaixo um texto estilizado dentro de um "Containner". Isso se repete 3 vezes, menos na ultima linha que possui apenas uma coluna (Column).

![imgdenis4](https://github.com/Meira-Lucas/projeto-app/assets/127851983/8ce780c0-2ffb-466e-a7f6-9a184c94bc41)

## Tela curiosidade
Essa tela (Cur) exibe curiosidades sobre o jogo "Aladdin" de 1993. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

```Dart
child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      padding: const EdgeInsets.all(8.0),
                      decoration: BoxDecoration(
                        color: Color(0xFFF28917), // Cor de fundo do título
                        borderRadius: BorderRadius.circular(10),
                      ),
                      child: Center(
                        child: Text(
                          'EASTER EGG',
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
                      'O JOGO ESTAVA REPLETO DE SEGREDOS E EASTER EGGS, COMO O FAMOSO TRUQUE DE "SELEÇÃO DE NÍVEL" QUE PERMITIA AOS JOGADORES ACESSAR QUALQUER FASE DO JOGO A QUALQUER MOMENTO. ',
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 13,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ],
                ),
```
### Composição da tela
A tela é composta por uma "AppBar" de inicio, e logo abaixo "Containers" organizados em colunas, onde em cada um possui um titulo dentro de outro "Container" e textos. Os "Containers" com os títulos possuem uma cor mais escura, diferenciando-os dos que estão dentro.

![imgdenis5](https://github.com/Meira-Lucas/projeto-app/assets/127851983/b17e7f27-b0ce-44dd-aa66-dc484e2a1360)
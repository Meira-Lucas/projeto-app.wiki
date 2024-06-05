# Desenvolvimento explicação

## Vídeo com a execução do projeto


https://github.com/Meira-Lucas/projeto-app/assets/127851983/a230d664-79aa-41c0-ae47-e051d854f4ae

## Tela main.dart
Essa tela exibe o menu inicial (TelaMenu). O menu contém botões que navegam para diferentes páginas: His, Des, Pla, e Cur. Cada botão é estilizado e posiciona-se em uma coluna central. As imagens são carregadas da pasta img que foi adicionada ao projeto.

```Dart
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
                        builder: (context) => His(),
                      ),
                    );
                  },
                    child: Text("H I S T Ó R I A"),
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
                        builder: (context) => Des(),
                      ),
                    );
                  },
                    child: Text("D E S E N V O L V I M E N T O"),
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
A tela Usa um Scaffold com um Stack para sobrepor os componentes. Na parte central (Center), um Column organiza os elementos verticalmente:
No topo possui uma linha (Row) contendo duas imagens de "gênio" e uma imagem de "título" entre elas. Logo abaixo tem quatro botões (ElevatedButton) que navegam para as páginas correspondentes ao serem pressionados. Por fim, uma imagem de "lâmpada" na parte inferior. Todas as telas possuem um padding horizontal, fazendo com que os elementos não fiquem grudados na borda.

![imgdenis1](https://github.com/Meira-Lucas/projeto-app/assets/127851983/fd7bd98b-7cbe-4446-9996-1f27cf628cd7)

## Tela de História
Esta página (His) é uma tela que exibe informações sobre a história do jogo "Aladdin" de 1993. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

```Dart
class His extends StatelessWidget {
  const His({Key? key});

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
            children: [
              SizedBox(height: 35,),
              Image.network(
                'img/titulo_historia.png',
              ),
              SizedBox(height: 15,),
              ClipRRect(
                borderRadius: BorderRadius.circular(10),
                child: Image.network(
                  'img/game_historia.png',
                  width: 250,
                ),
              ),
              SizedBox(height: 35,),
              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color(0xFFF9B639), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Text(
                  'NO JOGO "ALADDIN" DE 1993,OS JOGADORES ASSUMEM O PAPEL DO PROTAGONISTA, ALADDIN, UM JOVEM LADRÃO QUE VIVE NAS RUAS DE AGRABAH, UMA CIDADE FICTÍCIA DO ORIENTE MÉDIO. A HISTÓRIA SEGUE DE PERTO O ENREDO DO FILME DA DISNEY, ONDE ALADDIN ENCONTRA UMA LÂMPADA MÁGICA CONTENDO UM GÊNIO QUE CONCEDE TRÊS DESEJOS. COM A AJUDA DO GÊNIO E DE SEU MACACO DE ESTIMAÇÃO, ABU,ALADDIN EMBARCA EM UMA JORNADA PARA GANHAR O CORAÇÃO DA PRINCESA JASMINE E DERROTAR O MALVADO FEITICEIRO JAFAR.', // Texto do botão
                  textAlign: TextAlign.center, // Alinha o texto no centro
                  style: TextStyle(
                    fontSize: 14,
                    fontWeight: FontWeight.bold,
                    color: Color(0xFFF1F2F2), // Cor do texto
                  ),
                ),
              ),
              SizedBox(height: 35,),
              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color(0xFFF9B639), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Text(
                  'NO JOGO, OS JOGADORES ENFRENTAM VÁRIOS DESAFIOSE INIMIGOS ENQUANTO PERCORREM DIFERENTES NÍVEIS INSPIRADOS NO FILME.ELES PRECISAM CORRER,PULAR E LUTAR CONTRA GUARDAS DO PALÁCIO,CRIATURAS MÍSTICAS E OUTROS OBSTÁCULOS PARA AVANÇAR NA HISTÓRIA. ALÉM DISSO, O JOGO APRESENTA MINI-JOGOS E QUEBRACABEÇAS QUE COMPLEMENTAM A JOGABILIDADE PRINCIPAL.', // Texto do botão
                  textAlign: TextAlign.center, // Alinha o texto no centro
                  style: TextStyle(
                    fontSize: 14,
                    fontWeight: FontWeight.bold,
                    color: Color(0xFFF1F2F2), // Cor do texto
                  ),
                ),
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
A tela possui uma "AppBar", que é uma barra de aplicativos no topo com o título "História". Tudo está dentro de um "SingleChildScrollView", permitindo que a tela seja rolável na vertical.
Os elementos são organizados em coluna com "SizedBox" para adicionar um espaçamento vertical. O título é uma imagem, logo abaixo possui mais uma. Em seguida possuem textos personalizados organizados em "Container", que é responsável por atribuir o fundo amarelo com borda arredondada.

![imgdenis2](https://github.com/Meira-Lucas/projeto-app/assets/127851983/eae28f12-633f-4aa8-baa2-6a2c792b1c4f)

## Tela Desenvolvimento
Esta tela (Des) exibe informações sobre o desenvolvimento do jogo "Aladdin" de 1993. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

```Dart
class Des extends StatelessWidget {
  const Des({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Desenvolvimento'),
        backgroundColor: const Color(0xFFF9B639),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              SizedBox(height: 25,),
              Image.network(
                'img/titulo_des.png',
              ),
              SizedBox(height: 15,),
              Container(
                padding: const EdgeInsets.all(10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color(0xFFF9B639), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Text(
                  'O JOGO "ALADDIN" DE 1993 FOI DESENVOLVIDO PELA VIRGIN GAMES EM COLABORAÇÃO COM A DISNEY. O DESENVOLVIMENTO FOI LIDERADO POR DAVID PERRY, CONHECIDO POR SEU TRABALHO EM OUTROS JOGOS POPULARES DA ÉPOCA. A EQUIPE ENFRENTOU DESAFIOS TÉCNICOS PARA ADAPTAR A ANIMAÇÃO DO FILME PARA OS CONSOLES DE VIDEOGAME DA ÉPOCA, ESPECIALMENTE DEVIDO ÀS LIMITAÇÕES DE HARDWARE. ELES TAMBÉM TRABALHARAM DE PERTO COM A EQUIPE DE ANIMAÇÃO DA DISNEY PARA GARANTIR QUE O JOGO CAPTURASSE A ESSÊNCIA E O ESTILO VISUAL DO FILME. O RESULTADO FOI UM JOGO ACLAMADO PELA CRÍTICA E PELOS JOGADORES, QUE SE TORNOU UM CLÁSSICO DOS JOGOS DE PLATAFORMA DA ERA 16 BITS.', // Texto do botão
                  textAlign: TextAlign.center, // Alinha o texto no centro
                  style: TextStyle(
                    fontSize: 14,
                    fontWeight: FontWeight.bold,
                    color: Color(0xFFF1F2F2), // Cor do texto
                  ),
                ),
              ),
              Image.network(
                'img/macaco.png',
                width: 170,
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
Todos as telas de navegação vão possuir uma "AppBar". Ela possui a mesma estrutura do título sendo uma imagem, o texto organizado em um "Container" e finalizando com outra imagem, tudo isso organizado em uma coluna.

![imgdenis3](https://github.com/Meira-Lucas/projeto-app/assets/127851983/027504ae-146c-49e4-ab5b-51a6daf856b6)

## Tela Plataformas
Essa tela (Pla) exibe informações sobre as diferentes plataformas em que o jogo "Aladdin" de 1993 foi lançado. A tela inclui uma barra de aplicativos, imagens e texto descritivo estilizado.

```Dart
Row(
                children: [
                  Expanded(
                    child: Column(
                      children: [
                        Image.network(
                          'https://upload.wikimedia.org/wikipedia/pt/e/e0/Windows_logo.png',
                          width: 100, // Ajuste conforme necessário
                          height: 100,
                        ),
                        SizedBox(height: 10,),
                        Container(
                          decoration: BoxDecoration(
                            color: const Color(0xFFF9B639), // Cor de fundo do texto
                            borderRadius: BorderRadius.circular(10), // Borda arredondada
                          ),
                          padding: const EdgeInsets.all(8.0), // Padding interno do container do texto
                          child: Text(
                            'WINDOWS',
                            textAlign: TextAlign.center,
                            style: TextStyle(
                              fontSize: 14,
                              fontWeight: FontWeight.bold,
                              color: Color(0xFFF1F2F2), // Cor do texto
                            ),
                          ),
                        ),
                      ],
                    ),
                  ),
                  SizedBox(width: 20,),
                  Expanded(
                    child: Column(
                      children: [
                        Image.network(
                          'https://cdn.pixabay.com/photo/2020/05/24/12/13/snes-5214011_960_720.png',
                          width: 100, // Ajuste conforme necessário
                          height: 100,
                        ),
                        SizedBox(height: 10,),
                        Container(
                          decoration: BoxDecoration(
                            color: const Color(0xFFF9B639), // Cor de fundo do texto
                            borderRadius: BorderRadius.circular(10), // Borda arredondada
                          ),
                          padding: const EdgeInsets.all(8.0), // Padding interno do container do texto
                          child: Text(
                            'SNES',
                            textAlign: TextAlign.center,
                            style: TextStyle(
                              fontSize: 14,
                              fontWeight: FontWeight.bold,
                              color: Color(0xFFF1F2F2), // Cor do texto
                            ),
                          ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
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
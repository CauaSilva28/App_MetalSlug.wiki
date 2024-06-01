# Explicação do desenvolvimento do aplicativo

O desenvolvimento do aplicativo foi realizado no flutter com a linguagem dart, a seguir será explicado os códigos utilizados e imagens e vídeos das telas

## main.dart
<p>Esse arquivo possui a parte geral do aplicativo, o que irá aparecer em todas as telas. São eles: a barra de navegação e a imagem de fundo.</p>

```Dart
class _MyAppState extends State<MyApp> {
  int _selectedIndex = 0;

  void _onItemTapped(int index) {
    setState(() {
      _selectedIndex = index;
    });
  }

  Widget _getPage(int index) {
    switch (index) {
      case 0:
        return SobrePage();
      case 1:
        return PersonagensPage();
      case 2:
        return PoderesPage();
      case 3:
        return DicasPage();
      default:
        return Container(); // Página vazia por padrão
    }
  }
```
<p>Esse código é responsável por gerenciar o estado do aplicativo, ele faz a mudança de tela ao clicar nos botões de navegação.</p>

```Dart
Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        body: Stack(
          children: [
            // Container com a imagem de fundo
            Container(
              decoration: BoxDecoration(
                image: DecorationImage(
                  image: NetworkImage('img/fundo.jpg'),
                  fit: BoxFit.cover,
                ),
              ),
            ),
            // Página atual
            _getPage(_selectedIndex),
            // Barra de navegação
            Positioned(
              bottom: 0,
              left: 0,
              right: 0,
              child: Container(
                color: Colors.black.withOpacity(0.8),
                child: Padding(
                  padding: const EdgeInsets.symmetric(horizontal: 8.0, vertical: 15),
                  child: GNav(
                    backgroundColor: Colors.transparent,
                    color: Color.fromARGB(255, 179, 2, 2),
                    activeColor: Color.fromARGB(255, 179, 2, 2),
                    tabBackgroundColor: Color.fromARGB(92, 27, 0, 0),
                    gap: 8,
                    onTabChange: (index) {
                      setState(() {
                        _selectedIndex = index;
                      });
                    },
                    padding: EdgeInsets.all(8),
                    tabs: [
                      GButton(
                        icon: Icons.book,
                        text: 'Sobre',
                      ),
                      GButton(
                        icon: Icons.person_4_sharp,
                        text: 'Personagens',
                      ),
                      GButton(
                        icon: Icons.bookmark,
                        text: 'Poderes',
                      ),
                      GButton(
                        icon: Icons.question_answer,
                        text: 'Dicas',
                      ),
                    ],
                  ),
                ),
              ),
            ),
          ],
        ),
      ),
    );
  }
```
<p>Nesse código está a imagem que será utilizada no fundo das telas, junto com o design da barra de navegação na parte inferior. Ela é uma barra que foi feita utilizando o pack do google nav bar, que foi adicionado dentro do arquivo "pubspec.yaml".</p>

## Tela de sobre
```Dart
Widget build(BuildContext context) {
    return SafeArea(
      bottom: false,
      child: SingleChildScrollView(
        child: Center(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              SizedBox(height: 20),
              Text(
                'Sobre',
                style: TextStyle(
                  fontSize: 50,
                  fontWeight: FontWeight.bold,
                  color: Color.fromARGB(255, 240, 176, 0),
                ),
              ),
              SizedBox(height: 20),
              Image(
                image: NetworkImage('img/imgsobre.png'),
                height: 320,
                width: 320,
              ),
              SizedBox(height: 10),
              Container(
                width: 350,
                height: 270,
                padding: EdgeInsets.all(20),
                decoration: BoxDecoration(
                  color: Color.fromARGB(146, 0, 0, 0),
                  borderRadius: BorderRadius.circular(30),
                ),
                child: Text(
                  'Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry\'s standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing',
                  textAlign: TextAlign.center,
                  style: TextStyle(
                    fontSize: 15,
                    color: Colors.white,
                  ),
                ),
              ),
              SizedBox(height: 100),
            ],
          ),
        ),
      ),
    );
  }
```

<p>É uma tela simples que irá falar um pouco sobre o jogo, nela tem apenas um título, uma imagem e um texto, tudo isso centralizado e organizado dentro de uma coluna. A página também possui um sistema de rolagem para cima e para baixo, na qual é tudo que está entre "child: SingleChildScrollView". Nos textos foram alterados apenas o tamanho da fonte (fontSize), cor do texto (color), alinhamento (textAlign) e a grossura do texto (fontWeight), os que não são títulos estão dentro de um container com a cor preta meio transparente e com bordas arredondadas. Já nas imagens foram alteradas apenas sua largura e altura. Todos os elementos possuem acima o código "SizedBox()" que é responsável por dar um espaçamento verticalmente entre eles.</p>
<div align="center">

![telasobre](https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/b1a78592-9417-408c-8e4f-a5f7a0a3a286)

</div>

## Tela dos personagens
<p>É a tela mais complexa pelo fato de possuir um carrosel nas imagens, que a cada vez que é rolado para o lado, ela é trocada junto com o texto que tem logo abaixo. Ao clicar na imagem, o usuário será direcionado para outras telas.</p>
<div align="center">

![telapersos1](https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/cbf3fc44-88be-4a91-bdd8-b5cad70bef3a)

</div>

```Dart
final List<String> _images = [
    'img/imgperso.png',
    'img/imgpersoman.png',
  ];

  final List<String> _texts = [
    'Eri Kasamoto',
    'Marco Rossi',
  ];
```
<p>Esse código cria uma lista para as imagens e textos que serão utilizadas no carrosel.</p>

```Dart
CarouselSlider(
                options: CarouselOptions(
                  height: 400.0,
                  enlargeCenterPage: true,
                  autoPlay: true,
                  aspectRatio: 16 / 9,
                  autoPlayCurve: Curves.fastOutSlowIn,
                  enableInfiniteScroll: true,
                  autoPlayAnimationDuration: Duration(milliseconds: 800),
                  viewportFraction: 0.8,
                  onPageChanged: (index, reason) {
                    setState(() {
                      _currentImageIndex = index;
                    });
                  },
                ),
                items: _images.asMap().entries.map((entry) {
                  int index = entry.key;
                  String imagePath = entry.value;
                  return GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) {
                            if (index == 0) {
                              return DetalhesPersonagem1Page();
                            } else {
                              return DetalhesPersonagem2Page();
                            }
                          },
                        ),
                      );
                    },
                    child: Image.network(
                      imagePath,
                      fit: BoxFit.cover,
                      height: 400,
                      width: 400,
                    ),
                  );
                }).toList(),
              ),
```
<p>Já aqui está o código responsável por realizar o carrosel, contendo as suas dimensões e manipulação na animação. "DetalhesPersonagem1Page()" e "DetalhesPersonagem2Page()", são as páginas que o usuário será direcionado ao clicar em uma das imagens. Nelas possuem um titulo com o nome do personagem, a imagem do personagem e uma descrição dele.</p>

<div align="center">

![telapersos2](https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/df6803fd-25ce-4140-8a6f-bf93a88afaad)

</div>

## Tela dos poderes
<p>Nessa tela terá a descrição dos poderes que o jogo possui, contendo imagens e as descrições deles. Ela possui os mesmos elementos da tela de sobre, contendo alterações apenas no que está escrito nos títulos e textos, e na imagem.</p>

<div align="center">

![telapoderes](https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/a8913955-b055-4ea5-aab5-1162049b9a2f)

</div>

## Tela de dicas 
<p>Nessa tela terá algumas dicas relacionadas ao jogo, contendo imagem, subtítulo e explicação. Ela possui os mesmos elementos da tela de sobre e da tela de poderes, contendo alterações apenas no que está escrito nos títulos e textos, e na imagem. Além de possuir um subtítulo.</p>

<div align="center">

![teladicas](https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/88d4c7c3-3193-4860-ab1f-2079e388adf3)

</div>

## Vídeo da execução do aplicativo

https://github.com/CauaSilva28/App_MetalSlug/assets/127631052/d8c1bacd-973b-4acb-8f24-d4f4b8b1a9d1

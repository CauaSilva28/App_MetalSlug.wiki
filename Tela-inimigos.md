# Explicação da tela inimigos no aplicativo
Essa tela segue o mesmo padrão da tela de personagens, composta por um título, uma imagem do inimigo e seu nome. A imagem possui um sistema de carrosel, e a cada vez que é rolado para o lado, ela é trocada junto com o nome que tem logo abaixo. Ao clicar na imagem, o usuário será direcionado para outra tela, a que descreve o inimigo.

```Dart

class Personagem {
  final String nome;
  final String imagem;
  final String descricao;
  final String detalhesImagem;

  //Constructor
  Personagem({
    required this.nome,
    required this.imagem,
    required this.descricao,
    required this.detalhesImagem,
  });
}

```

Nessa tela também foi utilizada a classe Personagem, para que facilite o processo de atribuir diferentes objetos mas com o mesmo intuito de layout.

```Dart

final List<Personagem> inimigo = [
    Personagem(
      nome: 'Soldados',
      imagem: 'img/inimigos/soldadoPrincipal.gif',
      descricao: 'Eles são chamados de exército rebelde, que recebem armamento no qual se encaixa em sua função específica. Eles aparecem pilotando tanques, helicópteros e navios de guerra. Muito do humor do jogo vem de como os inimigos se retratam. O jogador os encontra em muitos momentos de lazer: tomando sol, assando comida no fogo ou apenas conversando entre si.',
      detalhesImagem: 'img/inimigos/soldadoGif.gif',
    ),
    Personagem(
      nome: 'Tetsuyuki',
      imagem: 'img/inimigos/tetsuyukiPrincipal.jpg',
      descricao: 'O Tetsuyuki é uma nave de guerra voadora criada pelos Rebeldes para combate, equipada com armaduras e armas pesadas, o que lhe rendeu apelidos como  Castelo Impregnável ,  Mariposa do Inferno e  Titã Marinheiro. Ele é o chefe da missão 1 do jogo.',
      detalhesImagem: 'img/inimigos/tetsuyukiGif.gif',
    ),
    Personagem(
      nome: 'Hairbuster',
      imagem: 'img/inimigos/hairbusterPrincipal.jpg',
      descricao: 'O Hairbuster Riberts é um protótipo de bombardeiro pesado criado pelo Exército Rebelde e é equipado com várias formas de armamentos, como mísseis guiados e bombas saltitantes, tornando-o uma plataforma de armas versátil capaz de se ajustar rapidamente à situação. Ele é o chefe da missão 2 do jogo',
      detalhesImagem: 'img/inimigos/hairbusterGif.gif',
    ),
    Personagem(
      nome: 'Tani Oh',
      imagem: 'img/inimigos/taniPrincipal.jpg',
      descricao: 'Tani Oh é um protótipo de tanque de artilharia pesada armado com um poderoso canhão de cano duplo capaz de devastar grandes áreas sem muito esforço; esses canhões duplos são possivelmente um canhão elétrico experimental, já que seus tiros são raios leves instantâneos e a torre, em vez de ejetar os invólucros expandidos, descarrega fumaça e calor das aberturas em sua parte traseira. Ele também é equipado com duas torres de cada lado, ambas com uma minigun e um lançador de minas, para cobrir o tanque em curto alcance. Ele é o chefe da missão 3 do jogo',
      detalhesImagem: 'img/inimigos/taniGif.gif',
    ),
    Personagem(
      nome: 'Shoe & Karn',
      imagem: 'img/inimigos/shoePrincipal.jpg',
      descricao: 'Shoe & Karn são um par de tanques superpesados ​​criados pelo Exército Rebelde para missões cooperativas. Cada um deles é armado com um canhão montado na torre principal, duas torres de sub-canhão na frente e um lançador de mísseis na parte traseira. Duas escotilhas montadas nas laterais permitem que os soldados ajudem a defender o tanque também, geralmente com bazucas ou lançadores de foguetes. Ele é o chefe da missão 4 do jogo',
      detalhesImagem: 'img/inimigos/shoeGif.gif',
    ),
    Personagem(
      nome: 'Iron Nokana',
      imagem: 'img/inimigos/ironPrincipal.jpg',
      descricao: 'O Iron Nokana é um grande veículo de combate blindado multiuso criado pelo Exército Rebelde . Seu poder de fogo é concentrado na frente, com uma torre de canhão e lançador de mísseis na parte superior e um lança-chamas escondido na parte inferior. Para compensar a falta de poder de fogo na parte traseira, um Girida-O é montado em suas costas. Ele é o chefe da missão 5 do jogo',
      detalhesImagem: 'img/inimigos/ironGif.gif',
    ),
    Personagem(
      nome: 'Hi-Do',
      imagem: 'img/inimigos/hiPrincipal.jpg',
      descricao: 'O Hi-Do é um helicóptero de rotor duplo usado por Donald Morden , que também é usado para transportar VIPs. Projetado para fins de teste, ele tem blindagem pesada e é equipado com várias armas, tornando-o uma embarcação de combate versátil. Ele é o chefe da missão final do jogo',
      detalhesImagem: 'img/inimigos/hiGif.gif',
    ),
  ];

```

Aqui declaramos a lista com os atributos de cada classe do personagem, sendo um total de 7.

```Dart

Widget build(BuildContext context) {
    return SafeArea(
      bottom: false,
      child: SingleChildScrollView(
        child: Center(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              const SizedBox(height: 20),
              const Image(
                image: AssetImage('img/tituloInimigos.png'),
                height:80,
                fit: BoxFit.contain,
              ),
              const SizedBox(height: 100),
              CarouselSlider(
                options: CarouselOptions(
                  height: 350.0,
                  enlargeCenterPage: true,
                  autoPlay: true,
                  aspectRatio: 16 / 9,
                  autoPlayCurve: Curves.fastOutSlowIn,
                  enableInfiniteScroll: true,
                  autoPlayAnimationDuration: const Duration(milliseconds: 2000),
                  viewportFraction: 0.8,
                  onPageChanged: (index, reason) {
                    setState(() {
                      _currentImageIndex = index;
                    });
                  },
                ),
                items: inimigo.asMap().entries.map((entry) {
                  Personagem inimigo = entry.value;
                  return GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) {
                              return DetalhesInimigoPage(inimigo: inimigo);
                          },
                        ),
                      );
                    },
                    child: Image.network(
                      inimigo.imagem,
                      fit: BoxFit.cover,
                      height: 100,
                      width: 350,
                    ),
                  );
                }).toList(),
              ),
              const SizedBox(height: 100),
              SizedBox(
                width: 350,
                child: Text(
                  inimigo[_currentImageIndex].nome,
                  textAlign: TextAlign.center,
                  style: const TextStyle(
                    fontSize: 45,
                    color: Colors.white,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ),
              const SizedBox(height: 100),
            ],
          ),
        ),
      ),
    );
  }
}

```

Nessa primeira tela, temos os elementos organizados dentro de um sistema de scroll e uma coluna centralizado. Dentro do sistema de carrossel possui apenas a imagem do inimigo. Após o fim do carrosel temos o código "items: inimigo.asMap().entries.map((entry)", e tudo que estiver dentro dele vão ser os elementos que irão se repetir na tela de acordo com as definições atribuídas na lista da classe. Onde estiver inimigo.imagem, irá ser substituído pelas imagens colocadas na lista, mesma coisa com inimigo.nome, inimigo.descricao e inimigo.detalhesImagem.

![tela1inimigos](https://github.com/user-attachments/assets/aba0fba2-1f09-4aba-bd37-ab288e179123)

```Dart

class DetalhesInimigoPage extends StatelessWidget {
  final Personagem inimigo;

  const DetalhesInimigoPage({super.key, required this.inimigo});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(
          inimigo.nome,
          style: const TextStyle(
            color: Color.fromARGB(255, 179, 2, 2),
            fontWeight: FontWeight.bold,
          ),
        ),
        backgroundColor: Colors.black,
      ),
      body: Stack(
        children: [
          Container(
            decoration: const BoxDecoration(
              image: DecorationImage(
                image: AssetImage('img/fundo.jpg'),
                fit: BoxFit.cover,
              ),
            ),
          ),
          SingleChildScrollView(
            child: Center(
              child: Column(
                mainAxisAlignment: MainAxisAlignment.center,
                crossAxisAlignment: CrossAxisAlignment.center,
                children: [
                  const SizedBox(height: 100),
                  Image(
                    image: AssetImage(inimigo.detalhesImagem),
                    fit: BoxFit.fill,
                    height: 200,
                  ),
                  const SizedBox(height: 40),
                  Text(
                    inimigo.nome,
                    style: const TextStyle(
                      fontSize: 35,
                      fontWeight: FontWeight.bold,
                      color: Colors.white,
                    ),
                  ),
                  const SizedBox(height: 40),
                  Container(
                    width: 450,
                    padding: const EdgeInsets.all(20),
                    decoration: BoxDecoration(
                      color: const Color.fromARGB(146, 0, 0, 0),
                      borderRadius: BorderRadius.circular(30),
                    ),
                    child: Text(
                      inimigo.descricao,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        fontSize: 16,
                        color: Colors.white,
                      ),
                    ),
                  ),
                  const SizedBox(height: 20),
                ],
              ),
            ),
          ),
        ],
      ),
    );
  }
}

```

Essa é a segunda tela, contendo a descrição e um gif do inimigo. Ela abre quando o usuário clica na imagem do inimigo no carrosel. Nessa tela é utilizada a mesma lógica da outra, porém, possui uma AppBar com o nome do inimigo e uma seta responsável por voltar para a primeira tela. 

![tela2inimigos](https://github.com/user-attachments/assets/21e1609f-78a1-481e-97ac-e2d8fa14a852)

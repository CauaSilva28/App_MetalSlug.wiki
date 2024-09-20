# Explicação da tela personagens no aplicativo
É uma tela composta por um título, uma imagem do personagem e seu nome. A imagem possui um sistema de carrosel, e a cada vez que é rolado para o lado, ela é trocada junto com o nome do personagem que tem logo abaixo. Ao clicar na imagem, o usuário será direcionado para outra tela, a que descreve o personagem.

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

Aqui temos a classe personagem, ela foi utilizada na tela de explicação dos personagens para que facilite o processo de atribuir diferentes objetos mas com o mesmo intuito de layout.

```Dart

final List<Personagem> _personagens = [
    Personagem(
      nome: 'Marco Rossi',
      imagem: 'img/personagens/marcoPrincipal.png',
      descricao: 'Marco Rossi é o personagem principal de Metal Slug: Super Vehicle-001. Como líder do esquadrão Peregrine Falcon, Marco é conhecido por sua coragem e habilidades de combate excepcionais. Com seu icônico uniforme militar e bandana, ele enfrenta as forças do General Morden com determinação, utilizando uma variedade de armas e veículos, incluindo o lendário tanque Metal Slug. Marco é um herói clássico dos jogos de ação, representando o espírito indomável dos soldados na luta pela liberdade e pela justiça.',
      detalhesImagem: 'img/personagens/marcoRossi.gif',
    ),
    Personagem(
      nome: 'Tarma Roving',
      imagem: 'img/personagens/tarmaPrincipal.png',
      descricao: 'Companheiro de Marco Rossi, Tarma é um especialista em armas e explosivos, trazendo um estilo de combate explosivo e preciso para a equipe. Seu uniforme de combate e seu distintivo capacete o tornam um ícone reconhecível. Com habilidades notáveis em manuseio de armamentos e veículos pesados, Tarma complementa perfeitamente a equipe com sua experiência e destreza em batalhas intensas. Juntos, Marco e Tarma enfrentam os desafios mais implacáveis para garantir a vitória e a paz.',
      detalhesImagem: 'img/personagens/tarma.gif',
    ),
    Personagem(
      nome: 'Hyakutaro Ichimonji',
      imagem: 'img/personagens/hyuntaroPrincipal.png',
      descricao: 'Hyntaro Ichimonji é um personagem recorrente do jogo. em cenas de combate, ele pode aparecer aleatoriamente durante a cena. Se os jogadores resgatarem ele, ele fornece um dos Artefatos do jogo para que os jogadores usam. Caso queiram usar ele como ajudante, Hyuntaro é um Ajudante Lutador e Familiar.',
      detalhesImagem: 'img/personagens/hyuntaro.gif',
    ),
  ];

```

Aqui declaramos a lista com os atributos de cada classe do personagem, sendo um total de 3.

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
                image: AssetImage('img/tituloPersonagem.png'),
                height:80,
                fit: BoxFit.contain,
              ),
              const SizedBox(height: 50),
              CarouselSlider(
                options: CarouselOptions(
                  height: 500.0,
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
                items: _personagens.asMap().entries.map((entry) {
                  Personagem personagem = entry.value;
                  return GestureDetector(
                    onTap: () {
                      Navigator.push(
                        context,
                        MaterialPageRoute(
                          builder: (context) {
                              return DetalhesPersonagemPage(personagem: personagem);
                          },
                        ),
                      );
                    },
                    child: Image.asset(
                      personagem.imagem,
                      fit: BoxFit.cover,
                      height: 250,
                    ),
                  );
                }).toList(),
              ),
              const SizedBox(height: 50),
              SizedBox(
                width: 350,
                child: Text(
                  _personagens[_currentImageIndex].nome,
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

Nessa primeira tela, temos os elementos organizados dentro de um sistema de scroll e uma coluna centralizado. Dentro do sistema de carrossel possui apenas a imagem do personagem. Após o fim do carrosel temos o código "items: _personagens.asMap().entries.map((entry)", e tudo que estiver dentro dele vão ser os elementos que irão se repetir na tela de acordo com as definições atribuídas na lista da classe. Onde estiver personagem.imagem, irá ser substituído pelas imagens colocadas na lista, mesma coisa com personagem.nome, personagem.descricao e personagem.detalhesImagem.

![tela1personagens](https://github.com/user-attachments/assets/39f3df5a-ae1a-4016-96ff-1a693b78f600)

```Dart

class DetalhesPersonagemPage extends StatelessWidget {
  final Personagem personagem;

  const DetalhesPersonagemPage({super.key, required this.personagem});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text(
          personagem.nome,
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
                    image: AssetImage(personagem.detalhesImagem),
                    fit: BoxFit.cover,
                    width: 250,
                  ),
                  const SizedBox(height: 40),
                  Text(
                    personagem.nome,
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
                      personagem.descricao,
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

Essa é a segunda tela, contendo a descrição e um gif do personagem. Ela abre quando o usuário clica na imagem do personagem no carrosel. Nessa tela é utilizada a mesma lógica da outra, porém, possui uma AppBar com o nome do personagem e uma seta responsável por voltar para a primeira tela. 

![tela2personagens](https://github.com/user-attachments/assets/c520643d-2c8c-4fd6-b74b-c24a551539ff)


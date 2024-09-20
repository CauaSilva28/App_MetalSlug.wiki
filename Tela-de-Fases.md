## Desenvolvimento da tela de Fases
Nesta tela, é nos apresentado as 5 fases que o jogo possui de umar forma simples e atrativa para que desperte o interesse no usuário para que ele possa vir querer jogar.

## Tela de Fases
Utilizamos de uma estrutura simples para o design desta tela, apresentando as fases sequêncialmente por uma imagem, seu nome e uma breve descrição sobre o que se trata o cenário.

![image](https://github.com/user-attachments/assets/1285b2fb-7502-4619-9e58-9af136744ada)

## Códigos:
Para o desenvolvimento desta tela, não precisamos de muito, inicialmente declaramos uma classe em um arquivo a parte e o chamamos adicionando assim as informações que desejamos adicionar na página de uma maneira bem mais rápida e limpa.

```Dart
class Fase{
  final String nome;
  final String objetivo;
  final String img;

  // Constructor
  Fase({
    required this.nome,
    required this.objetivo,
    required this.img,
  });
}
```

```Dart
//Temos mais itens dentro desta classe

final List<Fase> fase = [
  Fase(
    nome:'MISSION 1:',
    objetivo: 'Aqui temos uma perfeita apresentação do que iremos ver durante o jogo. Os inimigos, apesar de demonstrarem diferentes padrões de comportamento, são fáceis de ser abatidos por aqueles que possuem alguma experiência no gênero.Um helicóptero se apresenta como subchefe e já temos acesso ao tanque Metal Slug, símbolo da franquia.',
    img: 'img/fases/mission1.jpg',
  ),
]
```

Após isso, começamos a montar o design da tela com base nas nossas preferências, que seriam: imgem, nome da fase e descrição.

```Dart
   Image(
      image: AssetImage(_fase.img),
      fit: BoxFit.cover,
      height: 250,
      width: 400,
   ),

   const SizedBox(height:20),

   Text(
      _fase.nome,
      style: TextStyle(
      fontSize: 20,
      color: Colors.white,
     ),
   ),

   const SizedBox(height:20),

   Container(
      width: 400,
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
      color: const Color.fromARGB(146, 0, 0, 0),
      borderRadius: BorderRadius.circular(15),
   ),

   // ignore: prefer_const_constructors
   child: Text(
      _fase.objetivo,
      textAlign: TextAlign.center,
      style: const TextStyle(
      fontSize: 15,
      color: Colors.white,
      ),
     ),
   ),
```

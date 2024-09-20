## Desenvolvimento da tela de armas
Nesta tela estaremos apresentando as armas mais utilizamos pelos jogadores no game

## Design
Apresentamos estas informações de maneira simples e eficaz, mostrando ao usuário o nome da arma/habilidade, seu icone no jogo, uma breve descrição sobre o que ele faz, e um pequeno gif para demonstrar a habilidade

![image](https://github.com/user-attachments/assets/5f8808a1-ed49-406d-81fb-b89ddac8df12)

## Códigos

Aqui criamos uma classe para acessar os atributos de cada arma que utilizamos, como seu nome, imagem, gif e descrição

```Dart
class Poder{
  final String nome;
  final String descricao;
  final String imgIcone;
  final String imgArma;

  // Constructor
  Poder({
    required this.nome,
    required this.descricao,
    required this.imgIcone,
    required this.imgArma,
  });
}
```

```Dart
final List<Poder> poder = [
  Poder(
    nome: 'Heavy Machine Gun',
    descricao: 'A Heavy Machine Gun ( HMG ) é a principal arma especial do jogo. Essas caixas são fáceis de encontrar, e os cartuchos FMJ de 7,62 mm nelas se encaixam na maioria das armas automáticas utilizadas no campo de batalha. Ela tem o mesmo poder de fogo de uma arma de mão comum, mas sua alta taxa de tiro compensa, tornando essa arma uma das mais mortais de todas.',
    imgIcone: 'img/armas/arma1.png',
    imgArma: 'img/armas/arma1gif.gif',
  ),
```

Netsa parte do código já partimos para a estrutura em si, onde adicionamos o nome da arma (utilizando nossa classe), a sua imagem, descrição e seu pequeno gif
```Dart
   Column(         
      children: poder.map((poder) {
      return Column(
      children: [
      const SizedBox(height: 30),
   Text(
      poder.nome,
      style: const TextStyle(
      fontSize: 35,
      fontWeight:FontWeight.w900, 
      color: Colors.white,
      ),
   ),
   const SizedBox(height: 30),
   Image(
      image: AssetImage(poder.imgIcone),
      fit: BoxFit.cover,
      height: 200,
      width: 200,
   ),
   const SizedBox(height: 30),
   Container(
      width: 400,
      padding: const EdgeInsets.all(20),
      decoration: BoxDecoration(
      color: const Color.fromARGB(146, 0, 0, 0),
      borderRadius: BorderRadius.circular(30),
   ),
   child: Text(
      poder.descricao,
      textAlign: TextAlign.center,
      style: const TextStyle(
      fontSize: 15,
      color: Colors.white,
      ),
     ),
   ),
   const SizedBox(height: 80),
   Image(
      image: AssetImage(poder.imgArma),
      fit: BoxFit.cover,
      width:400,
   ),
   const SizedBox(height: 100),
],
);
```

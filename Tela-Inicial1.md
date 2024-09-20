## Desenvolvimento da tela Inicial
Nesta teal damos uma pequena introdução ao usuário sobre o que se trata o jogo, com imagens e descrições que despertem a sua curiosidade

![image](https://github.com/user-attachments/assets/296c4d0d-8125-41f4-87db-a980bd9a48d7)

![image](https://github.com/user-attachments/assets/f763a45f-3fc5-48c3-b6cd-efffeb47617f)

## Códigos

```Dart
   const Image(
      image: AssetImage('img/tituloHome.png'),
      height:80,
      fit: BoxFit.contain,
   ),
   const SizedBox(height: 40),
   Padding(
      padding: const EdgeInsets.symmetric(horizontal: 10.0),
      child: Row(
         mainAxisAlignment: MainAxisAlignment.center,
   children: [ 
   const Image(
      image: AssetImage('img/imgsobre.png'),
      height: 235,
      width: 235,
      fit: BoxFit.contain,
   ),
                    
   const SizedBox(width: 5), // Espaçamento entre a imagem e o texto
   Expanded(
      flex: 1,
      child: Container(
      padding: const EdgeInsets.all(15),
      decoration: BoxDecoration(
      color: const Color.fromARGB(129, 0, 0, 0),
      borderRadius: BorderRadius.circular(30),
   ),
   child: const Center(
   child: Text(
      'Metal Slug é uma série de jogos de tiro estilo plataforma (Shoot em up) desenvolvido pela SNK, inicialmente lançados para arcade. Os jogos da série geralmente lidam com a luta contra o exército do general Morden e também contra extraterrestres.',
      textAlign: TextAlign.justify,
      style: TextStyle(
      fontSize: 14,
      color: Colors.white,
   ),
),
```
Neste código adicionamos uma imagem bem demonstrativa e logo ao lado, um container e dentro dele uma caixa de texto dando uma breve explicação ao conteúdo.

```Dart
   const Padding(
      padding: EdgeInsets.symmetric(horizontal: 10.0),
   child: Row(
      mainAxisAlignment: MainAxisAlignment.center,
   children: [
   Image(
      image: AssetImage('img/imgsobre_metal2.png'),
      width: 230,
      fit: BoxFit.contain,
   ),
                    
   SizedBox(width: 10),

   Image(
      image: AssetImage('img/imgsobre_metal3.png'),
      width: 230,
      fit: BoxFit.contain,
      ),                   
   ]
),
),
```
Já nesta parte do código optamos por colocar duas imagens em uma mesma linha para que o usuário tenha mais dimensões sobre o assunto a ser trabalhado


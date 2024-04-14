Primeiro será falado os widgets que serão utilizados nas telas e no final a explicação deles.

# Tela de carregamento
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/69f493a4-a057-4c5f-a16d-4204431b1542)

Na tela de carregamento o widget que será utilizado é o de “Image” para a logo no centro da tela e o layout “Center” para centralizar a imagem. Na imagem de fundo será o widget “Container” e “Image”, isso para todas as outras telas.

# Tela inicial
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/825f4024-7b54-41ec-a57e-42eba9fa19db)

Na tela inicial os widgets que serão utilizados são o de “BottomNavigationBar” e “Text” na parte de baixo, junto com “Text” para o título principal, abaixo uma “Image”, e por fim um “Text” novamente para falar sobre o jogo. Foram utilizados diferentes widgets de layout para organizar os elementos na tela, como o “Container”.

# Tela de poderes
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/851b6e50-9aca-47f8-a478-c7c4357438cf)

Na tela de poderes, se repetiram os widgets utilizados na tela inicial, mas terá uma opção de rolagem para passar as imagens e o texto dos poderes para o lado, o widget que fará isso será o PageView e o GestureDetector.

# Telas de personagem
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/ffe9da03-bf23-41b0-ac44-47926d40cdb4) 
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/bb532ffe-3ea6-4ffc-b2c0-72120430d6ec)

Na primeira tela é onde o usuário escolherá o personagem para saber suas informações, nela também foram utilizados widgets de “Image”, “Text”, “BottomNavigationBar” e os de layout, também terá a ação de rolar as imagens para o lado. Ao clicar em um personagem, abrirá a outra tela, para isso foi utilizado o widget “GestureDetector”. Essa outra tela possui os mesmos widgets, mas não terá a área de navegação na parte de baixo, apenas um botão no canto superior esquerdo para voltar na tela que mostra os personagens.

# Tela de dicas
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/049bf0c4-401c-4fe8-96fb-769ef2c6458c)

A tela de dicas usará os mesmos widgets que a tela inicial (Text, Image, BottomNavigationBar e os de layout).

# Explicação dos widgets
## BottomNavigationBar 
É usado para criar uma barra de navegação na parte inferior de um aplicativo.

**Parâmetros:**

* **items:** Uma lista de objetos BottomNavigationBarItem que define os itens da barra de navegação. Cada item geralmente contém um ícone e um rótulo.

* **onTap:** Uma função de retorno de chamada que é chamada quando um item da barra de navegação é tocado pelo usuário. Você pode usar isso para atualizar o estado do aplicativo ou navegar para uma tela diferente.

* **backgroundColor:** A cor de fundo da barra de navegação.

* **fixedColor:** A cor do ícone e do rótulo do item ativo na barra de navegação.

* **type:** O tipo de barra de navegação a ser exibido. Pode ser BottomNavigationBarType.fixed para exibir todos os itens mesmo se houver muitos, ou BottomNavigationBarType.shifting para alternar a cor do item selecionado.


## GestureDetector
Detecta toques do usuário em widgets filho e pode executar ações com base nesses toques. Por exemplo, na nossa aplicação tiveram elementos que ao clicar, abria outra tela, como nos personagens.

**Parâmetros:**

* **onTap:** Uma função de retorno de chamada chamada quando o usuário toca no widget.

* **onHorizontalDragStart:** Uma função de retorno de chamada chamada quando o usuário inicia um gesto de arrastar horizontalmente.

* **onHorizontalDragUpdate:** Uma função de retorno de chamada chamada quando o usuário atualiza um gesto de arrastar horizontalmente.

* **child:** O widget filho que responderá aos gestos detectados pelo GestureDetector.


## Container 
É um widget versátil usado para layout, estilo e posicionamento de outros widgets. Ele é comumente usado para envolver outros widgets e aplicar decorações, como cor de fundo, bordas, preenchimento e margens. Além disso, o Container pode ser usado para controlar o tamanho, a altura e a largura do widget filho

**Parâmetros:**

* **alignment:** Define a posição do conteúdo dentro do contêiner. Pode ser Alignment.topLeft, Alignment.center, Alignment.bottomRight, entre outros.

* **padding:** Define o espaçamento interno do contêiner em todos os lados.

* **margin:** Define o espaçamento externo do contêiner em todos os lados.

* **color:** Define a cor de fundo do contêiner.

* **decoration:** Define a decoração do contêiner, como cor de fundo, borda, sombra, entre outros.

* **width:** Define a largura do contêiner.

* **height:** Define a altura do contêiner.

* **transform:** Aplica uma transformação ao contêiner, como rotação, escala ou translação.


## Text
Usado para exibir texto formatado na tela. Ele permite personalizar várias propriedades do texto, como fonte, tamanho, cor e alinhamento.

**Parâmetros:**
* **data:** O texto a ser exibido. Pode ser uma string simples ou um objeto String.

* **style:** Um objeto TextStyle que define o estilo de texto, incluindo propriedades como tamanho da fonte, cor, estilo (negrito, itálico) e outros.

* **textAlign:** Define o alinhamento do texto dentro do espaço alocado para ele. Pode ser TextAlign.left, TextAlign.center, TextAlign.right ou TextAlign.justify.

* **overflow:** Como o excesso visual deve ser tratado.


## Image
É usado para exibir imagens na interface do aplicativo. Ele suporta diferentes formatos de imagem, como PNG, JPEG, GIF e outros.

**Parâmetros:**

* **Image.asset:** Isso abre uma imagem que está no diretório do projeto

* **Alignment:** Para alinhar a imagem dentro de seus limites.

* **Height:** Da a altura da imagem em pixeis.

* **Width:** Da a largura da imagem em pixeis.


## PageView
É necessário para implementar uma lista rolável que mostra as imagens em forma de lista.

**Parâmetros:** 

* **itemCount:** Numero de imagnes dentro do carrossel.

* **pageSnapping:** Para tornar um carrossel infinito.

* **controller:** Permite manipular qual página está visível em um PageView

* **onPageChanged:** Retorna os valores que forem alterados.

* **setState:** Assinatura para os retornos de informações.

* **activePage:** Indica qual página está ativa no momento.


## ButtonBar 
Para criar o menu.

**Parâmetros:** 

* **alignment:** Este parâmetro define o alinhamento horizontal dos botões dentro da ButtonBar.

* **buttonHeight:** Este parâmetro define a altura dos botões na ButtonBar. Se definido, todos os botões terão a mesma altura.

* **buttonMinWidth:** Este parâmetro define a largura mínima dos botões na ButtonBar. Se definido, garante que todos os botões tenham pelo menos essa largura.

* **buttonPadding:** Este parâmetro define o preenchimento interno dos botões na ButtonBar.

* **children:** Este parâmetro é uma lista de widgets que representam os botões na ButtonBar.
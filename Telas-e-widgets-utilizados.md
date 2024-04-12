## Tela de carregamento
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/69f493a4-a057-4c5f-a16d-4204431b1542)

Na tela de carregamento o widget que será utilizado é o de “Image” para a logo no centro da tela e o layout “Center” para centralizar a imagem. Na imagem de fundo será o widget “Container” e “Image”, isso para todas as outras telas.

## Tela inicial
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/825f4024-7b54-41ec-a57e-42eba9fa19db)

Na tela inicial os widgets que serão utilizados são o de “BottomNavigationBar” e “Text” na parte de baixo, junto com “Text” para o título principal, abaixo uma “Image”, e por fim um “Text” novamente para falar sobre o jogo. Foram utilizados diferentes widgets de layout para organizar os elementos na tela, como o “Container” e “Align”.

## Tela de poderes
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/851b6e50-9aca-47f8-a478-c7c4357438cf)

Na tela de poderes, se repetiram os widgets utilizados na tela inicial, mas terá uma opção de rolagem para passar as imagens dos poderes para o lado, ao passar o texto referente ao poder mudará.

## Telas de personagem
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/ffe9da03-bf23-41b0-ac44-47926d40cdb4) 
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/bb532ffe-3ea6-4ffc-b2c0-72120430d6ec)

Na primeira tela é onde o usuário escolherá o personagem para saber suas informações, nela também foram utilizados widgets de “Image”, “Text”, “BottomNavigationBar” e os de layout, também terá a ação de rolar as imagens para o lado. Ao clicar em um personagem, abrirá a outra tela, para isso foi utilizado o widget “GestureDetector”. Essa outra tela possui os mesmos widgets, mas não terá a área de navegação na parte de baixo, apenas um botão no canto superior esquerdo para voltar na tela que mostra os personagens.

## Tela de dicas
![image](https://github.com/CauaSilva28/PrototipoDeAplicativoJogo/assets/127631052/049bf0c4-401c-4fe8-96fb-769ef2c6458c)

A tela de dicas usará os mesmos widgets que a tela inicial (Text, Image, BottomNavigationBar e os de layout).

## Explicação dos widgets
* **BottomNavigationBar:** É usado para criar uma barra de navegação na parte inferior de um aplicativo.

* **GestureDetector:** Detecta toques do usuário em widgets filho e pode executar ações com base nesses toques. Por exemplo, na nossa aplicação tiveram elementos que ao clicar, abria outra tela, como nos personagens.

* **Container:** É um widget versátil usado para layout, estilo e posicionamento de outros widgets. Ele é comumente usado para envolver outros widgets e aplicar decorações, como cor de fundo, bordas, preenchimento e margens. Além disso, o Container pode ser usado para controlar o tamanho, a altura e a largura do widget filho

* **Align:** É usado para alinhar seu filho dentro de um container ou outro widget. Ele permite controlar o posicionamento e o alinhamento do filho de forma flexível, incluindo alinhamento horizontal e vertical.

* **Text:** Usado para exibir texto formatado na tela. Ele permite personalizar várias propriedades do texto, como fonte, tamanho, cor e alinhamento.

# Carrossel

* **Image:** É usado para exibir imagens na interface do aplicativo. Ele suporta diferentes formatos de imagem, como PNG, JPEG, GIF e outros.

Parâmetros:

**Image.asset:** Isso abre uma imagem que está no diretório do projeto

**Alignment:** Para alinhar a imagem dentro de seus limites.

**Height:** Da a altura da imagem em pixeis.

**Width:** Da a largura da imagem em pixeis.

* **PageView:** É necessário para implementar uma lista rolável que mostra as imagens em forma de lista.

**Parâmetros:** 

**itemCount:** Numero de imagnes dentro do carrossel.

**pageSnapping:** Para tornar um carrossel infinito.

**controller:** Permite manipular qual página está visível em um PageView

**onPageChanged:** Retorna os valores que forem alterados.

**setState:** Assinatura para os retornos de informações.

**activePage:** 


* **itemBuilder:** Chamado quando o botão é pressionado para mostrar as outras imagens.

**Parâmetros:** 

**margin:** Margem ao redor do conteúdo do carrossel

**child:** As imagnes do carrossel


## Menu

* **ButtonBar:** Para criar o menu.

**Parâmetros:** 

alignment:

buttonHeight:

buttonMinWidth:

buttonPadding:

children
## Navegando para Tela de Repositorios
Agora iremos começar a desenvolver nossa tela que mostrara os repositórios do usuárioq ue selecionarmos na tela anterior. Para isso ainda no arquivo `_home.dart_` iremos fazer a chamada da API com o retorno dos repositórios e enviaremos para a outra tela como parâmetro.
![](https://i.ibb.co/5L3Xb7J/19.png)
Após você inserir os códigos como na imagem acima ainda não funcionara pois ainda temos que configurar pequenas coisas no arquivo _repositories.dart_ e importar no _home.dart_, e depois inserir o Scaffold como ja fizemos na tela anterior.
![](https://i.ibb.co/XWVxpLH/20.png)

## ListView.builder
Agora ao invés de usarmos o Gridview para mostrar os repositórios, usaremos ListView.builder que servirá para listagem dos nossos repositórios colocando-os um abaixo do outro através de Cards.
![](https://i.ibb.co/cLWHsKs/21.png)

Agora iremos criar nosso Widget como na tela anterior, que será o conteúdo de cada Card que sera renderizado.
![](https://i.ibb.co/C10J97Z/22.png)
E chamaremos ele no lugar do container() do nosso Listview.
![](https://i.ibb.co/Krrnwr2/23.png)

### Resultado Esperado
![](https://i.ibb.co/GxDYV7F/24.jpg)

## Url Launcher
Agora para finalizar nossa tela, implantaremos o método de abrir o navegador na página do repositório selecionado. Para isso teremos que importar a nossa última biblioteca configurada no inicio do App que é `_import 'package:url_launcher/url_launcher.dart';_` e criar o método abaixo.

![](https://i.ibb.co/px0KB3B/25.png)

E chama-lo no evento de on-tap do Widget InkWell.
![](https://i.ibb.co/WxjytP5/26.png)
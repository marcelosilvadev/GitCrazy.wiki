## pubspec.yml
Neste arquivo de seu projeto é onde você informara as bibliotecas que serão utilizados durante seu desenvolvimento. Para esse projeto iremos estar utilizando duas bibliotecas:
* `http: ^0.12.0`          [Lib responsavel por  fazer requisiçoes HTTP](https://pub.dev/packages/http);
* `url_launcher: ^5.0.2`   [Lib responsavel por abrir links no navegador](https://pub.dev/packages/url_launcher); 

&nbsp;
Todas essas bibliotecas estão disponíveis no [pub.dev](https://pub.dev/) com a sua documentação de instalação e utilização.
Após a importação, clique em **_Packages Get_** para importar todas as biblioteca sinseridas.

&nbsp;
Obs: Se atente em coloca as bibliotecas dentro de **_dependencies:_** e se está identado corretamente, pois isso pode causar erros na hora da importação.
![](https://i.ibb.co/WpRRn1f/2.png)

## lib/main.dart
Neste arquivo será o nosso arquivo principal de inicialização do projeto. Como padrão do Flutter, após criar um projeto, automaticamente é iniciado um projeto simples de explicação de um app de demonstração, com comentários explicando o que está acontecendo neste código.

&nbsp;
Limpe todos os comentários existentes e deixe o projeto conforme a imagem abaixo.
![](https://i.ibb.co/3pJ3VNh/3.png)

## Criando os arquivos nescessários
Em seu projeto será preciso criar pastas e arquivos para nos ajudar na organização e a criação de telas. Deixe seu diretorio como na imagem abaixo:

&nbsp;
![](https://i.ibb.co/HNFvHG2/4.png)

&nbsp;
No arquivo _**home.dart**_ será o responsável por pesquisar e mostrar usuários do GitHub e _**repositories.dart**_ será o encarregado de mostrar os repositórios do usuário selecionado na tela anterior.








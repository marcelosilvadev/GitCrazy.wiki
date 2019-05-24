## Conteúdo
Nessa página iremos desenvolver o conteúdo da página principal, que conterá uma Appbar com o nome do nosso aplicativo, um campo para pesquisa e uma lista de usuários correspondentes a pesquisa.

## AppBar
Primeiramente iremos importar o `material.dart` que é o cara que permitirá a utilização  dos _Widgets_ do _Material Design_ da Google. E depois criaremos um _Widget_ do Tipo _**StatefulWidget**_ que possui estado para que possamos modificar a tela e recarrega-la com novas alterações. Segue o código na imagem abaixo:

&nbsp;
![](https://i.ibb.co/hR4VWp6/5.png)

&nbsp;
Em seguida iremos criar nossa AppBar que é a parte de cima da tela, junto com o nome da tela.
![](https://i.ibb.co/Db3C6Nk/6.png)

&nbsp;
Para que possamos testar nosso app, é preciso que link a tela _Home_ com a nossa classe _main.dart_, e assim quando o app iniciar ele chamar nossa tela.

&nbsp;
![](https://i.ibb.co/bH7TTJ3/7.png)

&nbsp;
### Resultado Esperado

![](https://i.ibb.co/bKSfNDq/8.jpg)

&nbsp;
## TextField
Agora iremos criar um _TextField_ para que possamos pesquisar os nosos usuários do Git.
![](https://i.ibb.co/fqrZZjT/9.png)
### Resultado Esperado
![](https://i.ibb.co/HGhr5HK/10.jpg)

## GridView.builder & Card
Neste tópico iremos começar a criara nossos _cards_ que serão onde mostrará cada usuário dentro de uma _Grid_.
![](https://i.ibb.co/nmXLMNd/11.png)
### Resultado Esperado
![](https://i.ibb.co/749t437/12.jpg)
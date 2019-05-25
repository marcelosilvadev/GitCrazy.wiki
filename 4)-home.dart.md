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

## Criando um Widget
Para que possamos manter nosso projeto mais organizado e de fácil manutenção, podemos quebrar o projetos em Widgets que nós mesmos criamos. Como por exemplo, iremos transformar a nossa Grid de usuários em um Widget a parte, para que assim o corpo do nosso App fique mais limpo.
![](https://i.ibb.co/DzY0mgp/13.png)

## APIs
Nesse tópicom iremos criar nossos métodos que serão os responsavel pela chamada da API. Um método é para buscar os usuários conforme o nome digitado, e o outro será para buscar os repositórios do usuário selecionado. Teremos que importar funções da nossa primeira Biblioteca importada no início do projeto que é o _**HTTP**_ (`import 'package:http/http.dart' as http;` & `import 'dart:convert';`). O import do dart:convert sera utilizado para converter o retorno da nossa API em forma JSON.
![](https://i.ibb.co/2PCFcBy/14.png)

## FutureBuilder
Chegamos ao ponto mais importante de nossa tela que é a interação do App com as APIs. Neste caso estaremos utilizando o FutureBuilder para realizar essa interação. Esse Widget tem como objetivo receber como um de seus parametros o método que conecta a API, que após ter a resposta que espera, renderiza o que mandarmos ele renderizar, que no nosso caso é a nossa Grid de usuários.
![](https://i.ibb.co/F4jTzxV/15.png)


&nbsp;
### Resultado Esperado
Ao rodar o App ele deve apenas aparecer a Grid após pesquisar algo no TextField e encontrando algun usuário com o nome inserido.
![](https://i.ibb.co/wzTsZdV/16.jpg)
## Finalizando
Agora para que possamos finalizar nossa tela, iremos inserir a informações retornadas na API. Para isso o retorno que esperamos do nosso FutureBuilder é fornecido através do snapshot, que é onde está armazenado todos os dados fornecidos na API, basta apenas caminhar entre a árvore de dados e inserindo o que você precisa.
![](https://i.ibb.co/S7d2MCn/17.png)

### Resultado Esperado
![](https://i.ibb.co/CWn8ytW/18.jpg)
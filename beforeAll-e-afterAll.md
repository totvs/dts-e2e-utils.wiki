Os eventos ```beforeAll``` e ```afterAll``` são facilitadores do Protractor acionados antes e depois das execuções dos testes.

# beforeAll

O ```beforeAll``` é acionado antes das execuções dos testes. Utilizar para preparar e iniciar os testes como:

* efetuar a autenticação no produto;
* iniciar o ```OE Test Agent```;
* criar dados que serão utilizados nos testes; e
* executar o programa que será testado.

# afterAll

O ```afterAll``` é acionado após a execução dos testes, havendo ou não falhas. Utilizar para encerrar os testes como:

* finalizar a tela que foi testada;
* excluir os dados incluídos durante os testes;
* encerrar o ```OE Test Agent```; e
* efetuar logout do produto.
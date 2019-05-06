Com a atualização do ```Datasul Test Agent``` para o ```OE Test Agent``` algumas funcionaliadades foram atualizadas e restrições foram aplicadas visando melhorar a qualidade dos testes e2e.

## ```sendKeys```
O ```sendKeys``` é utilizado para enviar comandos de digitação para campos ```FILL-IN``` ou ```EDITOR```. Além disso, o evento ```ENTRY``` do campo será acionado aplicando o foco da tela no mesmo e permitindo executar o evento ```LEAVE``` do campo anterior.

A execução do ```sendKeys``` para outros tipos de componentes ou para campos desabilitados irá lançar uma exceção durante a execução do teste:

```bash
Failures:
1) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "cod_usuario" is not enabled!
```

## ```select```
O ```select``` é utilizado para selecionar um valor dentro de uma lista de valores de campos ```COMBO-BOX``` ou ```RADIO-SET```. Além disso, o evento ```ENTRY``` do campo será acionado aplicando o foco da tela no mesmo e permitindo executar o evento ```LEAVE``` do campo anterior.

A execução do ```select``` para outros tipos de componentes ou para campos desabilitados irá lançar uma exceção durante a execução do teste:

```bash
Failures:
1) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "cod_usuario" is not enabled!
2) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "cod_usuario" isn't a COMBO-BOX nor a RADIO-SET!
```

## ```check```
O ```check``` é utilizado para marcar ou desmacar um campo de seleção ```TOGGLE-BOX```. Além disso, o evento ```ENTRY``` do campo será acionado aplicando o foco da tela no mesmo e permitindo executar o evento ```LEAVE``` do campo anterior.

A execução do ```check``` para outros tipos de componentes ou para campos desabilitados irá lançar uma exceção durante a execução do teste:

```bash
Failures:
1) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "cod_usuario" is not enabled!
2) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "cod_usuario" isn't a TOGGLE-BOX!
```

## ```choose```
O ```choose``` é utilizado para simular clique em botões. Além disso, o evento ```ENTRY``` do botão será acionado aplicando o foco da tela no mesmo e permitindo executar o evento ```LEAVE``` do campo anterior.

A execução do ```choose``` para botões desabilitados irá lançar uma exceção durante a execução do teste:

```bash
Failures:
1) SEC000AA - Usuários Produto deve alterar um usuário
  Message:
    Failed: Element "bt-add" is not enabled!
```

## ```set('SCREEN-VALUE')``` vs ```sendKeys```
Nunca utilizem o método ```set('SCREEN-VALUE')``` no lugar do ```sendKeys```, pois:

* ```set``` não verifica o tipo de componente e nem se o mesmo está habilitado
* Eventos ```ENTRY``` e ```LEAVE``` do componente não são executados

Utilizar o método ```set``` não é recomendado, pois não representa um teste e2e simulando ações de usuário.

## ```apply('CHOOSE')``` vs ```choose```
Assim como o ```set('SCREEN-VALUE')```, nunca utilizem o método ```apply('CHOOSE')``` no lugar do ```choose```, pois:

* ```apply``` não verifica o tipo de componente e nem se o mesmo está habilitado
* Eventos ```ENTRY``` e ```LEAVE``` do componente não são executados

Utilizar o método ```apply``` não é recomendado, pois não representa um teste e2e simulando ações de usuário.
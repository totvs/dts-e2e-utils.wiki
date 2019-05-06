## Uso de ```expect```
Para que um teste e2e seja válido é necessário que todo ```it``` tenha pelo menos um ```expect```, caso contrário nada será testado durante a execução.

## Validações com ```Promise```
É bastante comum querer utilizar validações simples com ```if``` variáveis com valores retornados pelo Protractor ou pelo ```OE Test Agent```, conforme abaixo:

```typescript
// X Incorreto
function isSuper() {
  const codUsuario = oeAgent.findElement('c_cod_usuario');
  const value = codUsuario.getValue();

  if (value === 'super') {
    console.log('Usuário é super');
  }
}
```

Porém na lógica acima o teste nunca irá entrar na condição, pois tanto o Protractor quanto o ```OE Test Agent``` trabalham com ```Promise```. Portanto a forma de verificar valores deve ser diferente:

```typescript
// ✓ Correto
function isSuper() {
  const codUsuario = oeAgent.findElement('c_cod_usuario');
  codUsuario.getValue().then((value) => {
    if (value === 'super') {
      console.log('Usuário é super');
    }
  });
}
```

## ```async``` e ```await```
```async``` e ```await``` são comandos introduzidos no ES8/ES2017 para o JavaScript. Estes comandos facilitam o uso de ```Promises``` deixano o código mais amigável e inteligível:

```typescript
function async isSuper() {
  const codUsuario = await oeAgent.findElement('c_cod_usuario');
  const value = await codUsuario.getValue();
  
  if (value === 'super') {
    console.log('Usuário é super');
  }
}
```

> É importante que, dentro de uma função ```async```, toda chamada a outra função assícrona seja realizada com ```await```.
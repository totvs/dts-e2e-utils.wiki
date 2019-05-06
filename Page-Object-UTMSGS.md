Page Object genérica que possui métodos utilitários para manipulação de mensagens executadas através da API ```utp/ut-msgs.p```.

![Template CRUD EMS2](https://github.com/totvs/dts-e2e-utils/blob/master/resources/utmsgs.page.1.png?raw=true)

## Métodos

### ```ok```
Clica no botão OK da mensagem.

#### Parâmetros
|Parâmetro|Tipo|Descrição|
|---------|----|---------|
|```title```|```string```|Título da mensagem|
|```timeout```**|```number```|Timeout de espera da mensagem|

** parâmetros opcionais

```typescript
UTMSG.ok('(1)');
```

### ```yes```
Clica no botão para confirmar uma mensagem de pergunta.

```typescript
this.yes('(550)');
```

### ```no```
Clica no botão para confirmar uma mensagem de pergunta.

```typescript
this.no('(550)');
```

### ```delete```
Clica no botão de exclusão.

```typescript
this.delete();
```

### ```modify```
Clica no botão de modificação.

```typescript
this.modify();
```

### ```getMessage```
Retorna uma ```Promise``` com o texto de ajuda da mensagem.

```typescript
let message: string;
this.getMessage('(550)').then((text) => message = text);
```
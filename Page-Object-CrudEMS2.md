Page Object genérica que possui métodos para as principais funcionalidades de um programa que utiliza o template de CRUD EMS2.

```typescript
import { CrudEms2 } from 'totvs-dts-e2e/utils';
export class BTB962AA extends CrudEms2 {}
```

![Template CRUD EMS2](https://github.com/totvs/dts-e2e-utils/blob/master/resources/crudems2.page.1.png?raw=true)

## Métodos

### ```setWindow```
Define a instância do ```OEElement``` da tela de relatório.

#### Parâmetros
|Parâmetro|Tipo|Descrição|
|---------|----|---------|
|```window```|```OEElement```|Instância da tela de relatório retornada pelo ```OE Test Agent```|

```typescript
public wait() {
  const window = oeAgent.waitForWindow('MER010AA');
  this.setWindow(window);
}
```

### ```add```
Clica no botão de inclusão.

```typescript
this.add();
```

### ```copy```
Clica no botão de cópia.

```typescript
this.copy();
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

### ```save```
Clica no botão de salvar as alterações.

```typescript
this.save();
```

### ```cancel```
Clica no botão de cancelar as alterações.

```typescript
this.cancel();
```

### ```undo```
Clica no botão de desfazer as alterações.

```typescript
this.undo();
```

### ```firstItem```
Clica no botão para navegar até o primeiro registro.

```typescript
this.firstItem();
```

### ```previousItem```
Clica no botão para navegar até o registro anterior.

```typescript
this.previousItem();
```

### ```nextItem```
Clica no botão para navegar até o próximo registro.

```typescript
this.nextItem();
```

### ```lastItem```
Clica no botão para navegar até o último registro.

```typescript
this.lastItem();
```

### ```searchItem```
Clica no botão de pesquisa.

```typescript
this.searchItem();
```

### ```goTo```
Clica no botão de Vá Para.

```typescript
this.goTo();
```

### ```exit```
Clica no botão de sair.

```typescript
this.exit();
```

### ```help```
Clica no botão de ajuda.

```typescript
this.help();
```

### ```reports```
Clica no botão de relatórios.

```typescript
this.reports();
```

### ```queries```
Clica no botão de consultas.

```typescript
this.queries();
```
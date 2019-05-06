Page Object genérica que possui métodos para as principais funcionalidades de um programa que utiliza o template de edição de CRUD EMS2.

```typescript
import { CrudEms5Edit } from 'totvs-dts-e2e/utils';
export class MEN007EA extends CrudEms5Edit {}
```

![Template edição CRUD EMS5](https://github.com/totvs/dts-e2e-utils/blob/master/resources/crudems5Edit.page.1.png?raw=true)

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

### ```copy```
Clica no botão de cópia.

```typescript
this.copy();
```

### ```ok```
Clica no botão OK.

```typescript
this.ok();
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

### ```searchItem```
Clica no botão de pesquisa.

```typescript
this.searchItem();
```

### ```help```
Clica no botão de ajuda.

```typescript
this.help();
```
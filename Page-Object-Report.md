Page Object genérica que possui métodos para as principais funcionalidades de um programa que utiliza o template de relatórios.

```typescript
import { Report } from 'totvs-dts-e2e/utils';
export class MER010AA extends Report {}
```

![Template de Relatório](https://github.com/totvs/dts-e2e-utils/blob/master/resources/report.page.1.png?raw=true)
![Template de Relatório](https://github.com/totvs/dts-e2e-utils/blob/master/resources/report.page.2.png?raw=true)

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

### ```selectTab```
Seleciona a aba de "Seleção".

```typescript
this.selectTab();
```

### ```parametersTab```
Seleciona a aba de "Parâmetros".

```typescript
this.parametersTab();
```

### ```printerTab```
Seleciona a aba de "Impressão".

```typescript
this.printerTab();
```

### ```setReportDestination```
Define o valor do campo de destino de emissão do relatório.

|Parâmetro|Tipo|Descrição|
|---------|----|---------|
|```destination```|```Report.Destination```|Destino de emissão|

```typescript
this.setReportTarget(Report.Destination['Arquivo']);
```

### ```setExecutionMode```
Define o valor do campo de modo de execução do relatório.

|Parâmetro|Tipo|Descrição|
|---------|----|---------|
|```mode```|```Report.Mode```|Modo de execução|

```typescript
this.setExecutionMode(Report.Mode['On-Line']);
```

### ```setParametersPage```
Define o valor dos campos de parâmetros de impressão.

|Parâmetro|Tipo|Descrição|
|---------|----|---------|
|```print```|```boolean```|```true``` marca impressão da página de parâmetros|
|```columns```|```Report.Columns```|Número de colunas do relatório|

```typescript
this.setParametersPage(true, Report.Columns['080 colunas']);
```

### ```selectPrinter```
Clica no botão de seleção de impressora.

```typescript
this.selectPrinter();
```

### ```selectFile```
Clica no botão de seleção de arquivo.

```typescript
this.selectFile();
```

### ```execute```
Clica no botão de executar relatório.

```typescript
this.execute();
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
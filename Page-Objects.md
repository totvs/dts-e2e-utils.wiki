De acordo com o [Guia de Estilo Protractor](https://github.com/CarmenPopoviciu/protractor-styleguide#page-objects)

> Page Object é um _design pattern_ amplamente utilizado em automação de testes auxiliando na manuteção dos mesmos e reduzindo a duplicação de código. Page Objects proveem uma API para a tela que está sob o teste e são responsáveis por abstrair os detalhes de implementação de tela dos testes em si.

Algumas das principais vantagens de utilizar Page Objects:

* Facilita a manutenção e o entendimento dos testes; e
* Melhora o reaproveitamento de código evitando duplicações.

Mesmo para testes e2e de telas **Progress OpenEdge** utilizando ```OE Test Agent``` é necessário utilizar Page Object. Criar uma Page Object para cada tela testada, ou seja, para cada arquivo ```.w``` ou ```.p```.

## Exemplos Práticos

```typescript
/**
 * Exemplo de teste de criação de Grupo de Aplicativo
 * sem Page Objects.
 */
import { oeAgent } from 'oe-test-agent';
import { browser } from 'protractor';

describe('MEN007AA - Grupo Aplicativo', () => {
  beforeAll(() => {
    oeAgent.start(browser.params.oeConfig);
    oeAgent.run('men/men007aa.w');
  });

  it('deve criar um novo grupo de aplicativo', () => {
    // Aciona o evento de inclusão.
    const men007aa = oeAgent.waitForWindow('men007aa');
    men007aa.findElement('bt_add1').choose();

    // Informa os dados para inclusão.
    const men007ca = oeAgent.waitForWindow('men007ca');
    men007ca.findElement('cod_grp_aplicat_dtsul').sendKeys('FTT');
    men007ca.findElement('des_grp_aplicat_dtsul').sendKeys('Grupo FND Teste');
    men007ca.findElement('num_seq').sendKeys(90);
    men007ca.findElement('nom_grp_aplicat_dtsul_menu').sendKeys('Grupo Foundation Teste');
    men007ca.findElement('bt_ok').choose();

    // Valida se registro foi incluído.
    // NÃO deve exibir a mensagem "Grupo Aplicativo inexistente".
    men007aa.findElement('cod_grp_aplicat_dtsul').clear().sendKeys('FTT');
    men007aa.findElement('bt_ent_4409').choose();
    expect(oeAgent.windowExists('Warning', 1_000)).toBeFalsy();
  });

  it('deve excluir um grupo de aplicativo', () => {
    const men007aa = oeAgent.waitForWindow('men007aa');
    men007aa.findElement('cod_grp_aplicat_dtsul').clear().sendKeys('FTT');
    men007aa.findElement('bt_ent_4409').choose();

    // Aciona o evento de exclusão.
    men007aa.findElement('bt_era1').choose();
    oeAgent.alertQuestionYes();

    // Fecha a mensagem "Última ocorrência da tabela" se existir.
    oeAgent.windowExists('Warning', 1_000).then((exists) => exists ? oeAgent.alertWarningOK() : true);

    // Valida se registro foi excluído.
    // DEVE exibir a mensagem "Grupo Aplicativo inexistente".
    men007aa.findElement('cod_grp_aplicat_dtsul').clear().sendKeys('FTT');
    men007aa.findElement('bt_ent_4409').choose();
    expect(oeAgent.windowExists('Warning', 1_000)).toBeTruthy();

    // Fecha a mensagem "Grupo Aplicativo inexistente".
    oeAgent.alertWarningOK();
  });

  afterAll(() => {
    const men007aa = oeAgent.waitForWindow('men007aa');
    men007aa.findElement('bt_exi').choose();
    oeAgent.quit();
  });
});
```

O exemplo de teste acima, além de possuir parte da lógica duplicada, o mesmo precisa saber quais os nomes dos campos e botões da tela para efetuar as ações de testes.

Para deixá-lo mais simples e sem duplicação de lógica, será realizado o uso de Page Objects:

```typescript
/**
 * Exemplo de teste de criação de Grupo de Aplicativo
 * com Page Objects.
 */
import { oeAgent } from 'oe-test-agent';
import { browser } from 'protractor';

import { GrpAplicatDtsul } from './GrpAplicatDtsul';
import { MEN0077AA } from './men007aa.pageObject';

describe('MEN007AA - Grupo Aplicativo', () => {
  const men007aa = new MEN0077AA();

  const data = new GrpAplicatDtsul();
  data.codGrpAplicatDtsul = 'FTT';
  data.desGrpAplicatDtsul = 'Grupo FND Teste';
  data.numSeq = 90;
  data.nomGrpAplicatDtsulMenu = 'Grupo Foundation Teste';

  beforeAll(() => {
    oeAgent.start(browser.params.oeConfig);
    oeAgent.run('men/men007aa.w');

    // Aguarda a abertura da tela MEN007AA.
    men007aa.wait();
  });

  it('deve criar um novo grupo de aplicativo', () => {
    // Aciona o evento de inclusão e valida se o mesmo foi incluído.
    men007aa.new(data);
    expect(men007aa.goToOk(data.codGrpAplicatDtsul)).toBeTruthy();
  });

  it('deve excluir um grupo de aplicativo', () => {
    // Aciona o evento de exclusão e valida se o mesmo foi excluído.
    men007aa.remove(data.codGrpAplicatDtsul);
    expect(men007aa.goToOk(data.codGrpAplicatDtsul)).toBeFalsy();
  });

  afterAll(() => {
    men007aa.exit();
    oeAgent.quit();
  });
});
```
Agora utilizando Page Object o teste não possui nenhuma referência a nomes de campos ou botões, ficou muito mais simples e fácil de entender, não é mesmo?

## O que nunca fazer em uma Page Object
Uma Page Object **nunca** deverá conter:
* Testes (```expect```);
* Dados fixos; e
* Métodos grandes e complexos (optar por dividir em métodos menores).
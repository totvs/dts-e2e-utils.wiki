Padronizações são importantes para manter o código fonte com qualidade e inteligível. Tratando-se de testes automatizados algumas padronizações em relação aos ```describe``` e ```it``` são necessárias.

## Nomenclatura
### describe

Para o ```describe``` principal do teste, utilizar o nome da tela testada; e para ```describe``` secundários, o nome da funcionalidade:

```typescript
describe('LOGIN', () => {
  describe('Interno', () => { });
  describe('Externo', () => { });
});
```

```typescript
describe('SEC000AA - Usuários produto', () => {
  describe('Manutenção', () => { });
  describe('Navegação', () => {
    describe('Usuário Comum', () => { });
    describe('Usuário Super', () => { });
  });
});
```

### it

No ```it``` utilizar descrições que são comuns no desenvolvimento de testes e2e web:

* deve (should)
* não deve (shouldn't)
* deve ter (should have)
* não deve ter (shouldn't have)

```typescript
describe('LOGIN', () => {
  describe('Interno', () => {
    it('não deve autenticar usuário com senha expirada', () => {});
    it('não deve autenticar usuário bloqueado', () => {});
  });
  
  describe('Externo', () => {
    it('não deve autenticar usuário bloqueado no AD', () => { });
    it('deve autenticar usuário no domínio selecionado', () => { });
  });
});
```

```typescript
describe('SEC000AA - Usuários produto', () => {
  describe('Manutenção', () => {
    it('deve criar usuário interno', () => { });
    it('deve criar usuário externo', () => { });
  });

  describe('Navegação', () => {
    describe('Usuário Comum', () => {
      it('deve permitir alterar dados do usuário autenticado', () => { });
      it('não deve permitir alterar dados de outros usuários', () => { });
    });

    describe('Usuário Super', () => {
      it('deve permitir alterar dados de outros usuários', () => { });
    });
  });
});
```
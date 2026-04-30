# Padrão de Commits

O projeto usa Conventional Commits com Commitizen.

---

## Como commitar

Sempre use `npm run commit` em vez de `git commit`:

```bash
git add .
npm run commit
```

---

## Ordem de preenchimento

Ao executar o commit, preencha na seguinte ordem:

1. **Tipo** — escolha na lista
2. **Scope** — deixe vazio, pressione Enter
3. **Descrição curta** — frase simples no presente
4. **Descrição longa** — pode pular
5. **Breaking changes** — responda `No`
6. **Issues** — responda `No`

---

## Tipos de commit

| Tipo | Quando usar | Exemplo |
|---|---|---|
| `feat` | Nova funcionalidade | `feat: create home page` |
| `fix` | Correção de bug | `fix: correct filter logic` |
| `style` | Alterações visuais (CSS/SCSS) | `style: update button colors` |
| `refactor` | Reorganização de código | `refactor: move card to components` |
| `docs` | Documentação | `docs: update README` |
| `chore` | Configuração e dependências | `chore: add pinia` |
| `test` | Adicionar ou corrigir testes | `test: add login unit test` |

---

## Boas descrições

✅ feat: criar componente de navbar
✅ fix: corrigir validação de login
✅ style: adicionar variáveis globais scss

❌ `fazendo navbar`
❌ `arrumando bug`
❌ `coisas`

---

## Simplificações adotadas

- Não usar scope
- Não usar breaking changes
- Descrição sempre no presente
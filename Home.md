# Wiki — Portal Cidadão

Documentação técnica de desenvolvimento.

---

## Páginas

- [Guia de Branches](Guia-de-Branches)
- [Padrão de Commits](Padrão-de-Commits)
- [Fluxo de Desenvolvimento](Fluxo-de-Desenvolvimento)
- [Estrutura do Projeto](Estrutura-do-Projeto)
- [Testes](Testes)

---

## Stack

- Vue 3 + Vite
- Sass (SCSS)
- Pinia
- Vue Router
- Vitest + Testing Library

---

## Regras gerais

- Nunca commitar direto em `main` ou `dev`
- Todo código passa por feature branch e Pull Request
- Sempre atualizar `dev` antes de criar uma branch nova
- Usar `npm run commit` em vez de `git commit`
- Usar `rem` em vez de `px` para fontes e espaçamentos
- Dados das políticas sempre importados de `src/data/politicas.js`
- Variáveis de cor e fonte sempre de `src/scss/_variables.scss`
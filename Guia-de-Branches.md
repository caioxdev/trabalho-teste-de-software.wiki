# Guia de Branches

---

## Estrutura

```bash
main
 └── dev
      ├── feature/base-global
      ├── feature/home
      ├── feature/login
      ├── feature/politicas
      ├── feature/detalhes
      ├── feature/orientacoes
      ├── feature/interesses
      ├── feature/gerenciar-politicas
      └── feature/cadastrar-politicas
```

---

## Regra principal

Cada branch representa uma funcionalidade, não uma pessoa.

---

## Branches principais

| Branch | Propósito | Regra |
|---|---|---|
| `main` | Versão estável e final | Nunca commitar direto |
| `dev` | Integração de todas as features | Base para criar features |
| `feature/xxx` | Cada funcionalidade do time | Sai de dev, volta para dev via PR |

---

## Divisão de features

| Prioridade | Branch | O que implementar |
|---|---|---|
| 1 — prioritária | `feature/base-global` | SCSS global, Header (3 variantes), Footer, store/auth.js, router/index.js |
| 2 | `feature/login` | Login.vue com seletor Cidadão/Admin e integração com store/auth.js |
| 3 | `feature/politicas` | Politicas.vue com catálogo, busca e filtros |
| 4 | `feature/home` | Home.vue com hero, chips de categoria e cards em destaque |
| 5 | `feature/detalhes` | Detalhes.vue dinâmico por id, botão de registrar interesse |
| 5 | `feature/orientacoes` | Orientacoes.vue com cards informativos |
| 6 | `feature/interesses` | Interesses.vue com lista de políticas salvas |
| 7 | `feature/gerenciar-politicas` | GerenciarPoliticas.vue com listagem e ações editar/excluir |
| 7 | `feature/cadastrar-politicas` | CadastrarPoliticas.vue com formulário de cadastro |

---

## Importante

A `feature/base-global` deve ser concluída **antes** de qualquer outra branch ser criada. Ela define os estilos e componentes que todas as outras páginas vão usar.
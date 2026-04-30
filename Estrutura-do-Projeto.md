# Estrutura do Projeto

---

## Visão geral

```bash
portal-cidadao/
├── docs/
├── test-results/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   ├── composables/
│   ├── data/
│   ├── pages/
│   ├── router/
│   ├── scss/
│   ├── store/
│   ├── App.vue
│   └── main.js
├── package.json
└── README.md
```

---

## Detalhamento

### docs/
Documentação técnica do projeto.
- `plano-de-testes.pdf`
- `casos-de-teste.xlsx`
- `relatorio-de-defeitos.md`
- `relatorio-final-qualidade.pdf`

### test-results/
Evidências dos testes executados.
- `funcional/` — relatórios do Vitest
- `usabilidade/` — prints da navegação manual
- `performance/` — relatório do Lighthouse
- `seguranca/` — prints de tentativas de acesso indevido
- `compatibilidade/` — prints de cada navegador
- `acessibilidade/` — alertas do axe-core e testes manuais

### src/assets/
Imagens, ícones e fontes utilizados na interface.

### src/components/
Componentes reutilizáveis compartilhados entre páginas.
- `Header.vue` — 3 variantes: público, cidadão, admin
- `Footer.vue`
- `PolicyCard.vue` — card de política pública
- `Badge.vue` — etiqueta de categoria
- `Button.vue`

### src/composables/
Funções reutilizáveis com lógica reativa.
- `useAuth.js` — acessa o estado de autenticação
- `usePoliticas.js` — busca e filtra políticas

### src/data/
Dados simulados das 5 políticas públicas.
- `politicas.js` — array com todos os dados

### src/pages/
Uma página por arquivo `.vue`.
- `Home.vue`
- `Politicas.vue` — catálogo com busca e filtros
- `Detalhes.vue` — página dinâmica por id
- `Login.vue`
- `Orientacoes.vue`
- `Interesses.vue` — dashboard do cidadão
- `GerenciarPoliticas.vue` — dashboard admin
- `CadastrarPoliticas.vue` — formulário de cadastro

### src/router/
- `index.js` — todas as rotas, rotas protegidas e redirecionamentos

### src/scss/
- `_variables.scss` — cores, fontes, breakpoints
- `_mixins.scss` — mixins de responsividade
- `global.scss` — reset e estilos base
- `main.scss` — importa tudo

### src/store/
Estado global com Pinia.
- `auth.js` — usuário logado, perfil, login/logout
- `interesses.js` — políticas salvas pelo cidadão

### src/App.vue
Componente raiz — importa Header, Footer e RouterView.

### src/main.js
Ponto de entrada — registra Vue, Pinia e Vue Router.

---

## Regras

- Dados das políticas sempre importados de `src/data/politicas.js`
- Variáveis de cor e fonte sempre de `src/scss/_variables.scss`
- Usar `rem` em vez de `px` para fontes e espaçamentos
- `style scoped` em todos os componentes
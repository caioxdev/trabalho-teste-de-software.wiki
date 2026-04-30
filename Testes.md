# Testes

---

## Ferramentas

| Tipo | Ferramenta | Como rodar |
|---|---|---|
| Funcional | Vitest + Testing Library | `npm run test` |
| Usabilidade | Manual | — |
| Desempenho | Lighthouse CI | `npx lhci autorun` |
| Segurança | Manual | — |
| Compatibilidade | Manual | — |
| Acessibilidade | axe-core + Manual | `npm run dev` |

---

## Evidências

Todos os prints e relatórios ficam em:

```bash
test-results/
├── funcional/
├── usabilidade/
├── performance/
├── seguranca/
├── compatibilidade/
└── acessibilidade/
```

---

## Funcional

Verifica se cada funcionalidade atende ao requisito especificado.

```bash
npm run test        # roda os testes
npm run test:ui     # interface visual
npm run test:coverage # relatório de cobertura
```

**O que testar:**
- Cadastrar política com dados válidos
- Impedir cadastro com campos obrigatórios vazios
- Realizar busca por categoria
- Login com credenciais válidas e inválidas

**Onde ficam os arquivos:**
```bash
src/test/funcional/
```

---

## Usabilidade

Verifica se o cidadão consegue navegar facilmente. Feito manualmente no browser.

**O que verificar:**
- Encontrar uma política em poucos cliques
- Compreender botões, filtros e instruções
- Clareza textual e organização da interface

**Evidências:** prints salvos em `test-results/usabilidade/`

---

## Desempenho

Verifica o tempo de carregamento e resposta do sistema.

```bash
npm run build
npm run preview
npx lhci autorun
```

**O que verificar:**
- Tempo de carregamento do catálogo
- Tempo de resposta nas buscas

**Evidências:** relatório HTML gerado em `test-results/performance/`

---

## Segurança

Verifica a proteção mínima da aplicação. Feito manualmente.

**O que verificar:**
- Cidadão não acessa rotas de admin
- Admin não acessa dashboard de cidadão
- Validação de entradas nos formulários
- Proteção do login com dados inválidos

**Evidências:** prints salvos em `test-results/seguranca/`

---

## Compatibilidade

Verifica o funcionamento em diferentes navegadores e resoluções. Feito manualmente.

| Navegador | Resolução |
|---|---|
| Google Chrome | 1440px (desktop) |
| Microsoft Edge | 1440px (desktop) |
| Mozilla Firefox | 1440px (desktop) |
| Chrome mobile | 375px (mobile) |

**Evidências:** prints salvos em `test-results/compatibilidade/`

---

## Acessibilidade

Verifica contraste, navegação por teclado e estrutura de formulários.

**Automático — axe-core no console do browser durante desenvolvimento:**
```js
// src/main.js — somente em desenvolvimento
if (import.meta.env.DEV) {
  const axe = await import('@axe-core/react')
  axe.default(Vue, 1000)
}
```

**Manual — o que verificar:**
- Contraste adequado entre texto e fundo
- Fontes legíveis (mínimo 16px)
- Labels acima de todos os campos
- Navegação por teclado (Tab entre elementos)
- Botão A+ aumenta todas as fontes corretamente

**Evidências:** prints salvos em `test-results/acessibilidade/`
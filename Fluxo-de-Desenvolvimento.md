# Fluxo de Desenvolvimento

---

## Passo a passo

### 1. Atualizar dev antes de começar

```bash
git checkout dev
git pull origin dev
```

### 2. Criar a branch da feature

```bash
git checkout -b feature/nome-da-feature
```

### 3. Desenvolver a funcionalidade

Implemente o que foi definido para sua branch.  
Consulte a página [Guia de Branches](Guia-de-Branches) para saber o que cada feature deve conter.

### 4. Commitar com padrão

```bash
git add .
npm run commit
```

Consulte a página [Padrão de Commits](Padrão-de-Commits) para saber como preencher.

### 5. Enviar para o repositório

```bash
git push origin feature/nome-da-feature
```

### 6. Abrir Pull Request

- Acesse o repositório no GitHub
- Clique em **Compare & pull request**
- Base: `dev` — Compare: `feature/nome-da-feature`
- Adicione uma descrição do que foi implementado
- Solicite revisão de outro integrante

### 7. Revisão

Outro integrante revisa o código e aprova o PR.

### 8. Merge

Após aprovação, faça o merge do PR para `dev`.

---

## Regras

- Nunca commitar direto em `main` ou `dev`
- Sempre atualizar `dev` antes de criar uma branch nova
- Um Pull Request por feature
- Nunca misturar duas features na mesma branch
- Base global deve ser mergeada antes de qualquer outra feature começar

---

## Fluxo visual

```
dev (atualizado)
 └── feature/nome-da-feature
      └── commits
           └── Pull Request → dev
                └── (quando tudo pronto) dev → main
```
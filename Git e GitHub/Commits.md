# Commits

**Objetivo:** Entender o que é um commit, como criá-lo e como escrever mensagens claras para manter o histórico do projeto organizado.

---

## O que é?

Um commit é um registro de uma alteração no projeto.

Ele representa uma versão do código em determinado momento e permite consultar o histórico, comparar mudanças e recuperar versões anteriores.

Fluxo:

```text
Alteração no código

        ↓

git add

        ↓

Commit

        ↓

Histórico do projeto
```

---

## Quando utilizar?

Crie um commit quando concluir uma alteração que faça sentido isoladamente.

Exemplos:

- Criar uma nova funcionalidade.
- Corrigir um erro.
- Melhorar uma parte do código.
- Atualizar documentação.
- Adicionar testes.

---

## Como criar um commit

Adicionar alterações:

```bash
git add .
```

Criar o commit:

```bash
git commit -m "mensagem do commit"
```

Exemplo:

```bash
git commit -m "feat: adiciona autenticação JWT"
```

---

## Padrão de mensagens

Uma boa prática é informar o tipo da alteração.

### Nova funcionalidade

```text
feat: adiciona cadastro de alunos
```

### Correção de erro

```text
fix: corrige validação de login
```

### Refatoração

```text
refactor: reorganiza camada service
```

### Documentação

```text
docs: adiciona documentação do MapStruct
```

### Testes

```text
test: adiciona testes de autenticação
```

---

## Boas mensagens

Exemplos:

```text
feat: implementa login com JWT

fix: corrige erro ao buscar aluno por id

refactor: melhora tratamento de exceções
```

---

## Mensagens ruins

Evite:

```text
mudanças

alterações

teste

arrumei

finalizado
```

Essas mensagens não explicam o que foi alterado.

---

## Erros comuns

- Criar um commit enorme com várias funcionalidades diferentes.
- Fazer commit sem verificar os arquivos alterados.
- Usar mensagens genéricas.
- Fazer commits apenas no final do projeto.

---

## Boas práticas

- Fazer commits pequenos e frequentes.
- Escrever mensagens claras.
- Separar funcionalidades diferentes em commits diferentes.
- Conferir alterações antes do commit com:

```bash
git status
```

---

## Resumo

Commits são pontos de controle do projeto.

Um bom histórico de commits facilita entender a evolução do código, corrigir problemas e trabalhar em equipe.
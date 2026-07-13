# Branches

**Objetivo:** Entender o que são branches, quando utilizá-las e como organizar o desenvolvimento de novas funcionalidades sem afetar a versão principal do projeto.

---

## O que é?

Uma branch é uma ramificação do projeto que permite desenvolver alterações separadamente da versão principal.

Ela funciona como uma cópia do histórico do projeto onde novas funcionalidades podem ser desenvolvidas com segurança.

Exemplo:

```text
main
 |
 |---- feature/login
 |
 |---- feature/cadastro-aluno
```

A branch principal normalmente é chamada de:

```text
main
```

---

## Quando utilizar?

Utilize branches quando:

- Criar uma nova funcionalidade.
- Corrigir um problema.
- Fazer testes sem afetar a versão principal.
- Trabalhar em equipe.

Exemplo:

Em vez de alterar diretamente a `main`:

```text
main
 |
 | alteração de login
```

Criamos:

```text
main

   ↓

feature/login

   ↓

desenvolvimento

   ↓

merge na main
```

---

## Criando uma branch

Criar uma nova branch:

```bash
git branch nome-da-branch
```

Exemplo:

```bash
git branch feature/security
```

---

## Acessando uma branch

Trocar para uma branch:

```bash
git checkout nome-da-branch
```

Exemplo:

```bash
git checkout feature/security
```

Forma mais recente:

```bash
git switch feature/security
```

---

## Criando e acessando em um comando

```bash
git switch -c feature/security
```

Esse comando:

1. Cria a branch.
2. Entra nela.

---

## Visualizando branches

Listar branches existentes:

```bash
git branch
```

Exemplo:

```text
* main
  feature/security
```

O `*` indica a branch atual.

---

## Enviando uma branch para o GitHub

Depois de criar a branch:

```bash
git push -u origin nome-da-branch
```

Exemplo:

```bash
git push -u origin feature/security
```

---

## Nomes recomendados

Utilize nomes que expliquem o objetivo da branch.

Exemplos:

```text
feature/login
feature/cadastro-aluno
fix/erro-validacao
refactor/service-aluno
```

Padrões comuns:

```text
feature → nova funcionalidade

fix → correção

refactor → reorganização do código
```

---

## Erros comuns

- Desenvolver tudo diretamente na `main`.
- Criar branches com nomes genéricos:
    - teste
    - nova
    - mudança
- Esquecer em qual branch está trabalhando.
- Fazer merge sem revisar alterações.

---

## Boas práticas

- Usar uma branch para cada funcionalidade.
- Manter a `main` sempre estável.
- Criar nomes descritivos.
- Fazer commits organizados dentro da branch.
- Excluir branches que não são mais utilizadas.

---

## Resumo

Branches permitem desenvolver alterações isoladamente sem comprometer a versão principal do projeto.

O fluxo comum é:

```text
main

↓

criar branch

↓

desenvolver funcionalidade

↓

commit

↓

push

↓

merge na main
```

Elas são essenciais para organização e colaboração em projetos profissionais.
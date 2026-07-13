# Criando um Repositório Git

**Objetivo:** Aprender a transformar um projeto local em um repositório Git, iniciando o controle de versão e preparando o projeto para ser enviado ao GitHub.

---

## O que é?

Um repositório Git é um projeto que possui um histórico de versões controlado pelo Git.

Quando criamos um repositório, o Git passa a acompanhar as alterações realizadas nos arquivos do projeto.

Antes de criar o repositório, a pasta é apenas um conjunto de arquivos comuns.

Depois do Git:

```text
Projeto
   ↓
git init
   ↓
Repositório Git
   ↓
Histórico de versões
```

---

## Quando utilizar?

Utilize quando:

- Criar um novo projeto.
- Começar a versionar um projeto existente.
- Preparar um projeto para publicar no GitHub.
- Iniciar um projeto em equipe.

---

## Configuração

### Verificar se o Git está instalado

```bash
git --version
```

Exemplo de retorno:

```text
git version 2.xx.x
```

---

## Inicializando um repositório

Dentro da pasta do projeto:

```bash
git init
```

Esse comando cria uma pasta oculta chamada:

```text
.git
```

Ela contém todo o controle de versão do projeto.

> Importante: a pasta `.git` não deve ser alterada manualmente.

---

## Verificando o estado do projeto

```bash
git status
```

Mostra:

- arquivos modificados;
- arquivos novos;
- arquivos preparados para commit.

Exemplo:

```text
Untracked files:
    src/
    pom.xml
```

Significa que o Git encontrou arquivos que ainda não estão sendo acompanhados.

---

## Adicionando arquivos ao Git

Para adicionar todos os arquivos:

```bash
git add .
```

Esse comando envia os arquivos para a área de preparação (**staging area**).

Fluxo:

```text
Arquivo alterado

        ↓

git add

        ↓

Staging Area

        ↓

git commit
```

---

## Criando o primeiro commit

Após adicionar os arquivos:

```bash
git commit -m "Initial commit"
```

O commit salva uma versão do projeto no histórico.

Exemplo:

```bash
git commit -m "feat: cria estrutura inicial do projeto"
```

---

## Conferindo o histórico

Para visualizar os commits:

```bash
git log
```

Exemplo:

```text
commit a8f7d9
Author: Iago
Message:
feat: cria estrutura inicial
```

---

## Exemplo de primeiro fluxo completo

Criando um repositório do zero:

```bash
git init

git status

git add .

git commit -m "feat: primeiro commit"
```

Depois disso o projeto já possui histórico Git.

---

## Erros comuns

- Executar `git init` na pasta errada.
- Esquecer de verificar o `git status`.
- Fazer commit sem conferir quais arquivos serão enviados.
- Adicionar arquivos sensíveis antes de configurar o `.gitignore`.
- Usar mensagens de commit como:
    - "teste"
    - "alteração"
    - "mudança"

---

## Boas práticas

- Sempre verificar o `git status` antes de um commit.
- Criar commits pequenos e organizados.
- Configurar o `.gitignore` antes do primeiro commit.
- Usar mensagens de commit explicativas.
- Manter o histórico fácil de entender.

---

## Resumo

`git init` transforma uma pasta comum em um repositório Git.

O fluxo básico para iniciar um projeto é:

```text
git init
    ↓
git add
    ↓
git commit
```

Após isso, o projeto está preparado para ser conectado a um repositório remoto como o GitHub.
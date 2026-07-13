# Atualizando um Projeto no GitHub

**Objetivo:** Aprender o fluxo correto para enviar novas alterações de um projeto já conectado ao GitHub, mantendo o histórico organizado e atualizado.

---

## O que é?

Depois que um projeto já foi publicado no GitHub, novas alterações precisam ser enviadas para o repositório remoto.

O processo consiste em:

1. Alterar o código.
2. Verificar as mudanças.
3. Criar um commit.
4. Enviar para o GitHub.

Fluxo:

```text
Alterar código

      ↓

git status

      ↓

git add

      ↓

git commit

      ↓

git push

      ↓

GitHub atualizado
```

---

## Quando utilizar?

Utilize esse fluxo quando:

- Implementar uma nova funcionalidade.
- Corrigir um erro.
- Refatorar código.
- Atualizar documentação.
- Alterar configurações do projeto.

Exemplos:

- Adicionar autenticação JWT.
- Criar um novo endpoint.
- Corrigir validação.
- Melhorar tratamento de exceções.

---

# Processo de atualização

## 1. Verificar alterações

Antes de enviar qualquer coisa:

```bash
git status
```

Esse comando mostra:

- Arquivos modificados.
- Arquivos novos.
- Arquivos removidos.

Exemplo:

```text
modified: src/main/java/service/AlunoService.java

modified: README.md
```

---

## 2. Adicionar alterações

Adicionar todos os arquivos modificados:

```bash
git add .
```

Ou adicionar um arquivo específico:

```bash
git add caminho/do/arquivo
```

Exemplo:

```bash
git add src/main/java/service/AlunoService.java
```

---

## 3. Criar um commit

O commit registra uma nova versão do projeto.

Exemplo:

```bash
git commit -m "feat: adiciona validação de email no cadastro"
```

---

## 4. Enviar para o GitHub

Enviar as alterações:

```bash
git push
```

Depois disso, o GitHub estará atualizado.

---

# Antes de atualizar um projeto

Quando o projeto é utilizado em equipe, é recomendado buscar alterações antes:

```bash
git pull
```

Fluxo:

```text
GitHub

↓

git pull

↓

Código atualizado localmente

↓

Novas alterações

↓

git push
```

---

# Tipos de commits

Utilize mensagens que expliquem o motivo da alteração.

## Nova funcionalidade

```text
feat: adiciona autenticação JWT
```

## Correção

```text
fix: corrige erro no login
```

## Refatoração

```text
refactor: reorganiza camada service
```

## Documentação

```text
docs: atualiza README
```

## Testes

```text
test: adiciona testes de autenticação
```

---

# Exemplo real

Alteração:

- Criado endpoint para buscar aluno por ID.
- Adicionada validação de permissão.

Comandos:

```bash
git status

git add .

git commit -m "feat: adiciona autorização por usuário"

git push
```

---

# Erros comuns

## Fazer commit sem verificar arquivos

Problema:

Enviar arquivos desnecessários.

Solução:

Sempre executar:

```bash
git status
```

antes.

---

## Alterar código e esquecer o push

Problema:

O código está apenas no computador.

Solução:

Após o commit:

```bash
git push
```

---

## Criar commits gigantes

Problema:

Um commit com muitas mudanças diferentes dificulta entender o histórico.

Exemplo ruim:

```text
"atualizações"
```

Melhor:

```text
feat: adiciona cadastro de usuário

fix: corrige validação de senha

docs: atualiza documentação
```

---

# Boas práticas

- Fazer commits pequenos e frequentes.
- Usar mensagens claras.
- Sempre verificar o `git status`.
- Atualizar o GitHub após concluir uma etapa importante.
- Evitar acumular muitas alterações antes do commit.
- Manter o histórico fácil de entender.

---

# Resumo

O fluxo principal para atualizar um projeto é:

```text
Modificar código

↓

git status

↓

git add .

↓

git commit -m "mensagem"

↓

git push
```

Esse será o ciclo utilizado durante praticamente todo o desenvolvimento de projetos.
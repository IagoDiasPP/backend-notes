# Publicando um Projeto no GitHub

**Objetivo:** Aprender o processo completo para publicar um projeto local no GitHub de forma segura e organizada, evitando enviar arquivos desnecessários ou informações sensíveis.

---

## O que é?

Publicar um projeto no GitHub significa enviar o repositório Git local para um repositório remoto hospedado na plataforma GitHub.

Esse processo permite:

- Armazenar o código na nuvem.
- Criar um portfólio.
- Compartilhar projetos.
- Trabalhar em equipe.
- Manter um histórico de versões.

Fluxo:

```text
Projeto local

      ↓

Repositório Git local

      ↓

GitHub

      ↓

Repositório remoto
```

---

## Quando utilizar?

Utilize quando:

- Finalizar uma versão inicial de um projeto.
- Criar um projeto para portfólio.
- Precisar compartilhar código.
- Começar um projeto em equipe.
- Quiser manter backup do código.

---

# Antes de publicar

Antes do primeiro `push`, faça uma revisão.

## 1. Verificar informações sensíveis

Nunca envie:

- Senhas do banco.
- Chaves JWT.
- Tokens.
- API Keys.
- Arquivos `.env`.
- Dados pessoais.

Exemplo incorreto:

```properties
spring.datasource.password=123456
jwt.secret=minha-chave-secreta
```

O correto:

```properties
spring.datasource.password=${DATABASE_PASSWORD}
jwt.secret=${JWT_SECRET}
```

---

## 2. Configurar o `.gitignore`

O `.gitignore` informa ao Git quais arquivos não devem ser enviados.

Exemplo para projetos Spring Boot:

```text
target/

.idea/

*.iml

.env

application-local.properties
```

Arquivos comuns para ignorar:

### IntelliJ

```text
.idea/
*.iml
```

### Maven

```text
target/
```

### Variáveis de ambiente

```text
.env
```

---

## 3. Conferir arquivos que serão enviados

Utilize:

```bash
git status
```

Antes do commit, confirme se não existe nenhum arquivo sensível.

---

# Criando o repositório no GitHub

No GitHub:

1. Acesse a criação de novo repositório.
2. Escolha um nome para o projeto.
3. Defina como público ou privado.
4. Não inicialize com README se o projeto já possui arquivos locais.

Depois da criação, o GitHub fornecerá os comandos para conectar o projeto.

---

# Conectando o projeto local ao GitHub

Adicionar o endereço remoto:

```bash
git remote add origin URL_DO_REPOSITORIO
```

Exemplo:

```bash
git remote add origin https://github.com/usuario/projeto.git
```

Verificar conexão:

```bash
git remote -v
```

---

# Enviando o projeto

Adicionar arquivos:

```bash
git add .
```

Criar commit:

```bash
git commit -m "feat: publica projeto inicial"
```

Enviar para o GitHub:

```bash
git push -u origin main
```

O parâmetro:

```bash
-u
```

associa a branch local com a remota.

Depois disso, normalmente basta:

```bash
git push
```

---

# Exemplo de fluxo completo

Para um projeto Spring Boot:

```bash
git init

git status

git add .

git commit -m "feat: cria API de autenticação"

git remote add origin URL_DO_REPOSITORIO

git push -u origin main
```

---

# Erros comuns

## Subir senha ou chave JWT

Problema:

```properties
password=123456
```

Solução:

- Remover o arquivo do Git.
- Utilizar variáveis de ambiente.
- Alterar a senha caso já tenha sido publicada.

---

## Esquecer o `.gitignore`

Problema:

Arquivos como:

```text
target/
.idea/
.env
```

acabam indo para o GitHub.

---

## Criar o repositório remoto com README

Quando o projeto já existe localmente, criar o repositório remoto com README pode gerar conflitos no primeiro push.

---

## Fazer push sem revisar arquivos

Sempre utilize:

```bash
git status
```

antes do commit.

---

# Boas práticas

- Criar um README.md no projeto.
- Fazer commits organizados.
- Utilizar mensagens claras.
- Não enviar arquivos gerados automaticamente.
- Não publicar informações sensíveis.
- Manter o projeto compilando antes do push.
- Revisar o repositório após publicar.

---

# Resumo

O processo seguro para publicar um projeto no GitHub é:

```text
Revisar projeto

↓

Configurar .gitignore

↓

git status

↓

git add .

↓

git commit

↓

git remote add origin

↓

git push
```

Seguindo esse fluxo, o projeto será publicado de forma organizada e segura.
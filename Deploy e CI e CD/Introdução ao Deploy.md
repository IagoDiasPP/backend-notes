# Introdução ao Deploy

**Objetivo:** Entender o conceito de deploy, como uma aplicação sai do ambiente de desenvolvimento e fica disponível para usuários reais.

---

# O que é?

Deploy é o processo de disponibilizar uma aplicação em um ambiente onde ela poderá ser executada e acessada por usuários.

Durante o desenvolvimento, a aplicação normalmente roda apenas na máquina do desenvolvedor.

Exemplo:

```text
Computador do desenvolvedor

↓

Aplicação Spring Boot rodando localmente

↓

localhost:8080
```

No deploy:

```text
Servidor

↓

Aplicação executando

↓

Usuários acessam pela internet
```

---

# Por que utilizar?

Uma aplicação desenvolvida localmente não está disponível para outras pessoas.

O deploy permite:

- Disponibilizar a aplicação publicamente.
- Integrar com outros sistemas.
- Realizar testes reais.
- Demonstrar projetos no portfólio.
- Utilizar a aplicação em produção.

---

# Ambientes de uma aplicação

Uma aplicação profissional normalmente possui diferentes ambientes:

```text
Desenvolvimento

↓

Teste

↓

Homologação

↓

Produção
```

Cada ambiente possui configurações próprias.

Exemplo:

Banco de dados:

```text
Desenvolvimento

↓

H2 ou banco local


Produção

↓

PostgreSQL em servidor
```

---

# Aplicação local x Produção

## Ambiente local

Executado pelo desenvolvedor.

Exemplo:

```text
localhost:8080
```

Características:

- Código em desenvolvimento.
- Banco local.
- Logs detalhados.
- Dados de teste.

---

## Ambiente de produção

Ambiente utilizado pelos usuários.

Exemplo:

```text
https://api.exemplo.com
```

Características:

- Alta disponibilidade.
- Segurança.
- Banco real.
- Configurações protegidas.

---

# O que acontece durante um deploy?

Fluxo básico:

```text
Código fonte

↓

Build da aplicação

↓

Testes

↓

Empacotamento

↓

Servidor

↓

Aplicação online
```

---

# Deploy em aplicações Spring Boot

Em uma aplicação Spring Boot, normalmente o processo é:

```text
Projeto Java

↓

Maven Build

↓

Arquivo JAR

↓

Servidor

↓

Java executando aplicação
```

Exemplo:

Gerar aplicação:

```bash
mvn clean package
```

Resultado:

```text
target/

↓

api.jar
```

Executar:

```bash
java -jar api.jar
```

---

# Formas de realizar deploy

Existem diferentes estratégias:

---

# Deploy manual

O desenvolvedor envia a aplicação para o servidor.

Exemplo:

```text
Gerar JAR

↓

Enviar para VPS

↓

Executar aplicação
```

---

# Deploy utilizando Docker

A aplicação é empacotada junto com seu ambiente.

Fluxo:

```text
Código

↓

Docker Image

↓

Container

↓

Servidor
```

Vantagem:

O ambiente fica padronizado.

---

# Deploy utilizando Cloud

Plataformas gerenciam parte da infraestrutura.

Exemplos:

- Railway.
- Render.
- AWS.
- Azure.
- Google Cloud.

Fluxo:

```text
GitHub

↓

Cloud

↓

Aplicação publicada
```

---

# Deploy e Docker

Em projetos modernos, uma prática comum é:

```text
Spring Boot

↓

Dockerfile

↓

Imagem Docker

↓

Container

↓

Servidor
```

A imagem contém:

- Java.
- Aplicação.
- Dependências.
- Configurações necessárias.

---

# Deploy e CI/CD

Em empresas, o deploy geralmente é automatizado.

Fluxo:

```text
Desenvolvedor faz commit

↓

GitHub

↓

Pipeline CI/CD

↓

Testes

↓

Build

↓

Deploy automático
```

---

# Exemplo de projeto analise-dados

Um fluxo profissional poderia ser:

```text
Código Spring Boot

↓

GitHub

↓

GitHub Actions executa testes

↓

Maven gera JAR

↓

Docker cria imagem

↓

Docker Hub armazena imagem

↓

Railway/Render executa aplicação
```

---

# Conceitos importantes

## Build

Processo de transformar código em uma aplicação executável.

Exemplo:

```bash
mvn package
```

---

## Artefato

Arquivo gerado pelo build.

Exemplo:

```text
api.jar
```

---

## Servidor

Máquina responsável por executar a aplicação.

Pode ser:

- VPS.
- Cloud.
- Container.

---

## Container

Ambiente isolado que executa uma aplicação.

Exemplo:

```text
Docker Container

↓

Spring Boot API
```

---

# Cola rápida

### Deploy

Publicar uma aplicação para ser utilizada.

---

### Local

Ambiente do desenvolvedor.

---

### Produção

Ambiente real dos usuários.

---

### JAR

Arquivo executável gerado pelo Maven.

---

### Docker

Padroniza o ambiente da aplicação.

---

### CI/CD

Automatiza testes e deploy.

---

# Quando utilizar?

Todo projeto que precisa ser utilizado por outras pessoas precisa passar por algum processo de deploy.

Exemplos:

- APIs REST.
- Sistemas web.
- Aplicações mobile backend.
- Serviços internos.

---

# Erros comuns

- Publicar aplicação sem testar.
- Colocar senhas no código.
- Usar banco local em produção.
- Não configurar variáveis de ambiente.
- Fazer deploy manual sem documentação.

---

# Boas práticas

- Automatizar o processo de deploy.
- Utilizar variáveis de ambiente.
- Separar ambientes.
- Utilizar Docker quando necessário.
- Monitorar a aplicação.
- Manter backups.

---

# Resumo

Deploy é o processo de colocar uma aplicação em funcionamento em um ambiente acessível.

Fluxo:

```text
Código

↓

Build

↓

Testes

↓

Empacotamento

↓

Servidor

↓

Aplicação disponível
```

Entender deploy é essencial para transformar um projeto Spring Boot local em uma aplicação real utilizada por usuários.
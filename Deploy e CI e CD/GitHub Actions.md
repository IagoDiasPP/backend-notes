# GitHub Actions

**Objetivo:** Entender como automatizar processos de desenvolvimento utilizando GitHub Actions, criando pipelines para testes, builds e deploy de aplicações.

---

# O que é?

GitHub Actions é uma ferramenta de automação integrada ao GitHub.

Ela permite criar fluxos automáticos (workflows) que são executados a partir de eventos no repositório.

Exemplos de eventos:

- Novo commit.
- Pull Request.
- Criação de uma tag.
- Publicação de uma versão.

Fluxo:

```text
Código enviado para GitHub

↓

GitHub Actions inicia

↓

Executa tarefas automaticamente
```

---

# Por que utilizar?

Sem automação, o desenvolvedor precisa fazer manualmente:

- Executar testes.
- Gerar build.
- Criar imagens Docker.
- Publicar aplicações.

Com GitHub Actions:

```text
Commit

↓

Pipeline automática

↓

Testes

↓

Build

↓

Deploy
```

---

# Conceitos principais

GitHub Actions possui alguns conceitos importantes:

---

# Workflow

É o fluxo de automação definido em um arquivo YAML.

Local:

```text
.github/workflows/
```

Exemplo:

```text
.github

└── workflows

    └── deploy.yml
```

---

# Event (Trigger)

Define quando o workflow será executado.

Exemplo:

```yaml
on:

  push:
    branches:
      - main
```

Significa:

```text
Novo push na branch main

↓

Executa workflow
```

---

# Job

Um conjunto de tarefas executadas.

Exemplo:

```yaml
jobs:

  build:
```

Um workflow pode possuir vários jobs.

Exemplo:

```text
Job Test

↓

Job Build

↓

Job Deploy
```

---

# Step

Uma etapa dentro de um job.

Exemplo:

```yaml
steps:

- Checkout código

- Instalar Java

- Executar testes
```

---

# Runner

É a máquina responsável por executar o workflow.

Exemplo:

```yaml
runs-on:

ubuntu-latest
```

O GitHub disponibiliza máquinas temporárias para executar os processos.

---

# Estrutura básica

Exemplo:

```yaml
name: CI

on:

  push:
    branches:
      - main


jobs:

  build:

    runs-on: ubuntu-latest


    steps:

      - name: Checkout
        uses: actions/checkout@v4


      - name: Executar testes
        run: mvn test
```

---

# Checkout

Primeiro passo normalmente utilizado:

```yaml
uses: actions/checkout@v4
```

Ele baixa o código do repositório para o ambiente do runner.

Fluxo:

```text
GitHub Repository

↓

Runner

↓

Código disponível
```

---

# Configurando Java

Em projetos Spring Boot:

```yaml
- name: Configurar Java

  uses: actions/setup-java@v4

  with:

    java-version: '17'
```

Define a versão do Java utilizada no build.

---

# Executando Maven

Exemplo:

```yaml
- name: Testes

  run:

    mvn clean test
```

Executa:

- Compilação.
- Testes.
- Validações.

---

# Criando build da aplicação

Exemplo:

```yaml
- name: Build

  run:

    mvn clean package
```

Resultado:

```text
target/

↓

arquivo.jar
```

---

# GitHub Actions com Docker

Também é possível criar imagens automaticamente.

Fluxo:

```text
Commit

↓

GitHub Actions

↓

Maven Build

↓

Docker Build

↓

Docker Push

↓

Deploy
```

---

# Exemplo criando imagem Docker

```yaml
- name: Build Docker Image

  run:

    docker build -t api .
```

---

# Secrets

Informações sensíveis não devem ficar no código.

Exemplos:

- Senha.
- Token.
- Chave de API.

O GitHub possui:

```text
Repository Secrets
```

Exemplo:

```yaml
${{ secrets.DOCKER_TOKEN }}
```

---

# Exemplo de uso de Secret

```yaml
- name: Login Docker Hub

  uses: docker/login-action@v3

  with:

    username: ${{ secrets.DOCKER_USERNAME }}

    password: ${{ secrets.DOCKER_TOKEN }}
```

---

# GitHub Actions no projeto analise-dados

Um fluxo profissional:

```text
Developer faz commit

↓

GitHub Actions inicia

↓

Configura Java

↓

Executa testes

↓

Executa Maven Build

↓

Cria imagem Docker

↓

Envia Docker Hub

↓

Deploy
```

---

# CI utilizando GitHub Actions

Continuous Integration:

```text
Código novo

↓

Build automático

↓

Testes automáticos

↓

Validação
```

O objetivo é encontrar problemas rapidamente.

---

# CD utilizando GitHub Actions

Continuous Delivery/Deployment:

```text
Código aprovado

↓

Aplicação publicada automaticamente
```

Exemplo:

```text
GitHub

↓

Railway

↓

API atualizada
```

---

# Boas práticas

- Executar testes antes do deploy.
- Utilizar secrets.
- Fixar versões das actions.
- Separar CI de CD quando necessário.
- Manter workflows simples.
- Não colocar credenciais no YAML.

---

# Erros comuns

- Esquecer de configurar a versão do Java.
- Não adicionar secrets.
- Fazer deploy sem testes.
- Usar tokens diretamente no arquivo.
- Criar workflows muito complexos.

---

# Cola rápida

### GitHub Actions

Automação dentro do GitHub.

---

### Workflow

Arquivo YAML de automação.

---

### Job

Grupo de tarefas.

---

### Step

Etapa do job.

---

### Runner

Máquina que executa o workflow.

---

### Fluxo:

```text
Commit

↓

GitHub Actions

↓

Testes

↓

Build

↓

Deploy
```

---

# Resumo

GitHub Actions automatiza processos do ciclo de desenvolvimento.

Em projetos Spring Boot, ele pode executar:

```text
Testes

↓

Build Maven

↓

Docker

↓

Deploy
```

Ele é uma das ferramentas mais utilizadas para implementar CI/CD em projetos modernos.
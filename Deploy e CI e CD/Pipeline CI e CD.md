# Pipeline CI/CD

**Objetivo:** Entender o conceito de pipeline CI/CD, como automatizar etapas do desenvolvimento e como criar um fluxo profissional de entrega de aplicações.

---

# O que é?

Uma Pipeline CI/CD é um conjunto de etapas automatizadas que levam uma alteração no código desde o desenvolvimento até a entrega da aplicação.

Ela define:

- O que será executado.
- Em qual ordem.
- Quais validações serão feitas.
- Quando a aplicação será publicada.

Fluxo:

```text
Código

↓

Pipeline

↓

Testes

↓

Build

↓

Deploy
```

---

# O que significa CI/CD?

CI/CD representa duas práticas:

```text
CI

Continuous Integration


CD

Continuous Delivery / Continuous Deployment
```

---

# Continuous Integration (CI)

Integração contínua é o processo de validar alterações de código automaticamente.

Quando um desenvolvedor envia código:

```text
Commit

↓

Pipeline inicia

↓

Testes executam

↓

Código validado
```

Objetivo:

Encontrar problemas antes que cheguem à produção.

---

# Continuous Delivery (Entrega Contínua)

Mantém a aplicação sempre pronta para ser publicada.

Fluxo:

```text
Código aprovado

↓

Build gerado

↓

Aplicação pronta para deploy
```

A publicação pode depender de aprovação manual.

---

# Continuous Deployment (Implantação Contínua)

É a automação completa.

Fluxo:

```text
Commit

↓

Testes

↓

Build

↓

Deploy automático
```

A aplicação é publicada sem intervenção manual.

---

# Por que utilizar Pipeline?

Sem pipeline:

```text
Desenvolvedor

↓

Executa testes manualmente

↓

Gera build

↓

Envia arquivos

↓

Configura servidor
```

Com pipeline:

```text
Commit

↓

Automação executa tudo
```

Benefícios:

- Menos erros humanos.
- Entregas mais rápidas.
- Processo padronizado.
- Maior confiança nas alterações.

---

# Etapas comuns de uma Pipeline

Uma pipeline profissional geralmente possui:

```text
1 - Checkout

2 - Build

3 - Testes

4 - Análise

5 - Empacotamento

6 - Deploy
```

---

# 1 - Checkout

Baixa o código do repositório.

Exemplo:

```text
GitHub

↓

Runner

↓

Código disponível
```

---

# 2 - Build

Compila a aplicação.

Em projetos Spring Boot:

```bash
mvn clean package
```

Resultado:

```text
arquivo.jar
```

---

# 3 - Testes

Executa testes automatizados.

Exemplo:

```bash
mvn test
```

Pode incluir:

- Testes unitários.
- Testes de integração.

---

# 4 - Análise de código

Pode incluir ferramentas como:

- SonarQube.
- Checkstyle.
- SpotBugs.

Objetivo:

- Encontrar problemas.
- Melhorar qualidade do código.

---

# 5 - Empacotamento

Cria artefatos para distribuição.

Exemplo:

```text
Spring Boot

↓

api.jar
```

ou:

```text
Docker Image
```

---

# 6 - Deploy

Publica a aplicação.

Exemplo:

```text
Docker Image

↓

Servidor

↓

Container executando
```

---

# Pipeline com Spring Boot + Docker

Fluxo completo:

```text
Código Java

↓

GitHub

↓

GitHub Actions

↓

Maven Test

↓

Maven Package

↓

Docker Build

↓

Docker Hub

↓

Servidor

↓

Aplicação online
```

---

# Exemplo de Pipeline simples

Arquivo:

```text
.github/workflows/pipeline.yml
```

Exemplo:

```yaml
name: Pipeline


on:

  push:

    branches:
      - main


jobs:

  build:

    runs-on: ubuntu-latest


    steps:

      - uses: actions/checkout@v4


      - uses: actions/setup-java@v4

        with:

          java-version: '17'


      - name: Testes

        run:

          mvn test


      - name: Build

        run:

          mvn package
```

---

# Pipeline com Docker

Depois do build:

```yaml
- name: Docker Build

  run:

    docker build -t api .
```

Depois:

```text
Docker Push

↓

Docker Hub

↓

Deploy
```

---

# Ambientes dentro da Pipeline

Empresas geralmente possuem:

```text
Development

↓

Staging

↓

Production
```

Exemplo:

```text
Pull Request

↓

Testes

↓

Merge main

↓

Deploy produção
```

---

# Pipeline no projeto analise-dados

Um cenário real:

```text
1 - Desenvolvedor altera código

↓

2 - Commit no GitHub

↓

3 - GitHub Actions inicia

↓

4 - Executa testes JUnit

↓

5 - Maven gera JAR

↓

6 - Docker cria imagem

↓

7 - Envia para Docker Hub

↓

8 - Railway/Render atualiza aplicação
```

---

# Rollback

Rollback é voltar para uma versão anterior.

Exemplo:

Versão atual:

```text
api:2.0
```

Possui erro.

Voltar:

```text
api:1.0
```

Por isso é importante versionar imagens e releases.

---

# Boas práticas

- Sempre executar testes antes do deploy.
- Separar ambientes.
- Utilizar secrets.
- Versionar aplicações.
- Registrar falhas da pipeline.
- Manter processos simples.
- Automatizar tarefas repetitivas.

---

# Erros comuns

- Fazer deploy sem testes.
- Misturar credenciais no pipeline.
- Não controlar versões.
- Ignorar falhas da pipeline.
- Criar processos difíceis de manter.

---

# Cola rápida

### Pipeline

Sequência automatizada de etapas.

---

### CI

Validar código automaticamente.

---

### CD

Entregar/publicar aplicação.

---

### Fluxo:

```text
Commit

↓

Build

↓

Testes

↓

Docker

↓

Deploy
```

---

# Resumo

Uma Pipeline CI/CD automatiza o caminho entre código e aplicação funcionando.

Fluxo profissional:

```text
Código

↓

GitHub

↓

CI/CD

↓

Testes

↓

Build

↓

Deploy

↓

Aplicação em produção
```

Pipeline é uma das principais práticas utilizadas em equipes modernas de desenvolvimento de software.
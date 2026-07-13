# Build Lifecycle

**Objetivo:** Entender o ciclo de vida do Maven, suas fases principais e como ele organiza o processo de construção de uma aplicação Java.

---

# O que é?

O Build Lifecycle é o ciclo de vida de construção de um projeto Maven.

Ele define uma sequência de fases que o Maven executa para:

- Compilar código.
- Executar testes.
- Gerar arquivos.
- Empacotar a aplicação.

Fluxo:

```text
Código Java

↓

Compilação

↓

Testes

↓

Empacotamento

↓

Arquivo final
```

---

# Por que utilizar?

Sem um ciclo de vida padronizado, cada projeto teria uma forma diferente de:

- Compilar.
- Testar.
- Gerar arquivos.
- Fazer deploy.

O Maven define um padrão:

```text
Mesmo comando

↓

Mesmo processo

↓

Qualquer projeto Maven
```

---

# Ciclos de vida do Maven

O Maven possui três ciclos principais:

```text
Clean

Default

Site
```

---

# Clean Lifecycle

Responsável pela limpeza do projeto.

Remove arquivos gerados anteriormente.

Principal fase:

```bash
clean
```

Exemplo:

```bash
mvn clean
```

Remove:

```text
target/
```

---

# Default Lifecycle

É o ciclo principal.

Responsável por:

- Compilar.
- Testar.
- Empacotar.
- Instalar.
- Publicar.

Principais fases:

```text
validate

compile

test

package

verify

install

deploy
```

---

# validate

Verifica se o projeto está correto.

Exemplos:

- Estrutura do projeto.
- Configuração básica.

Comando:

```bash
mvn validate
```

---

# compile

Compila o código fonte.

Fluxo:

```text
src/main/java

↓

target/classes
```

Comando:

```bash
mvn compile
```

---

# test

Executa os testes automatizados.

Inclui:

- JUnit.
- Mockito.

Comando:

```bash
mvn test
```

Fluxo:

```text
Código

↓

Testes

↓

Resultado
```

---

# package

Empacota a aplicação.

Em projetos Spring Boot:

```text
.jar
```

é gerado.

Comando:

```bash
mvn package
```

Resultado:

```text
target/

↓

analise-dados.jar
```

---

# verify

Executa verificações adicionais.

Exemplos:

- Testes de integração.
- Validações extras.

---

# install

Instala o projeto no repositório Maven local.

Local:

```text
~/.m2/repository
```

Comando:

```bash
mvn install
```

Permite que outros projetos locais utilizem essa versão.

---

# deploy

Envia o artefato para um repositório remoto.

Exemplo:

```text
Nexus

Artifactory

Maven Central
```

Utilizado normalmente em ambientes corporativos.

---

# Ordem das fases

O Maven executa todas as fases anteriores automaticamente.

Exemplo:

```bash
mvn package
```

Executa:

```text
validate

↓

compile

↓

test

↓

package
```

---

# Exemplo prático

Executando:

```bash
mvn install
```

O Maven faz:

```text
Validar projeto

↓

Compilar código

↓

Executar testes

↓

Gerar JAR

↓

Instalar localmente
```

---

# Site Lifecycle

Utilizado para gerar documentação do projeto.

Comando:

```bash
mvn site
```

Gera:

- Relatórios.
- Documentação.
- Informações do projeto.

---

# Comandos mais utilizados no dia a dia

---

## Limpar projeto

```bash
mvn clean
```

Remove arquivos gerados.

---

## Compilar

```bash
mvn compile
```

Compila código Java.

---

## Executar testes

```bash
mvn test
```

Executa testes automatizados.

---

## Gerar aplicação

```bash
mvn package
```

Cria o arquivo final.

---

## Limpar e gerar novamente

Muito utilizado:

```bash
mvn clean package
```

Fluxo:

```text
Remove arquivos antigos

↓

Compila novamente

↓

Executa testes

↓

Gera JAR
```

---

# Maven no projeto analise-dados

Fluxo comum:

```text
Alteração no código

↓

mvn clean package

↓

Testes executados

↓

JAR criado

↓

Aplicação pronta para execução
```

---

# Build Lifecycle e CI/CD

Em pipelines automatizados:

```text
GitHub

↓

CI Pipeline

↓

mvn clean test

↓

mvn package

↓

Deploy
```

O Maven fornece os comandos utilizados pela automação.

---

# Cola rápida

### Lifecycle

Sequência de fases executadas pelo Maven.

---

### Principais fases:

```text
compile

test

package

install

deploy
```

---

### Comando comum:

```bash
mvn clean package
```

---

### package:

Gera o arquivo final.

---

### install:

Instala localmente.

---

### deploy:

Envia para servidor remoto.

---

# Quando utilizar?

Use o lifecycle Maven para:

- Compilar projetos.
- Rodar testes.
- Gerar aplicações.
- Automatizar builds.
- Integrar com CI/CD.

---

# Erros comuns

- Executar package sem entender os testes.
- Ignorar falhas no build.
- Confundir install com deploy.
- Alterar arquivos dentro da pasta target.
- Não executar clean quando existem arquivos antigos.

---

# Boas práticas

- Utilizar `clean package` antes de gerar versões.
- Manter testes integrados ao build.
- Automatizar builds com CI/CD.
- Não versionar a pasta `target`.
- Entender cada fase utilizada.

---

# Resumo

O Build Lifecycle define como o Maven constrói uma aplicação.

Fluxo:

```text
validate

↓

compile

↓

test

↓

package

↓

install

↓

deploy
```

Entender o ciclo de vida do Maven permite criar builds previsíveis, automatizados e preparados para ambientes profissionais.
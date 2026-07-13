# Ambientes e Configurações

**Objetivo:** Entender como separar configurações de uma aplicação conforme o ambiente de execução e como gerenciar diferentes cenários em projetos Spring Boot.

---

# O que são ambientes?

Ambiente é o conjunto de configurações onde uma aplicação está sendo executada.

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

Cada ambiente possui necessidades diferentes.

---

# Por que separar ambientes?

Durante o desenvolvimento, utilizamos configurações que não devem existir em produção.

Exemplo:

Desenvolvimento:

```text
Banco local

Logs detalhados

Dados de teste
```

Produção:

```text
Banco real

Logs controlados

Dados reais
```

Misturar essas configurações pode causar problemas de segurança e funcionamento.

---

# Principais ambientes

## Desenvolvimento (Development)

Ambiente utilizado pelos desenvolvedores.

Características:

- Código em alteração.
- Banco local.
- Logs detalhados.
- Configurações flexíveis.

Exemplo:

```text
application-dev.properties
```

---

## Teste (Test)

Utilizado para validar funcionalidades.

Características:

- Testes automatizados.
- Banco isolado.
- Dados temporários.

Exemplo:

```text
application-test.properties
```

---

## Homologação (Staging)

Ambiente próximo da produção.

Utilizado para:

- Validar novas versões.
- Testes finais.
- Aprovação antes do lançamento.

---

## Produção (Production)

Ambiente utilizado pelos usuários finais.

Características:

- Alta disponibilidade.
- Segurança.
- Banco real.
- Configurações protegidas.

Exemplo:

```text
application-prod.properties
```

---

# Configurações no Spring Boot

O Spring Boot permite criar arquivos diferentes para cada ambiente.

Estrutura:

```text
src/main/resources

├── application.properties

├── application-dev.properties

├── application-test.properties

└── application-prod.properties
```

---

# application.properties

Arquivo principal de configuração.

Exemplo:

```properties
spring.application.name=analise-dados
```

Pode conter configurações comuns a todos os ambientes.

---

# application-dev.properties

Configurações de desenvolvimento.

Exemplo:

```properties
spring.datasource.url=jdbc:h2:mem:devdb

spring.jpa.show-sql=true
```

Características:

- Banco local.
- Mais informações nos logs.

---

# application-prod.properties

Configurações de produção.

Exemplo:

```properties
spring.datasource.url=${DATABASE_URL}

spring.jpa.show-sql=false
```

Características:

- Usa variáveis de ambiente.
- Não expõe informações sensíveis.

---

# Ativando um ambiente

O Spring utiliza:

```properties
spring.profiles.active
```

Exemplo:

```properties
spring.profiles.active=dev
```

O Spring carregará:

```text
application.properties

+

application-dev.properties
```

---

# Variáveis de ambiente

Informações sensíveis não devem ficar no código.

Exemplo ruim:

```properties
spring.datasource.password=123456
```

Problema:

A senha fica exposta no repositório.

---

Melhor:

```properties
spring.datasource.password=${DB_PASSWORD}
```

A aplicação busca o valor do ambiente.

---

# Variáveis comuns em produção

Exemplos:

Banco:

```text
DATABASE_URL

DATABASE_USERNAME

DATABASE_PASSWORD
```

JWT:

```text
JWT_SECRET
```

APIs externas:

```text
API_KEY
```

---

# Configuração no Docker

Quando usamos containers, as variáveis são passadas pelo ambiente.

Exemplo:

```yaml
environment:

  DB_PASSWORD: senha123

  JWT_SECRET: chave-secreta
```

O Spring recebe esses valores automaticamente.

---

# Configuração no deploy

Em plataformas como:

- Railway.
- Render.
- VPS.

As variáveis são configuradas no painel ou servidor.

Fluxo:

```text
Configuração da plataforma

↓

Variável de ambiente

↓

Spring Boot

↓

application.properties
```

---

# Perfil Maven x Perfil Spring

É importante diferenciar.

---

# Maven Profile

Controla o processo de construção.

Exemplo:

```text
Dependências

Plugins

Build
```

---

# Spring Profile

Controla o comportamento da aplicação.

Exemplo:

```text
Banco utilizado

Configurações

Beans ativos
```

---

# Exemplo no projeto analise-dados

Estrutura:

```text
resources

├── application.properties

├── application-dev.properties

└── application-prod.properties
```

Desenvolvimento:

```text
H2

↓

Testes locais
```

Produção:

```text
PostgreSQL

↓

API publicada
```

---

# Boas práticas de configuração

- Nunca salvar senhas no Git.
- Utilizar variáveis de ambiente.
- Separar ambientes.
- Ter configurações diferentes para desenvolvimento e produção.
- Utilizar arquivos `.properties` ou `.yml` organizados.

---

# Erros comuns

- Usar banco de produção localmente.
- Subir arquivos com senhas para o GitHub.
- Misturar configurações de ambientes.
- Não documentar variáveis necessárias.
- Deixar logs sensíveis ativos em produção.

---

# Cola rápida

### Ambiente

Local onde a aplicação executa.

---

### Profiles

Separação de configurações.

---

### Desenvolvimento

```text
application-dev.properties
```

---

### Produção

```text
application-prod.properties
```

---

### Variáveis de ambiente

Protegem informações sensíveis.

Exemplo:

```properties
${DATABASE_PASSWORD}
```

---

# Resumo

Separar ambientes permite que a mesma aplicação tenha configurações adequadas para cada cenário.

Fluxo:

```text
Código

↓

Profile escolhido

↓

Configurações aplicadas

↓

Aplicação executando
```

Uma boa gestão de ambientes é essencial para realizar deploys seguros e profissionais em aplicações Spring Boot.
# Plataformas Cloud (Railway e Render)

**Objetivo:** Entender como utilizar plataformas Cloud para realizar deploy de aplicações Spring Boot de forma simples, rápida e sem precisar configurar toda a infraestrutura manualmente.

---

# O que são plataformas Cloud?

Plataformas Cloud são serviços que fornecem infraestrutura pronta para executar aplicações.

Elas gerenciam:

- Servidores.
- Rede.
- Configuração de ambiente.
- Execução da aplicação.
- Logs.
- Escalabilidade.

Fluxo:

```text
Código

↓

Plataforma Cloud

↓

Aplicação online
```

---

# Por que utilizar?

Configurar um servidor manualmente envolve:

- Instalar sistema operacional.
- Configurar Java.
- Configurar banco.
- Configurar firewall.
- Gerenciar processos.

As plataformas Cloud simplificam esse processo.

Exemplo:

```text
GitHub

↓

Deploy automático

↓

API funcionando
```

---

# Deploy tradicional x Cloud

## Deploy tradicional

```text
Servidor VPS

↓

Configuração manual

↓

Instalação da aplicação

↓

Manutenção
```

---

## Deploy Cloud

```text
Código

↓

Plataforma

↓

Aplicação publicada
```

---

# Railway

O Railway é uma plataforma Cloud focada em simplificar deploys de aplicações.

Ele permite publicar:

- APIs.
- Bancos de dados.
- Aplicações web.

---

# Como funciona?

Fluxo:

```text
GitHub Repository

↓

Railway identifica projeto

↓

Build da aplicação

↓

Deploy

↓

URL pública
```

---

# Deploy Spring Boot no Railway

Um fluxo comum:

```text
Projeto Spring Boot

↓

GitHub

↓

Railway conectado ao repositório

↓

Maven Build

↓

Aplicação executando
```

---

# Configurações necessárias

Normalmente são configuradas variáveis de ambiente:

Exemplo:

```text
DATABASE_URL

DATABASE_USERNAME

DATABASE_PASSWORD

JWT_SECRET
```

A aplicação lê:

```properties
${DATABASE_PASSWORD}
```

---

# Banco de dados no Railway

É possível criar serviços adicionais:

Exemplo:

```text
Railway

├── Spring Boot API

└── PostgreSQL
```

A API se conecta ao banco através das variáveis de ambiente.

---

# Render

O Render é outra plataforma Cloud utilizada para hospedar aplicações.

Permite:

- APIs.
- Sites.
- Bancos.
- Serviços privados.

---

# Como funciona?

Fluxo:

```text
GitHub

↓

Render conecta ao projeto

↓

Executa build

↓

Inicia aplicação

↓

URL pública
```

---

# Deploy Spring Boot no Render

Configuração comum:

Build Command:

```bash
mvn clean package
```

Start Command:

```bash
java -jar target/app.jar
```

---

# Variáveis de ambiente no Render

Exemplo:

```text
SPRING_PROFILES_ACTIVE=prod

DATABASE_URL=...

JWT_SECRET=...
```

A aplicação utiliza essas configurações durante a execução.

---

# Railway x Render

As duas possuem objetivos semelhantes:

```text
GitHub

↓

Deploy automático

↓

Aplicação online
```

Diferenças podem existir em:

- Interface.
- Preços.
- Recursos.
- Forma de configuração.

A escolha depende do projeto e da necessidade.

---

# Docker em plataformas Cloud

Muitas plataformas permitem deploy utilizando Docker.

Fluxo:

```text
Dockerfile

↓

Build da imagem

↓

Container executando
```

Vantagem:

O ambiente fica igual ao ambiente local.

---

# Exemplo com projeto analise-dados

Fluxo:

```text
Spring Boot API

↓

GitHub

↓

Railway ou Render

↓

PostgreSQL

↓

API disponível na internet
```

---

# Domínio e URL

Após o deploy, a plataforma fornece uma URL.

Exemplo:

```text
https://analise-dados-api.com
```

Essa URL pode ser utilizada por:

- Frontend.
- Aplicativos.
- Usuários.

---

# Logs

Plataformas Cloud fornecem logs da aplicação.

Exemplo:

```text
Started Application

Connected Database

Request received
```

São importantes para:

- Encontrar erros.
- Monitorar aplicação.
- Verificar deploy.

---

# Escalabilidade

Cloud facilita aumentar recursos.

Exemplo:

Antes:

```text
1 instância
```

Depois:

```text
3 instâncias
```

A aplicação consegue atender mais usuários.

---

# Boas práticas

- Utilizar variáveis de ambiente.
- Não enviar senhas para o GitHub.
- Configurar banco corretamente.
- Monitorar logs.
- Utilizar Docker quando necessário.
- Manter versões controladas.

---

# Erros comuns

- Colocar configurações fixas no código.
- Esquecer variáveis de ambiente.
- Usar banco local no deploy.
- Não verificar logs.
- Fazer deploy sem testar localmente.

---

# Cola rápida

### Cloud

Infraestrutura disponibilizada como serviço.

---

### Railway / Render

Plataformas para hospedar aplicações.

---

### Fluxo:

```text
GitHub

↓

Cloud

↓

Build

↓

Deploy

↓

API online
```

---

### Variáveis:

```text
Banco

JWT

Chaves externas
```

---

# Resumo

Plataformas Cloud permitem publicar aplicações sem configurar servidores manualmente.

Fluxo:

```text
Código Spring Boot

↓

GitHub

↓

Railway / Render

↓

Aplicação funcionando
```

Elas são uma excelente opção para projetos pessoais, portfólio e aplicações pequenas/médias.
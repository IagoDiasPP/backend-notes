# VPS e Deploy Manual

**Objetivo:** Entender o que é uma VPS, como realizar um deploy manual de uma aplicação Spring Boot e quais conceitos são utilizados em ambientes profissionais.

---

# O que é uma VPS?

VPS (Virtual Private Server) é um servidor virtual privado.

É uma máquina na nuvem onde o desenvolvedor possui controle sobre o ambiente.

Exemplo:

```text
Computador pessoal

↓

Internet

↓

VPS

↓

Aplicação executando
```

---

# Por que utilizar uma VPS?

Uma VPS permite configurar toda a infraestrutura da aplicação.

Possibilita controlar:

- Sistema operacional.
- Java.
- Docker.
- Banco de dados.
- Firewall.
- Servidor web.
- Processos.

É uma opção mais flexível que plataformas gerenciadas.

---

# Cloud gerenciada x VPS

## Plataforma Cloud

Exemplo:

```text
Railway

Render
```

Responsabilidade da plataforma:

- Configurar servidor.
- Gerenciar execução.
- Facilitar deploy.

---

## VPS

Responsabilidade do desenvolvedor:

- Configurar ambiente.
- Instalar ferramentas.
- Atualizar aplicação.
- Monitorar servidor.

---

# Exemplos de VPS

Alguns provedores conhecidos:

- DigitalOcean.
- AWS EC2.
- Azure Virtual Machines.
- Google Compute Engine.

---

# Estrutura de um deploy manual

Fluxo:

```text
Código Spring Boot

↓

Gerar JAR

↓

Enviar para VPS

↓

Configurar Java

↓

Executar aplicação

↓

API disponível
```

---

# Preparando a aplicação

Primeiro gerar o arquivo da aplicação:

```bash
mvn clean package
```

Resultado:

```text
target/

↓

analise-dados.jar
```

---

# Acessando a VPS

Normalmente é utilizado SSH.

Exemplo:

```bash
ssh usuario@servidor
```

Fluxo:

```text
Computador

↓

SSH

↓

Terminal da VPS
```

---

# Instalando Java na VPS

A aplicação Spring Boot precisa do Java instalado.

Verificar versão:

```bash
java -version
```

Exemplo:

```text
Java 17
```

---

# Enviando aplicação para VPS

Pode ser utilizado:

- SCP.
- FTP.
- Git.
- Docker.

Exemplo:

```bash
scp app.jar usuario@servidor:/app
```

Resultado:

```text
Servidor

↓

/app/app.jar
```

---

# Executando a aplicação

Com o arquivo no servidor:

```bash
java -jar app.jar
```

A aplicação inicia:

```text
Spring Boot

↓

Porta 8080
```

---

# Problema do processo manual

Se fechar o terminal:

```text
SSH encerrado

↓

Aplicação para
```

Para resolver, utilizamos gerenciadores de processos.

---

# Systemd

O Systemd permite criar serviços no Linux.

Exemplo:

```text
Spring Boot API

↓

Serviço Linux

↓

Executa automaticamente
```

Benefícios:

- Iniciar com o servidor.
- Reiniciar em caso de erro.
- Gerenciar logs.

---

# Exemplo de serviço

Arquivo:

```text
/etc/systemd/system/api.service
```

Exemplo:

```ini
[Service]

User=ubuntu

ExecStart=/usr/bin/java -jar /app/api.jar

Restart=always
```

---

# Reiniciando serviço

Após alteração:

```bash
sudo systemctl restart api
```

Ver status:

```bash
sudo systemctl status api
```

---

# Docker em uma VPS

Uma abordagem moderna é utilizar Docker.

Fluxo:

```text
VPS

↓

Docker instalado

↓

Container Spring Boot

↓

Aplicação funcionando
```

---

# Docker Compose na VPS

Aplicações reais possuem múltiplos serviços.

Exemplo:

```text
Docker Compose

├── API Spring Boot

├── PostgreSQL

└── Redis
```

Comando:

```bash
docker compose up -d
```

---

# Nginx como servidor reverso

Normalmente uma API não fica exposta diretamente na porta 8080.

Utilizamos um servidor como:

```text
Nginx
```

Fluxo:

```text
Usuário

↓

Nginx :80/:443

↓

Spring Boot :8080
```

---

# HTTPS

Em produção é necessário utilizar HTTPS.

Normalmente:

```text
Domínio

↓

Certificado SSL

↓

HTTPS

↓

API segura
```

Ferramentas comuns:

- Let's Encrypt.
- Certbot.

---

# Variáveis de ambiente na VPS

Nunca colocar:

```properties
spring.datasource.password=senha
```

Utilizar:

```bash
export DATABASE_PASSWORD=senha
```

E no Spring:

```properties
spring.datasource.password=${DATABASE_PASSWORD}
```

---

# Deploy manual no projeto analise-dados

Exemplo:

```text
Código no GitHub

↓

mvn clean package

↓

Enviar JAR para VPS

↓

Configurar variáveis

↓

Executar aplicação

↓

Nginx disponibiliza API
```

---

# Deploy com Docker em VPS

Fluxo profissional:

```text
GitHub

↓

Docker Build

↓

Docker Hub

↓

VPS

↓

Docker Pull

↓

Docker Compose

↓

API online
```

---

# Boas práticas

- Não executar aplicação como root.
- Utilizar firewall.
- Manter servidor atualizado.
- Usar HTTPS.
- Fazer backups.
- Monitorar logs.
- Utilizar Docker quando possível.

---

# Erros comuns

- Expor portas desnecessárias.
- Colocar senhas no servidor.
- Não configurar reinício automático.
- Não atualizar dependências.
- Executar aplicações diretamente sem gerenciamento.

---

# Cola rápida

### VPS

Servidor virtual com controle completo.

---

### SSH

Acesso remoto ao servidor.

---

### JAR

Arquivo executável da aplicação.

---

### Systemd

Gerencia serviços Linux.

---

### Nginx

Servidor reverso.

---

### Fluxo:

```text
GitHub

↓

Build

↓

VPS

↓

Java/Docker

↓

API online
```

---

# Resumo

Uma VPS oferece controle total sobre o ambiente de produção.

O deploy manual envolve:

```text
Gerar aplicação

↓

Enviar para servidor

↓

Configurar ambiente

↓

Executar aplicação

↓

Disponibilizar usuários
```

Conhecer VPS é importante porque permite entender como aplicações realmente funcionam em servidores, mesmo quando no futuro são utilizadas plataformas automatizadas.
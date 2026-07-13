# Docker Hub

**Objetivo:** Entender o que é o Docker Hub, como armazenar imagens Docker remotamente e como utilizá-lo em processos de deploy.

---

# O que é?

O Docker Hub é um registro (registry) de imagens Docker.

Ele funciona como um repositório onde imagens podem ser armazenadas, compartilhadas e baixadas.

Fluxo:

```text
Computador local

↓

Docker Image

↓

Docker Hub

↓

Servidor baixa imagem

↓

Container executando
```

---

# Por que utilizar?

Durante o desenvolvimento, a imagem Docker fica apenas na máquina local.

Problema:

```text
Imagem criada localmente

↓

Servidor não possui acesso
```

Com o Docker Hub:

```text
Imagem publicada

↓

Qualquer servidor autorizado pode baixar
```

---

# O que é uma imagem Docker?

Uma imagem é um pacote contendo tudo necessário para executar uma aplicação.

Exemplo:

```text
Imagem Spring Boot

├── Java

├── Dependências

├── Arquivo JAR

└── Configurações
```

O Docker Hub armazena essas imagens.

---

# Repository no Docker Hub

Um repository é o local onde as imagens de um projeto ficam armazenadas.

Exemplo:

```text
usuario/analise-dados-api
```

Dentro dele podem existir versões diferentes:

```text
analise-dados-api:1.0

analise-dados-api:1.1

analise-dados-api:latest
```

---

# Criando uma imagem local

Após gerar o JAR:

```bash
mvn clean package
```

Criar imagem:

```bash
docker build -t analise-dados-api .
```

Ver imagens locais:

```bash
docker images
```

Resultado:

```text
analise-dados-api

TAG: latest
```

---

# Login no Docker Hub

Antes de enviar uma imagem:

```bash
docker login
```

O Docker solicitará:

- Usuário.
- Senha ou token.

Após autenticar:

```text
Máquina local

↓

Docker Hub
```

---

# Criando uma tag

Para enviar uma imagem, ela precisa possuir o nome do usuário Docker Hub.

Formato:

```bash
docker tag imagem usuario/imagem:versao
```

Exemplo:

```bash
docker tag analise-dados-api

iagodiaspp/analise-dados-api:1.0
```

Resultado:

```text
iagodiaspp/analise-dados-api:1.0
```

---

# Enviando imagem para o Docker Hub

Com a tag criada:

```bash
docker push usuario/imagem:versao
```

Exemplo:

```bash
docker push iagodiaspp/analise-dados-api:1.0
```

Fluxo:

```text
Imagem local

↓

docker push

↓

Docker Hub
```

---

# Baixando uma imagem

Em outro computador ou servidor:

```bash
docker pull usuario/imagem:versao
```

Exemplo:

```bash
docker pull iagodiaspp/analise-dados-api:1.0
```

Depois:

```bash
docker run -p 8080:8080 usuario/imagem:versao
```

---

# Tags e versões

Tags identificam versões da imagem.

Exemplo:

```text
analise-dados-api:1.0

analise-dados-api:2.0

analise-dados-api:latest
```

---

# Latest

`latest` é uma tag especial.

Exemplo:

```bash
docker build -t api:latest .
```

Representa normalmente a versão mais recente.

Porém, em produção, é melhor utilizar versões específicas.

Exemplo:

```text
api:1.0.0
```

---

# Docker Hub no fluxo de Deploy

Fluxo tradicional:

```text
Código

↓

GitHub

↓

Maven Build

↓

Docker Build

↓

Docker Hub

↓

Servidor

↓

Docker Pull

↓

Container
```

---

# Docker Hub com CI/CD

Em ambientes profissionais, o envio pode ser automático.

Exemplo:

```text
Developer faz commit

↓

GitHub Actions

↓

Cria imagem Docker

↓

Login Docker Hub

↓

docker push

↓

Servidor atualiza aplicação
```

---

# Exemplo no projeto analise-dados

Fluxo:

```text
Alteração no código Spring Boot

↓

Commit no GitHub

↓

Pipeline executa testes

↓

Gera JAR

↓

Cria imagem Docker

↓

Envia para Docker Hub

↓

Deploy da API
```

---

# Segurança

Nunca coloque:

- Senhas.
- Tokens.
- Chaves privadas.

Dentro da imagem.

Exemplo ruim:

```dockerfile
ENV JWT_SECRET=123456
```

Melhor:

```text
Variável de ambiente

↓

Aplicação
```

---

# Imagens públicas e privadas

Docker Hub permite:

## Public Repository

Qualquer pessoa pode baixar.

Utilizado para:

- Projetos open source.
- Portfólio.

---

## Private Repository

Apenas usuários autorizados podem acessar.

Utilizado para:

- Projetos empresariais.
- Sistemas internos.

---

# Boas práticas

- Utilizar tags de versão.
- Não utilizar apenas `latest` em produção.
- Remover imagens antigas.
- Não publicar informações sensíveis.
- Automatizar o push com CI/CD.
- Utilizar imagens oficiais como base.

---

# Erros comuns

- Esquecer de criar uma tag com usuário Docker Hub.
- Fazer push da imagem errada.
- Usar credenciais no Dockerfile.
- Não controlar versões das imagens.
- Utilizar imagens gigantes sem necessidade.

---

# Cola rápida

### Docker Hub

Registro de imagens Docker.

---

### Push

Enviar imagem:

```bash
docker push
```

---

### Pull

Baixar imagem:

```bash
docker pull
```

---

### Tag

Identifica versão:

```text
api:1.0
```

---

### Fluxo:

```text
Docker Image

↓

Docker Hub

↓

Servidor

↓

Container
```

---

# Resumo

O Docker Hub permite armazenar e distribuir imagens Docker.

Em um processo profissional:

```text
Código

↓

Build

↓

Imagem Docker

↓

Docker Hub

↓

Deploy
```

Ele funciona como uma ponte entre o desenvolvimento e o ambiente onde a aplicação será executada.
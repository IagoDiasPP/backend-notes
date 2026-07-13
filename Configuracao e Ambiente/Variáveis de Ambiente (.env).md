# Variáveis de Ambiente (.env)

**Objetivo:** Entender como armazenar informações sensíveis fora do código da aplicação e configurar projetos de forma segura.

---

## O que é?

Variáveis de ambiente são valores armazenados externamente à aplicação.

Elas permitem que informações como senhas e chaves sejam configuradas sem precisar colocar esses dados diretamente no código.

Exemplo:

Evitar:

```properties
spring.datasource.password=123456
```

Utilizar:

```properties
spring.datasource.password=${DATABASE_PASSWORD}
```

O valor será buscado de uma variável externa.

---

## Quando utilizar?

Utilize variáveis de ambiente para armazenar:

- Senhas de banco de dados.
- Chaves JWT.
- Tokens de API.
- Configurações específicas de ambiente.
- Informações privadas.

---

# Arquivo .env

O arquivo `.env` é uma forma comum de organizar variáveis localmente.

Exemplo:

```env
DATABASE_USERNAME=root
DATABASE_PASSWORD=123456

JWT_SECRET=minha-chave-secreta
```

---

## Utilizando no Spring Boot

Arquivo:

```yaml
application.yml
```

Exemplo:

```yaml
spring:
  datasource:
    username: ${DATABASE_USERNAME}
    password: ${DATABASE_PASSWORD}

jwt:
  secret: ${JWT_SECRET}
```

O Spring substitui automaticamente pelos valores das variáveis.

---

# Por que não enviar o .env para o GitHub?

O arquivo pode conter informações sensíveis:

```env
DATABASE_PASSWORD=senha123

JWT_SECRET=chaveprivada
```

Se esse arquivo for público:

- Outras pessoas podem acessar seu banco.
- Sua aplicação pode ficar vulnerável.
- Chaves podem ser utilizadas indevidamente.

Por isso:

Adicionar no `.gitignore`:

```gitignore
.env
```

---

# Diferença entre código e configuração

Código:

```java
public class UserService {

}
```

Pode ser versionado.

Configuração:

```env
DATABASE_PASSWORD=123456
```

Deve ficar fora do repositório.

---

# Ambientes diferentes

Uma aplicação pode ter configurações diferentes dependendo do ambiente.

Exemplo:

## Desenvolvimento

```env
DATABASE_URL=localhost
```

## Produção

```env
DATABASE_URL=servidor.com
```

O código continua igual, apenas as configurações mudam.

---

# Exemplo em projetos Spring Boot

Estrutura:

```text
Projeto

├── src
│
├── pom.xml
│
├── application.yml
│
└── .env
```

Fluxo:

```text
.env

↓

application.yml

↓

Spring Boot

↓

Aplicação configurada
```

---

# Erros comuns

- Colocar senhas diretamente no `application.yml`.
- Enviar `.env` para o GitHub.
- Compartilhar chaves privadas.
- Utilizar a mesma senha em todos os ambientes.
- Esquecer de configurar as variáveis antes de executar a aplicação.

---

# Boas práticas

- Nunca versionar arquivos com segredos.
- Utilizar variáveis de ambiente.
- Criar um arquivo de exemplo:

```text
.env.example
```

Exemplo:

```env
DATABASE_USERNAME=

DATABASE_PASSWORD=

JWT_SECRET=
```

- Documentar quais variáveis são necessárias.

---

# Resumo

Variáveis de ambiente permitem separar configuração do código.

O fluxo recomendado é:

```text
Código

+

Variáveis externas

        ↓

Aplicação configurada com segurança
```

Em projetos profissionais, senhas, tokens e chaves nunca devem ficar diretamente no código ou no GitHub.
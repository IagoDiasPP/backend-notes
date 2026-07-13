# Organização de Projetos

**Objetivo:** Entender como organizar a estrutura de um projeto de software para facilitar manutenção, crescimento e colaboração entre desenvolvedores.

---

# O que é?

Organização de projetos é a forma como os arquivos, pacotes e responsabilidades da aplicação são distribuídos.

Uma boa estrutura ajuda a:

- Encontrar códigos com facilidade.
- Separar responsabilidades.
- Reduzir acoplamento.
- Facilitar manutenção.
- Permitir crescimento da aplicação.

---

# Por que utilizar?

Projetos pequenos podem funcionar com pouca organização.

Porém, conforme a aplicação cresce, uma estrutura desorganizada causa problemas:

- Classes difíceis de encontrar.
- Código duplicado.
- Responsabilidades misturadas.
- Alterações gerando muitos impactos.

---

# Estrutura tradicional em camadas

Uma estrutura comum em aplicações Spring Boot:

```text
src/main/java

└── com.exemplo.projeto

    ├── controller

    ├── service

    ├── repository

    ├── model

    ├── dto

    ├── mapper

    ├── exception

    └── config
```

---

# Controller

Responsável pela camada HTTP.

Exemplo:

```text
controller

↓

Recebe requisições

Retorna respostas
```

Contém:

- Endpoints.
- Status HTTP.
- Validação de entrada.

Não deve conter:

- Regras de negócio.
- Acesso direto ao banco.

---

# Service

Responsável pelas regras de negócio.

Exemplo:

```text
service

↓

Processa informações

Aplica regras

Coordena operações
```

---

# Repository

Responsável pela persistência.

Exemplo:

```text
repository

↓

Comunicação com banco
```

Contém:

- Interfaces JPA.
- Consultas.
- Operações de dados.

---

# Model / Entity

Representa os objetos persistidos.

Exemplo:

```text
model

↓

Aluno

Usuario

Produto
```

Normalmente utiliza:

```java
@Entity
```

---

# DTO

Representa objetos de entrada e saída da API.

Exemplo:

```text
dto

├── request

└── response
```

Estrutura comum:

```text
dto

├── AlunoCreateDto

├── AlunoUpdateDto

└── AlunoResponseDto
```

---

# Mapper

Responsável pela conversão:

```text
Entity

↓

DTO
```

e:

```text
DTO

↓

Entity
```

Exemplo:

```text
mapper

↓

AlunoMapper
```

---

# Exception

Centraliza tratamento de erros.

Exemplo:

```text
exception

├── ResourceNotFoundException

├── GlobalExceptionHandler

└── ErrorResponse
```

---

# Config

Armazena configurações da aplicação.

Exemplos:

```text
config

├── SecurityConfig

├── OpenApiConfig

└── BeanConfig
```

---

# Exemplo de projeto Spring Boot

```text
analise-dados

src/main/java/com/projeto

├── controller

│   └── UserController.java

│

├── service

│   └── UserService.java

│

├── repository

│   └── UserRepository.java

│

├── model

│   └── User.java

│

├── dto

│   ├── request

│   └── response

│

├── mapper

│   └── UserMapper.java

│

├── exception

│   └── GlobalExceptionHandler.java

│

└── config

    └── SecurityConfig.java
```

---

# Organização por domínio

Em projetos maiores, uma alternativa é organizar por funcionalidade.

Exemplo:

```text
user

├── controller

├── service

├── repository

├── dto

└── mapper


product

├── controller

├── service

├── repository

├── dto

└── mapper
```

---

# Camadas x Domínios

## Organização por camadas

```text
controller

service

repository
```

Vantagens:

- Simples.
- Fácil para projetos pequenos.
- Muito utilizada em APIs iniciais.

---

## Organização por domínio

```text
usuario

produto

pedido
```

Vantagens:

- Melhor para projetos grandes.
- Menor impacto entre módulos.
- Escala melhor.

---

# Princípios aplicados

Uma boa organização aplica:

## Single Responsibility

Cada pacote possui uma responsabilidade.

---

## Low Coupling

Pouca dependência entre partes.

---

## High Cohesion

Código relacionado fica junto.

---

# Cola rápida

### Controller

HTTP.

---

### Service

Regra de negócio.

---

### Repository

Persistência.

---

### Entity

Dados do domínio.

---

### DTO

Comunicação.

---

### Mapper

Conversão.

---

### Exception

Tratamento de erros.

---

### Config

Configurações.

---

# Quando utilizar?

Utilize uma boa organização quando:

- O projeto possui várias funcionalidades.
- Mais desenvolvedores trabalham juntos.
- A aplicação precisa crescer.
- Existe necessidade de manutenção frequente.

---

# Erros comuns

- Colocar tudo no mesmo pacote.
- Criar classes gigantes.
- Misturar Controller com Service.
- Criar DTOs dentro de Entity.
- Espalhar configurações pela aplicação.
- Criar pacotes sem responsabilidade clara.

---

# Boas práticas

- Organizar por responsabilidade.
- Manter nomes claros.
- Separar configurações.
- Criar pacotes conforme necessidade real.
- Evitar estruturas profundas sem necessidade.
- Escolher arquitetura adequada ao tamanho do projeto.

---

# Resumo

Uma boa organização de projeto facilita evolução e manutenção.

Estrutura comum:

```text
Controller

↓

Service

↓

Repository

↓

Entity

↓

Banco
```

Com componentes auxiliares:

```text
DTO

Mapper

Exception

Config
```

A organização correta não é apenas estética: ela reduz complexidade e permite que o projeto cresça de forma sustentável.
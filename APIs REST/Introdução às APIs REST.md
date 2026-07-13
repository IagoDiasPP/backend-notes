# Introdução às APIs REST

**Objetivo:** Entender o conceito de APIs REST, como elas funcionam e como são utilizadas para comunicação entre sistemas.

---

# O que é uma API?

API (Application Programming Interface) é uma interface que permite a comunicação entre diferentes sistemas.

Ela define uma forma padronizada para que uma aplicação possa solicitar ou enviar informações para outra.

Exemplo:

```text
Aplicação Web

↓

API

↓

Banco de Dados
```

A aplicação cliente não acessa diretamente o banco. Ela se comunica através da API.

---

# O que é REST?

REST (Representational State Transfer) é um estilo arquitetural utilizado para criar APIs baseadas no protocolo HTTP.

Uma API REST utiliza recursos e operações padronizadas para comunicação.

Exemplo:

```text
/api/alunos
```

Representa um recurso:

```text
Aluno
```

---

# Recursos

Em uma API REST, tudo é tratado como um recurso.

Exemplos:

```text
/alunos

/usuarios

/produtos

/pedidos
```

Cada recurso possui uma identificação através de uma URL.

---

# Como funciona uma API REST?

Fluxo básico:

```text
Cliente

↓

Requisição HTTP

↓

API REST

↓

Processamento

↓

Resposta HTTP

↓

Cliente
```

---

# Requisição HTTP

Uma requisição possui:

- Método HTTP.
- URL.
- Headers.
- Body.

Exemplo:

```http
POST /api/alunos

Content-Type: application/json
```

Body:

```json
{
    "nome": "João",
    "email": "joao@email.com"
}
```

---

# Resposta HTTP

A API retorna:

- Status code.
- Headers.
- Body.

Exemplo:

```http
200 OK
```

```json
{
    "id": 1,
    "nome": "João"
}
```

---

# REST é Stateless

Uma das principais características do REST é ser Stateless.

Isso significa:

```text
Cada requisição contém todas as informações necessárias.
```

O servidor não mantém estado entre requisições.

Exemplo com JWT:

```text
Requisição 1

Authorization: Bearer token


Requisição 2

Authorization: Bearer token
```

Cada requisição possui sua autenticação.

---

# JSON

O formato mais utilizado em APIs REST é:

```text
JSON
```

Exemplo:

```json
{
    "nome": "Maria",
    "idade": 25
}
```

Vantagens:

- Leve.
- Fácil leitura.
- Suportado por praticamente todas linguagens.

---

# API REST no Spring Boot

No Spring Boot, uma API REST normalmente utiliza:

## @RestController

Define um Controller REST.

Exemplo:

```java
@RestController
@RequestMapping("/alunos")
public class AlunoController {


}
```

---

## @GetMapping

Busca dados.

```java
@GetMapping("/{id}")
public ResponseEntity<?> findById(){

}
```

---

## @PostMapping

Cria recursos.

```java
@PostMapping
public ResponseEntity<?> create(){

}
```

---

# Exemplo de fluxo completo

Cadastrar aluno:

```text
Cliente

↓

POST /alunos

↓

AlunoController

↓

AlunoService

↓

AlunoRepository

↓

Banco

↓

Resposta JSON
```

---

# API REST x Aplicação tradicional

Aplicação tradicional:

```text
Servidor

↓

Gera HTML

↓

Usuário visualiza página
```

---

API REST:

```text
Cliente

↓

Solicita dados

↓

API retorna JSON
```

O cliente pode ser:

- Front-end web.
- Aplicativo mobile.
- Outro sistema.

---

# Vantagens de APIs REST

- Separação entre front-end e back-end.
- Fácil integração entre sistemas.
- Escalabilidade.
- Padronização de comunicação.
- Independência de tecnologia.

---

# Cola rápida

### API

Interface de comunicação entre sistemas.

---

### REST

Estilo arquitetural baseado em HTTP.

---

### Recurso

Representa uma entidade da aplicação.

Exemplo:

```text
/alunos
```

---

### Stateless

Servidor não guarda estado da requisição.

---

### JSON

Formato padrão de troca de dados.

---

# Quando utilizar?

Utilize APIs REST quando:

- O sistema possui front-end separado.
- Existe aplicativo mobile.
- Outros sistemas precisam consumir dados.
- É necessário criar integrações.

---

# Erros comuns

- Criar URLs baseadas em ações.

Exemplo ruim:

```text
/alunos/buscarTodos
```

Melhor:

```text
/alunos
```

---

- Usar métodos HTTP incorretamente.
- Retornar dados desnecessários.
- Não padronizar respostas.
- Ignorar códigos HTTP.

---

# Boas práticas

- Utilizar recursos como substantivos nas URLs.
- Utilizar corretamente métodos HTTP.
- Retornar status codes adequados.
- Utilizar DTOs nas respostas.
- Documentar a API.
- Manter respostas padronizadas.

---

# Resumo

APIs REST permitem comunicação entre sistemas utilizando HTTP.

Fluxo:

```text
Cliente

↓

HTTP Request

↓

API REST

↓

Processamento

↓

HTTP Response

↓

Cliente
```

No Spring Boot, APIs REST são construídas utilizando Controllers, Services, Repositories e DTOs para criar aplicações organizadas e fáceis de integrar.
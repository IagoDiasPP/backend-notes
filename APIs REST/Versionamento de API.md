# Versionamento de API

**Objetivo:** Entender como versionar APIs REST para permitir evolução do sistema sem quebrar clientes existentes.

---

# O que é?

Versionamento de API é a prática de criar versões diferentes de uma API para controlar mudanças em sua estrutura e comportamento.

Uma API pode evoluir com o tempo:

- Novos campos.
- Novos recursos.
- Mudanças de regras.
- Alterações no formato das respostas.

O versionamento permite realizar essas mudanças mantendo compatibilidade.

---

# Por que utilizar?

Imagine uma API utilizada por:

- Aplicação web.
- Aplicativo mobile.
- Sistemas externos.

A API possui:

```http
GET /usuarios
```

Retornando:

```json
{
    "nome": "João",
    "email": "joao@email.com"
}
```

Após uma mudança, a resposta passa a ser:

```json
{
    "nomeCompleto": "João Silva",
    "email": "joao@email.com"
}
```

Clientes antigos podem parar de funcionar.

O versionamento evita esse problema.

---

# Formas de versionar uma API

Existem diferentes estratégias:

- Versionamento por URL.
- Versionamento por Header.
- Versionamento por Query Parameter.

---

# Versionamento por URL

É a forma mais comum.

A versão faz parte do endereço.

Exemplo:

```http
GET /api/v1/alunos
```

Nova versão:

```http
GET /api/v2/alunos
```

---

## Exemplo no Spring Boot

Versão 1:

```java
@RestController
@RequestMapping("/api/v1/alunos")
public class AlunoControllerV1 {


}
```

Versão 2:

```java
@RestController
@RequestMapping("/api/v2/alunos")
public class AlunoControllerV2 {


}
```

---

# Versionamento por Header

A versão é enviada no cabeçalho HTTP.

Exemplo:

```http
GET /api/alunos

Accept-Version: v1
```

ou:

```http
Accept: application/vnd.api.v1+json
```

Vantagem:

- URLs mais limpas.

Desvantagem:

- Menos visível.
- Mais difícil de testar.

---

# Versionamento por Query Parameter

A versão é enviada como parâmetro.

Exemplo:

```http
GET /api/alunos?version=1
```

É simples, mas menos utilizado.

---

# Quando criar uma nova versão?

Nem toda alteração precisa gerar uma nova versão.

---

# Mudanças que normalmente NÃO quebram clientes

Exemplo:

Adicionar um campo:

Antes:

```json
{
    "nome": "João"
}
```

Depois:

```json
{
    "nome": "João",
    "idade": 25
}
```

Clientes antigos normalmente continuam funcionando.

---

# Mudanças que quebram clientes

Exemplo:

Alterar nome de campo:

Antes:

```json
{
    "nome": "João"
}
```

Depois:

```json
{
    "nomeCompleto": "João Silva"
}
```

---

Remover campos:

Antes:

```json
{
    "nome": "João",
    "email": "email@email.com"
}
```

Depois:

```json
{
    "nome": "João"
}
```

---

Alterar comportamento:

Exemplo:

Antes:

```text
GET /usuarios

Retorna todos usuários
```

Depois:

```text
GET /usuarios

Retorna apenas usuários ativos
```

---

# Versionamento e DTOs

DTOs ajudam no versionamento.

Sem DTO:

```text
Entity

↓

API
```

Uma alteração no banco pode quebrar consumidores.

Com DTO:

```text
Entity

↓

Mapper

↓

DTO v1

DTO v2
```

É possível manter diferentes contratos.

---

# Exemplo de estrutura

```text
controller

├── v1

│   └── AlunoController

│

└── v2

    └── AlunoController
```

---

DTOs:

```text
dto

├── v1

│   └── AlunoResponseDto

│

└── v2

    └── AlunoResponseDto
```

---

# Versionamento no projeto analise-dados

Uma estrutura possível:

```text
controller

└── v1

    └── AnaliseController


dto

└── v1

    ├── AnaliseRequestDto

    └── AnaliseResponseDto
```

Caso futuramente exista uma mudança grande:

```text
controller

├── v1

└── v2
```

---

# Boas práticas

- Evitar criar versões sem necessidade.
- Manter versões antigas durante uma transição.
- Documentar mudanças entre versões.
- Utilizar DTOs para controlar contratos.
- Comunicar descontinuação de versões.

---

# Cola rápida

### Versionamento

Controla evolução da API.

---

### Mais utilizado:

```text
/api/v1/recurso
```

---

### Nova versão quando:

- Contrato quebra.
- Resposta muda.
- Comportamento muda.

---

### DTO ajuda:

Manter contratos independentes da implementação interna.

---

# Erros comuns

- Alterar uma API em produção sem versão.
- Criar uma nova versão para qualquer mudança pequena.
- Remover versões antigas imediatamente.
- Misturar regras de v1 e v2.

---

# Resumo

Versionamento permite evoluir uma API sem quebrar seus consumidores.

Fluxo:

```text
API v1

↓

Novas necessidades

↓

API v2

↓

Clientes migram gradualmente
```

Uma API bem versionada consegue crescer mantendo estabilidade e compatibilidade.
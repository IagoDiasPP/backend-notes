# CORS Avançado

**Objetivo:** Entender como funciona o CORS, por que ele existe e como configurá-lo corretamente em aplicações com frontend e backend separados.

---

# O que é CORS?

CORS (Cross-Origin Resource Sharing) é um mecanismo de segurança dos navegadores que controla requisições entre origens diferentes.

Exemplo:

```text
Frontend

localhost:3000

↓

Backend

localhost:8080
```

Como são origens diferentes, o navegador aplica regras de CORS.

---

# O que é uma Origin?

Uma origin é formada por:

```text
Protocolo

+

Domínio

+

Porta
```

Exemplo:

```text
http://localhost:3000
```

Diferença:

```text
http://localhost:3000

≠

http://localhost:8080
```

---

# Por que o CORS existe?

Para impedir que sites maliciosos façam requisições usando a sessão de um usuário sem permissão.

Exemplo:

```text
Usuário logado

↓

Site malicioso tenta acessar API

↓

Navegador bloqueia
```

---

# Como funciona?

O navegador envia uma requisição inicial para verificar permissão.

Essa verificação é chamada:

```text
Preflight Request
```

Normalmente utiliza:

```http
OPTIONS
```

---

# Exemplo de fluxo

```text
Frontend

↓

OPTIONS /usuarios

↓

Backend responde permitido

↓

GET /usuarios

↓

Resposta
```

---

# Headers importantes

## Access-Control-Allow-Origin

Define quais origens podem acessar.

Exemplo:

```http
Access-Control-Allow-Origin:
http://localhost:3000
```

---

## Access-Control-Allow-Methods

Define métodos permitidos.

Exemplo:

```text
GET

POST

PUT

DELETE
```

---

## Access-Control-Allow-Headers

Define headers aceitos.

Exemplo:

```text
Authorization

Content-Type
```

---

# CORS com JWT

Quando utiliza JWT:

```http
Authorization: Bearer token
```

O backend precisa permitir o header:

```text
Authorization
```

Caso contrário, o navegador bloqueia a requisição.

---

# Configuração no Spring Boot

Exemplo:

```java
@Configuration
public class CorsConfig {

}
```

Normalmente configurado junto ao:

```text
SecurityFilterChain
```

---

# CORS x Segurança do Backend

CORS é uma proteção do navegador.

Ele não substitui:

```text
JWT

Autorização

Permissões
```

O backend ainda deve validar acesso.

---

# Quando configurar?

Configure quando:

- Frontend e backend estão separados.
- Usa React, Angular ou Vue.
- Possui APIs consumidas pelo navegador.

---

# Erros comuns

- Liberar todas as origens:

```text
*
```

em produção.

- Permitir métodos desnecessários.
- Esquecer o header Authorization.
- Confundir CORS com autenticação.

---

# Boas práticas

- Permitir apenas origens necessárias.
- Configurar métodos específicos.
- Usar HTTPS em produção.
- Manter regras de acesso restritas.

---

# Cola rápida

### CORS

Controle de acesso entre origens diferentes no navegador.

---

### Fluxo

```text
Frontend

↓

Preflight OPTIONS

↓

Backend autoriza

↓

Requisição real
```

---

# Resumo

CORS controla quais aplicações frontend podem acessar uma API através do navegador.

Fluxo:

```text
Origem diferente

↓

Navegador verifica CORS

↓

Backend permite ou bloqueia
```

É essencial em arquiteturas modernas com frontend e backend separados.
```
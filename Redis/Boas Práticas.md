# Boas Práticas

**Objetivo:** Entender as principais boas práticas ao utilizar Redis em aplicações backend, evitando problemas de desempenho, inconsistência de dados e uso incorreto do cache.

---

# Utilize Redis para o propósito correto

Redis é principalmente utilizado para dados temporários e de acesso rápido.

Utilize para:

- Cache.
- Sessões.
- Tokens temporários.
- Filas.
- Dados frequentemente acessados.

Exemplo:

```text
Lista de produtos mais acessados

↓

Redis

↓

Resposta rápida
```

---

Não utilize Redis como banco principal sem necessidade.

Exemplo ruim:

```text
Usuários

Pedidos

Pagamentos

↓

Somente Redis
```

Problemas:

- Dados podem ser perdidos.
- Falta de relacionamentos.
- Não substitui bancos relacionais.

Arquitetura recomendada:

```text
PostgreSQL

↓

Dados permanentes


Redis

↓

Dados temporários
```

---

# Defina uma estratégia de cache

Antes de adicionar Redis, defina:

- Qual dado será armazenado?
- Quanto tempo ficará disponível?
- Quando será atualizado?
- Quando será removido?

Exemplo:

```text
Produto

↓

Cache por 10 minutos

↓

Atualização remove cache
```

---

# Utilize nomes de chave organizados

As chaves devem ser fáceis de identificar.

Exemplos bons:

```text
usuario:100

produto:50

relatorio:2026:01
```

Evite:

```text
abc123

dados

teste
```

Uma boa organização facilita:

- Manutenção.
- Monitoramento.
- Debug.

---

# Utilize TTL sempre que possível

Dados temporários devem possuir tempo de expiração.

Exemplo:

```text
token:123

TTL: 15 minutos
```

Benefícios:

- Evita crescimento infinito.
- Libera memória automaticamente.
- Mantém informações atualizadas.

---

# Evite armazenar objetos muito grandes

O Redis trabalha em memória.

Guardar objetos gigantes pode causar:

- Alto consumo de RAM.
- Lentidão.
- Aumento de custo.

Exemplo ruim:

```text
Relatório completo com milhões de registros

↓

Redis
```

Melhor:

```text
Resumo do relatório

↓

Redis
```

---

# Pense na invalidação do cache

Um dos maiores desafios é saber quando remover ou atualizar dados.

Exemplo:

Banco:

```text
Produto

Preço: 100
```

Cache:

```text
Produto

Preço: 100
```

Atualização:

```text
Preço: 150
```

Se o cache não for atualizado:

```text
Banco ≠ Cache
```

---

# Estratégias comuns

## Remover após alteração

Exemplo:

```java
redisTemplate.delete("produto:1");
```

Fluxo:

```text
Atualiza banco

↓

Remove cache

↓

Próxima consulta busca novamente
```

---

## Atualizar cache

Fluxo:

```text
Atualiza banco

↓

Atualiza Redis

↓

Dados sincronizados
```

---

# Não armazenar informações sensíveis sem proteção

Evite salvar diretamente:

- Senhas.
- Tokens importantes.
- Dados privados.

Exemplo ruim:

```text
senha_usuario

↓

Redis
```

Sempre avaliar:

- Necessidade.
- Criptografia.
- Tempo de armazenamento.

---

# Controle de memória

Redis utiliza memória RAM.

É importante acompanhar:

- Quantidade de dados.
- Tamanho das chaves.
- Quantidade de registros.

Comandos úteis:

Ver informações:

```bash
INFO
```

Ver tamanho:

```bash
MEMORY USAGE chave
```

---

# Utilize ambientes separados

Não misture dados de desenvolvimento e produção.

Exemplo:

Desenvolvimento:

```text
redis-dev
```

Produção:

```text
redis-prod
```

Isso evita:

- Dados incorretos.
- Problemas durante testes.

---

# Configure persistência quando necessário

Redis normalmente trabalha em memória, mas possui opções de persistência.

Exemplos:

- RDB.
- AOF.

Utilizadas quando os dados precisam sobreviver a reinicializações.

---

# Monitore o Redis

Em produção, acompanhe:

- Uso de memória.
- Quantidade de chaves.
- Tempo de resposta.
- Taxa de acertos do cache.

Métricas importantes:

```text
Cache Hit

↓

Encontrou no cache


Cache Miss

↓

Precisou buscar no banco
```

---

# Cache Hit x Cache Miss

## Cache Hit

O dado está disponível.

Fluxo:

```text
Aplicação

↓

Redis

↓

Resposta
```

---

## Cache Miss

O dado não está no cache.

Fluxo:

```text
Aplicação

↓

Redis

↓

Banco

↓

Salva cache
```

O objetivo é aumentar a quantidade de Cache Hit.

---

# Utilize Redis com responsabilidade

Adicionar cache nem sempre melhora a aplicação.

Exemplo:

Consulta simples:

```text
SELECT * FROM usuario WHERE id = 1
```

Pode não precisar de Redis.

Já:

```text
Relatório pesado

↓

Processamento de minutos
```

Pode se beneficiar muito.

---

# Redis no projeto analise-dados

Um uso adequado seria:

```text
Usuário solicita análise

↓

Service verifica Redis

↓

Existe resultado?

↓

Sim → retorna

↓

Não → processa dados

↓

Salva resultado com TTL
```

---

# Boas práticas em Spring Boot

- Manter lógica de cache no Service.
- Não colocar Redis diretamente no Controller.
- Utilizar `@Cacheable` quando possível.
- Configurar TTL.
- Utilizar variáveis de ambiente.
- Separar configurações por ambiente.

Exemplo:

```text
Controller

↓

Service

↓

Cache

↓

Repository
```

---

# Erros comuns

- Usar Redis como substituto do banco.
- Armazenar tudo em cache.
- Não definir TTL.
- Ignorar inconsistência de dados.
- Salvar informações sensíveis.
- Criar chaves desorganizadas.
- Não monitorar memória.

---

# Cola rápida

### Redis

Cache e armazenamento rápido em memória.

---

### Boas práticas:

```text
Definir TTL

↓

Organizar chaves

↓

Controlar memória

↓

Planejar invalidação

↓

Monitorar
```

---

### Arquitetura comum:

```text
Controller

↓

Service

↓

Redis

↓

PostgreSQL
```

---

# Resumo

Redis é uma ferramenta poderosa quando utilizada corretamente.

As principais práticas são:

- Usar Redis para dados temporários.
- Definir tempo de expiração.
- Controlar crescimento do cache.
- Planejar atualização dos dados.
- Monitorar desempenho.

Em aplicações Spring Boot profissionais, Redis normalmente funciona como uma camada de otimização entre a aplicação e o banco de dados principal.
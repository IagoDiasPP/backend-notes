# Cache

**Objetivo:** Entender o conceito de cache, por que ele é utilizado, como funciona e como ele melhora o desempenho de aplicações backend.

---

# O que é?

Cache é uma técnica utilizada para armazenar temporariamente dados que são acessados com frequência.

O objetivo é evitar operações repetidas e diminuir o tempo de resposta da aplicação.

Fluxo sem cache:

```text
Cliente

↓

Aplicação

↓

Banco de Dados

↓

Resposta
```

Fluxo com cache:

```text
Cliente

↓

Aplicação

↓

Cache

↓

Resposta rápida
```

---

# Por que utilizar cache?

Algumas operações podem ser custosas.

Exemplo:

- Consultas complexas no banco.
- Cálculos demorados.
- Chamadas para APIs externas.
- Processamento de grandes volumes de dados.

O cache evita executar novamente uma operação que já foi realizada.

---

# Exemplo sem cache

Imagine uma API que busca um relatório:

```text
GET /relatorios/1
```

Sem cache:

```text
Usuário solicita relatório

↓

Spring Boot

↓

Consulta PostgreSQL

↓

Processa dados

↓

Retorna resposta
```

Toda nova solicitação repete o processo.

---

# Exemplo com cache

Primeira solicitação:

```text
Usuário solicita relatório

↓

Spring Boot

↓

Consulta PostgreSQL

↓

Salva resultado no Redis

↓

Retorna resposta
```

Próximas solicitações:

```text
Usuário solicita relatório

↓

Spring Boot

↓

Redis

↓

Retorna resposta
```

---

# Cache x Banco de Dados

Cache não substitui o banco principal.

Arquitetura comum:

```text
Aplicação

↓

Cache

↓

Banco de Dados
```

Responsabilidades:

## Banco de Dados

Armazena:

- Dados permanentes.
- Informações importantes.
- Histórico.

---

## Cache

Armazena:

- Dados temporários.
- Resultados frequentes.
- Informações que podem ser recriadas.

---

# Tipos de cache

Existem diferentes níveis de cache.

---

# Cache em memória da aplicação

O dado fica dentro da própria aplicação.

Exemplo:

```text
Spring Boot

↓

Memória da JVM
```

Vantagem:

- Muito rápido.

Desvantagem:

- Perdido quando a aplicação reinicia.
- Não compartilhado entre múltiplas instâncias.

---

# Cache distribuído

O cache fica em um serviço separado.

Exemplo:

```text
Aplicação

↓

Redis
```

Vantagens:

- Compartilhado entre servidores.
- Mantém dados fora da aplicação.
- Ideal para ambientes escaláveis.

---

# Cache local x Redis

## Cache local

```text
Servidor 1

↓

Memória própria
```

Problema:

```text
Servidor 2

↓

Não possui o mesmo cache
```

---

## Redis

```text
Servidor 1

        ↓

      Redis

        ↑

Servidor 2
```

Todos acessam o mesmo cache.

---

# Quando utilizar cache?

Utilize quando:

- Dados são consultados frequentemente.
- Dados mudam pouco.
- Consultas são pesadas.
- A resposta pode ser reaproveitada.

Exemplos:

- Lista de produtos.
- Dados de usuários.
- Configurações do sistema.
- Relatórios.
- Rankings.

---

# Quando NÃO utilizar cache?

Evite quando:

- Dados mudam constantemente.
- Informação precisa estar sempre atualizada.
- O custo de consultar o banco é baixo.

Exemplo:

Saldo bancário em tempo real:

```text
Cache pode retornar informação desatualizada
```

---

# Cache e consistência de dados

Um dos maiores desafios do cache é manter os dados atualizados.

Exemplo:

Banco:

```text
Produto

Preço: R$100
```

Cache:

```text
Produto

Preço: R$100
```

Alteração no banco:

```text
Preço: R$120
```

Agora:

```text
Banco ≠ Cache
```

Esse problema é chamado de:

```text
Cache inconsistente
```

---

# Estratégias de atualização

Existem algumas estratégias:

---

# Cache Aside

A aplicação controla o cache.

Fluxo:

```text
Buscar dado

↓

Existe no cache?

↓

Sim → retorna

↓

Não → busca banco

↓

Salva no cache
```

É uma das estratégias mais utilizadas.

---

# Write Through

A escrita atualiza os dois locais.

Fluxo:

```text
Salvar dado

↓

Atualiza banco

↓

Atualiza cache
```

---

# Write Behind

A aplicação salva primeiro no cache e depois persiste no banco.

Fluxo:

```text
Salvar

↓

Cache

↓

Banco posteriormente
```

---

# Exemplo em uma API Spring Boot

Buscar usuário:

```text
GET /usuarios/1
```

Fluxo:

```text
Controller

↓

Service

↓

Redis

↓

PostgreSQL
```

A lógica:

```text
1 - Verifica Redis

2 - Se existir, retorna

3 - Caso contrário, busca banco

4 - Salva Redis

5 - Retorna
```

---

# Cache e desempenho

O cache melhora:

- Tempo de resposta.
- Quantidade de consultas ao banco.
- Capacidade de atender usuários.

Exemplo:

Sem cache:

```text
1000 usuários

↓

1000 consultas no banco
```

Com cache:

```text
1000 usuários

↓

1 consulta no banco

↓

999 respostas pelo cache
```

---

# Cache no projeto analise-dados

Um exemplo:

Processamento de análise:

```text
Relatório mensal

↓

Processamento pesado

↓

Resultado salvo no Redis
```

Próximo acesso:

```text
Solicitação do relatório

↓

Redis

↓

Resposta imediata
```

---

# Boas práticas

- Definir quais dados realmente precisam de cache.
- Definir tempo de expiração.
- Monitorar o tamanho do cache.
- Evitar armazenar dados sensíveis sem necessidade.
- Pensar na atualização dos dados.

---

# Erros comuns

- Colocar tudo no cache.
- Esquecer que dados podem ficar desatualizados.
- Não definir expiração.
- Usar cache para informações críticas.
- Não possuir estratégia de invalidação.

---

# Cola rápida

### Cache

Armazenamento temporário de dados.

---

### Objetivo

Evitar processamento repetido.

---

### Cache comum:

```text
Aplicação

↓

Redis

↓

Banco
```

---

### Estratégia mais comum:

```text
Cache Aside
```

---

# Resumo

Cache é uma técnica utilizada para melhorar desempenho armazenando temporariamente informações acessadas com frequência.

Em aplicações Spring Boot, o Redis é frequentemente utilizado como cache distribuído, reduzindo consultas ao banco e tornando a aplicação mais rápida e escalável.
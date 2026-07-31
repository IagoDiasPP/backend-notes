# Reflection

**Objetivo:** Entender como funciona Reflection em Java, como acessar informações de classes em tempo de execução e por que frameworks como Spring e Hibernate utilizam esse recurso.

---

# O que é Reflection?

Reflection é uma API do Java que permite que uma aplicação analise e manipule classes durante a execução.

Normalmente, o código Java conhece suas classes durante a compilação.

Com Reflection, é possível descobrir informações sobre uma classe em tempo de execução.

Exemplo:

```text
Classe Java

↓

Reflection

↓

Analisar atributos, métodos e construtores
```

---

# Como funciona?

A Reflection utiliza informações armazenadas pela JVM sobre as classes carregadas.

Essas informações podem ser acessadas através da classe:

```java
Class
```

Exemplo:

```java
Class<?> classe = Usuario.class;
```

Agora podemos acessar informações da classe `Usuario`.

---

# Obtendo informações de uma classe

Exemplo:

```java
Class<?> classe = Usuario.class;

System.out.println(classe.getName());
```

Resultado:

```text
com.projeto.Usuario
```

---

# Acessando métodos

Reflection permite consultar os métodos existentes em uma classe.

Exemplo:

```java
Method[] methods = classe.getDeclaredMethods();

for(Method method : methods){

    System.out.println(method.getName());

}
```

Resultado:

```text
save

update

delete
```

---

# Acessando atributos

Também é possível acessar os atributos de uma classe.

Exemplo:

```java
Field[] fields = classe.getDeclaredFields();

for(Field field : fields){

    System.out.println(field.getName());

}
```

---

# Criando objetos com Reflection

Também é possível criar objetos dinamicamente.

Exemplo:

```java
Class<?> classe = Usuario.class;

Usuario usuario =
        (Usuario) classe
        .getDeclaredConstructor()
        .newInstance();
```

A criação acontece em tempo de execução.

---

# Reflection e Anotações

Reflection é muito utilizada junto com anotações.

Exemplo:

```java
@Entity
public class Usuario {

}
```

O framework pode utilizar Reflection para descobrir:

```text
Classe possui @Entity?

↓

Sim

↓

Tratar como uma entidade do banco
```

---

# Reflection no Spring

O Spring utiliza Reflection em várias funcionalidades.

Exemplos:

- Injeção de dependência.
- Criação de Beans.
- Leitura de anotações.
- Configuração automática.

Exemplo:

```java
@Service
public class UsuarioService {

}
```

O Spring identifica:

```text
@Service

↓

Reflection

↓

Cria Bean

↓

Disponibiliza no contexto
```

---

# Reflection no Hibernate/JPA

O Hibernate também utiliza Reflection para trabalhar com entidades.

Exemplo:

```java
@Entity
public class Usuario {

    private String nome;

}
```

O Hibernate consegue:

- Identificar atributos.
- Criar objetos.
- Mapear campos para colunas.
- Manipular dados.

---

# Vantagens da Reflection

Principais benefícios:

- Maior flexibilidade.
- Permite criação de frameworks.
- Facilita configurações dinâmicas.
- Permite trabalhar com código desconhecido em tempo de compilação.

---

# Desvantagens da Reflection

Apesar de poderosa, Reflection possui custos.

Problemas:

- Pode ser mais lenta que chamadas diretas.
- Diminui a segurança de tipos.
- Pode dificultar manutenção.
- Pode esconder erros que seriam encontrados na compilação.

---

# Reflection x Código tradicional

Código tradicional:

```java
Usuario usuario = new Usuario();

usuario.setNome("Iago");
```

A classe é conhecida em tempo de compilação.

---

Com Reflection:

```text
Classe desconhecida

↓

Analisar em tempo de execução

↓

Criar objeto

↓

Executar método
```

---

# Reflection em aplicações Spring Boot

Em uma API Spring Boot, Reflection aparece por trás de várias funcionalidades.

Exemplo:

```text
Aplicação inicia

↓

Spring lê classes

↓

Encontra anotações

↓

Cria Beans

↓

Injeta dependências
```

Exemplos de anotações analisadas:

```java
@Component

@Service

@Repository

@Entity

@Autowired
```

---

# Quando utilizar?

Normalmente desenvolvedores não utilizam Reflection diretamente no dia a dia.

Ela é mais comum em:

- Criação de frameworks.
- Bibliotecas genéricas.
- Ferramentas de mapeamento.
- Processadores de anotações.
- Bibliotecas de serialização.

---

# Erros comuns

- Usar Reflection sem necessidade.
- Ignorar perda de segurança de tipos.
- Acessar campos privados sem cuidado.
- Criar soluções complexas quando código normal resolveria.
- Esquecer o impacto de performance.

---

# Boas práticas

- Preferir código tradicional quando possível.
- Usar Reflection em casos onde ela realmente agrega valor.
- Evitar abuso em partes críticas de performance.
- Utilizar APIs e frameworks existentes antes de criar soluções próprias.
- Entender o funcionamento interno antes de utilizar.

---

# Cola rápida

### Reflection

API Java para analisar e manipular classes em tempo de execução.

---

### Class

Representa uma classe carregada pela JVM.

---

### Uso principal

Frameworks e bibliotecas que precisam trabalhar dinamicamente.

---

### Spring e Hibernate

Utilizam Reflection para ler classes, anotações e criar objetos.

---

# Resumo

Reflection permite que Java descubra informações sobre classes durante a execução.

Ela é uma das tecnologias que tornam possíveis frameworks como Spring e Hibernate.

Fluxo:

```text
Classe Java

↓

Reflection

↓

Análise em runtime

↓

Execução dinâmica
```

Apesar de poderosa, deve ser utilizada com cuidado devido ao impacto em performance e manutenção.
# Annotations Customizadas

**Objetivo:** Entender como criar e utilizar anotações próprias em Java e como elas permitem adicionar comportamentos personalizados em aplicações.

---

# O que são Annotations?

Annotations são metadados adicionados ao código Java para fornecer informações adicionais sobre classes, métodos, atributos ou outros elementos.

Exemplo de anotação:

```java
@Entity
public class Usuario {

}
```

A anotação:

```java
@Entity
```

não executa uma ação diretamente.

Ela apenas informa algo para algum mecanismo, como o Hibernate.

---

# O que são Annotations Customizadas?

Annotations customizadas são anotações criadas pelo próprio desenvolvedor.

Elas permitem criar marcações próprias para serem interpretadas pela aplicação.

Exemplo:

```java
@Auditar
public void salvar(){

}
```

A aplicação pode interpretar:

```text
Encontrou @Auditar

↓

Executar lógica de auditoria
```

---

# Criando uma Annotation

Uma annotation é criada utilizando:

```java
@interface
```

Exemplo:

```java
public @interface Auditar {

}
```

Agora existe uma nova anotação chamada:

```text
@Auditar
```

---

# Retention

Define por quanto tempo a anotação ficará disponível.

Utilizamos:

```java
@Retention
```

Exemplo:

```java
@Retention(RetentionPolicy.RUNTIME)
public @interface Auditar {

}
```

---

# Principais tipos de Retention

## SOURCE

Disponível apenas no código fonte.

Depois da compilação, a anotação é removida.

Exemplo:

```text
Código Java

↓

Compilação

↓

Anotação removida
```

---

## CLASS

Fica presente no arquivo `.class`, mas não fica disponível durante a execução.

É o padrão caso nenhuma definição seja feita.

---

## RUNTIME

Fica disponível durante a execução da aplicação.

É o mais utilizado quando usamos Reflection.

Exemplo:

```java
@Retention(RetentionPolicy.RUNTIME)
```

Fluxo:

```text
Classe carregada

↓

Reflection acessa anotação

↓

Executa comportamento
```

---

# Target

Define onde a anotação pode ser utilizada.

Utilizamos:

```java
@Target
```

Exemplo:

```java
@Target(ElementType.METHOD)
public @interface Auditar {

}
```

Agora ela só pode ser utilizada em métodos.

---

# Principais Targets

## TYPE

Usado em classes e interfaces.

Exemplo:

```java
@MinhaAnnotation
public class Usuario {

}
```

---

## METHOD

Usado em métodos.

Exemplo:

```java
@MinhaAnnotation
public void salvar(){

}
```

---

## FIELD

Usado em atributos.

Exemplo:

```java
@MinhaAnnotation
private String nome;
```

---

## PARAMETER

Usado em parâmetros de métodos.

Exemplo:

```java
public void salvar(
    @MinhaAnnotation String nome
){

}
```

---

# Annotation com valores

Uma annotation também pode receber informações.

Exemplo:

```java
public @interface Log {

    String value();

}
```

Uso:

```java
@Log("Cadastro de usuário")
public void salvar(){

}
```

---

# Lendo Annotations com Reflection

Para utilizar uma annotation, normalmente precisamos de algum mecanismo que faça a leitura.

Exemplo:

Annotation:

```java
@Retention(RetentionPolicy.RUNTIME)
public @interface Auditar {

}
```

Classe:

```java
public class UsuarioService {

    @Auditar
    public void salvar(){

    }

}
```

Leitura:

```java
Method method = UsuarioService.class
        .getMethod("salvar");


if(method.isAnnotationPresent(Auditar.class)){

    System.out.println("Método auditado");

}
```

Fluxo:

```text
Annotation criada

↓

Aplicada no código

↓

Reflection identifica

↓

Executa comportamento
```

---

# Annotations no Spring

O Spring utiliza muitas annotations internamente.

Exemplos:

```java
@Component

@Service

@RestController

@Transactional
```

O funcionamento é baseado em leitura de metadados e Reflection.

Exemplo:

```java
@Service
public class UsuarioService {

}
```

Fluxo:

```text
Spring inicia

↓

Lê @Service

↓

Cria Bean

↓

Disponibiliza no contexto
```

---

# Exemplo de uso prático

Uma annotation para marcar métodos que precisam de log.

Criando:

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface LogExecucao {

}
```

Utilizando:

```java
@LogExecucao
public void criarUsuario(){

}
```

A aplicação pode identificar esses métodos e registrar informações automaticamente.

---

# Quando utilizar?

Annotations customizadas são úteis quando:

- Existe uma regra repetida em vários lugares.
- É necessário criar comportamentos automáticos.
- É necessário marcar classes ou métodos.
- Está criando bibliotecas ou frameworks.

Exemplos:

- Auditoria.
- Validações.
- Logs.
- Controle de permissões.
- Configurações personalizadas.

---

# Erros comuns

- Criar annotations para problemas simples.
- Esquecer `RetentionPolicy.RUNTIME` ao utilizar Reflection.
- Não definir corretamente o `Target`.
- Criar muitas annotations difíceis de entender.
- Utilizar annotation quando um método comum resolveria.

---

# Boas práticas

- Criar annotations apenas quando houver necessidade real.
- Utilizar nomes claros e objetivos.
- Documentar o comportamento da annotation.
- Combinar com Reflection quando necessário.
- Evitar esconder regras importantes da aplicação.

---

# Cola rápida

### Annotation

Metadado adicionado ao código Java.

---

### Annotation Customizada

Annotation criada pelo desenvolvedor.

---

### @Retention

Define quanto tempo a annotation permanece disponível.

---

### @Target

Define onde a annotation pode ser aplicada.

---

### Reflection

Permite ler annotations em tempo de execução.

---

# Resumo

Annotations customizadas permitem criar marcações próprias dentro de uma aplicação Java.

Elas são muito utilizadas junto com Reflection para adicionar comportamentos automáticos.

Fluxo:

```text
Annotation criada

↓

Aplicada no código

↓

Reflection identifica

↓

Executa lógica personalizada
```

Elas são uma das bases utilizadas por frameworks como Spring para criar configurações flexíveis e automatizadas.
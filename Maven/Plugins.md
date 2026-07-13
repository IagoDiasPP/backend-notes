# Plugins

**Objetivo:** Entender o papel dos plugins no Maven, como eles automatizam tarefas e como são utilizados em projetos Java e Spring Boot.

---

# O que são?

Plugins são ferramentas utilizadas pelo Maven para executar tarefas específicas durante o ciclo de vida do projeto.

Enquanto as dependências adicionam funcionalidades ao código da aplicação, os plugins automatizam processos do projeto.

Exemplo:

```text
Dependência

↓

Código utiliza biblioteca


Plugin

↓

Maven executa uma tarefa
```

---

# Por que utilizar?

Sem plugins, várias tarefas precisariam ser feitas manualmente:

- Compilar o projeto.
- Gerar arquivos JAR.
- Executar testes.
- Fazer deploy.
- Gerar documentação.

Com plugins:

```text
Maven

↓

Plugin

↓

Executa tarefa automaticamente
```

---

# Onde ficam configurados?

Os plugins ficam dentro da tag:

```xml
<build>

    <plugins>

    </plugins>

</build>
```

Exemplo:

```xml
<build>

    <plugins>

        <plugin>

        </plugin>

    </plugins>

</build>
```

---

# Estrutura de um Plugin

Exemplo:

```xml
<plugin>

    <groupId>
        grupo
    </groupId>


    <artifactId>
        plugin
    </artifactId>


    <version>
        versão
    </version>

</plugin>
```

---

# Spring Boot Maven Plugin

É o plugin mais importante em projetos Spring Boot.

Dependência:

```xml
<plugin>

    <groupId>
        org.springframework.boot
    </groupId>


    <artifactId>
        spring-boot-maven-plugin
    </artifactId>

</plugin>
```

---

# Para que serve?

Ele permite:

- Criar arquivos executáveis `.jar`.
- Executar a aplicação pelo Maven.
- Empacotar corretamente aplicações Spring Boot.

Exemplo:

```bash
mvn spring-boot:run
```

Executa a aplicação.

---

# Gerando JAR

Com:

```bash
mvn package
```

O plugin gera:

```text
target/

↓

app.jar
```

Esse arquivo pode ser executado:

```bash
java -jar app.jar
```

---

# Maven Compiler Plugin

Responsável pela compilação do código Java.

Exemplo:

```xml
<plugin>

    <groupId>
        org.apache.maven.plugins
    </groupId>


    <artifactId>
        maven-compiler-plugin
    </artifactId>

</plugin>
```

---

# Configuração da versão Java

Exemplo:

```xml
<configuration>

    <source>
        17
    </source>


    <target>
        17
    </target>

</configuration>
```

Define:

```text
Código Java 17

↓

Compilação Java 17
```

---

# Maven Surefire Plugin

Responsável pela execução dos testes.

Exemplo:

```xml
<plugin>

    <groupId>
        org.apache.maven.plugins
    </groupId>


    <artifactId>
        maven-surefire-plugin
    </artifactId>

</plugin>
```

Utilizado durante:

```bash
mvn test
```

Executa:

- JUnit.
- Mockito.
- Testes unitários.

---

# Maven Resources Plugin

Gerencia arquivos de recursos.

Exemplos:

```text
application.properties

application.yml

arquivos estáticos
```

---

# Maven Clean Plugin

Remove arquivos gerados pelo build.

Comando:

```bash
mvn clean
```

Remove:

```text
target/
```

---

# Plugin x Dependência

Essa diferença é importante.

---

# Dependência

Usada pelo código.

Exemplo:

```java
import lombok.Getter;
```

Precisa de:

```xml
lombok
```

---

# Plugin

Usado pelo Maven.

Exemplo:

```bash
mvn package
```

Precisa de:

```text
spring-boot-maven-plugin
```

---

Comparação:

```text
Dependência

↓

Aplicação


Plugin

↓

Maven
```

---

# Plugins no projeto analise-dados

Um projeto Spring Boot normalmente possui:

```text
pom.xml

↓

dependencies

    Spring Web

    JPA

    Security


build

↓

plugins

    Spring Boot Plugin

    Compiler Plugin
```

---

# Exemplo completo

```xml
<build>

    <plugins>

        <plugin>

            <groupId>
                org.springframework.boot
            </groupId>


            <artifactId>
                spring-boot-maven-plugin
            </artifactId>

        </plugin>


    </plugins>

</build>
```

---

# Cola rápida

### Plugin

Ferramenta que executa tarefas no Maven.

---

### Dependência:

Usada pelo código.

---

### Plugin:

Usado pelo Maven.

---

### Local:

```xml
<build>

    <plugins>

    </plugins>

</build>
```

---

# Principais plugins:

```text
spring-boot-maven-plugin

maven-compiler-plugin

maven-surefire-plugin

maven-clean-plugin
```

---

# Quando utilizar?

Utilize plugins quando precisar automatizar:

- Build.
- Testes.
- Empacotamento.
- Execução.
- Deploy.

---

# Erros comuns

- Confundir plugin com dependência.
- Adicionar plugins desnecessários.
- Não configurar versão Java corretamente.
- Ignorar plugins importantes do Spring Boot.

---

# Boas práticas

- Utilizar plugins oficiais.
- Manter configurações simples.
- Evitar excesso de plugins.
- Usar versões compatíveis.
- Entender qual fase do Maven utiliza cada plugin.

---

# Resumo

Plugins são ferramentas que ampliam o Maven e automatizam tarefas do projeto.

Fluxo:

```text
pom.xml

↓

Plugins Maven

↓

Executam tarefas

↓

Build da aplicação
```

Em projetos Spring Boot, o `spring-boot-maven-plugin` é essencial para gerar e executar a aplicação corretamente.
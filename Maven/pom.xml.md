# pom.xml

**Objetivo:** Entender o arquivo principal do Maven, sua estrutura e como ele controla a configuração, dependências e construção de um projeto Java.

---

# O que é?

O `pom.xml` (Project Object Model) é o arquivo central de configuração do Maven.

Ele define informações importantes do projeto, como:

- Nome do projeto.
- Versão.
- Dependências.
- Plugins.
- Configurações de build.
- Profiles.

Exemplo:

```text
Projeto Java

↓

pom.xml

↓

Maven interpreta configurações

↓

Executa build
```

---

# Por que utilizar?

Sem Maven, o desenvolvedor precisaria:

- Baixar bibliotecas manualmente.
- Configurar versões.
- Organizar arquivos JAR.
- Controlar dependências.

Com o `pom.xml`, o Maven gerencia tudo automaticamente.

---

# Estrutura básica

Exemplo:

```xml
<project>

    <modelVersion>
        4.0.0
    </modelVersion>


    <groupId>
        com.exemplo
    </groupId>


    <artifactId>
        meu-projeto
    </artifactId>


    <version>
        1.0.0
    </version>


</project>
```

---

# Principais elementos

## modelVersion

Define a versão do modelo Maven.

Exemplo:

```xml
<modelVersion>4.0.0</modelVersion>
```

É praticamente padrão em projetos Maven.

---

# groupId

Identifica o grupo ou organização do projeto.

Exemplo:

```xml
<groupId>
com.analisedados
</groupId>
```

Normalmente segue o padrão:

```text
dominio.empresa.projeto
```

---

# artifactId

Nome do projeto.

Exemplo:

```xml
<artifactId>
analise-dados-api
</artifactId>
```

Esse nome será utilizado no arquivo `.jar` gerado.

---

# version

Versão atual do projeto.

Exemplo:

```xml
<version>
1.0.0
</version>
```

Permite controlar versões da aplicação.

---

# Packaging

Define o tipo de arquivo gerado.

Exemplo:

```xml
<packaging>
jar
</packaging>
```

Valores comuns:

```text
jar

war

pom
```

Em aplicações Spring Boot normalmente:

```xml
jar
```

---

# Properties

Permite criar variáveis reutilizáveis.

Exemplo:

```xml
<properties>

    <java.version>
        17
    </java.version>

</properties>
```

Uso:

```xml
<java.version>
```

Evita repetir valores.

---

# Parent

Em projetos Spring Boot existe normalmente um parent.

Exemplo:

```xml
<parent>

    <groupId>
        org.springframework.boot
    </groupId>

    <artifactId>
        spring-boot-starter-parent
    </artifactId>

    <version>
        3.5.6
    </version>

</parent>
```

Ele fornece:

- Configurações padrão.
- Gerenciamento de versões.
- Plugins configurados.

---

# Dependencies

Define as bibliotecas utilizadas pelo projeto.

Exemplo:

```xml
<dependencies>

    <dependency>

        <groupId>
            org.springframework.boot
        </groupId>

        <artifactId>
            spring-boot-starter-web
        </artifactId>

    </dependency>

</dependencies>
```

O Maven baixa automaticamente as dependências necessárias.

---

# Build

Configura como o projeto será construído.

Exemplo:

```xml
<build>

    <plugins>

    </plugins>

</build>
```

Dentro dele ficam:

- Plugins.
- Configurações de compilação.
- Geração de arquivos.

---

# Exemplo de pom.xml Spring Boot

Estrutura comum:

```xml
<project>


    <parent>
        spring-boot-starter-parent
    </parent>


    <groupId>
        com.exemplo
    </groupId>


    <artifactId>
        api
    </artifactId>


    <version>
        0.0.1-SNAPSHOT
    </version>


    <properties>
        <java.version>17</java.version>
    </properties>


    <dependencies>

        Spring Boot Starter Web

        Spring Data JPA

        Validation

        Security

    </dependencies>


    <build>

        Plugins

    </build>


</project>
```

---

# Maven no projeto analise-dados

O `pom.xml` é onde ficam registradas todas as tecnologias utilizadas:

Exemplo:

```text
Spring Boot

↓

Dependências Maven

↓

Código Java

↓

Build da aplicação
```

Quando adicionamos algo como:

```xml
spring-boot-starter-security
```

o Maven baixa e configura o Spring Security automaticamente.

---

# Cola rápida

### pom.xml

Arquivo principal de configuração do Maven.

---

### Define:

- Dependências.
- Plugins.
- Versões.
- Build.
- Profiles.

---

### Principais tags:

```xml
groupId

artifactId

version

dependencies

build

properties
```

---

# Quando utilizar?

Todo projeto Maven possui um `pom.xml`.

Ele é utilizado para:

- Gerenciar bibliotecas.
- Controlar versões.
- Automatizar builds.
- Configurar ferramentas.

---

# Erros comuns

- Adicionar dependência manualmente sem Maven.
- Não controlar versões.
- Colocar dependências desnecessárias.
- Ignorar conflitos de versões.
- Alterar configurações sem entender o impacto.

---

# Boas práticas

- Manter dependências organizadas.
- Utilizar versões gerenciadas pelo Spring Boot quando possível.
- Remover dependências não utilizadas.
- Utilizar properties para valores repetidos.
- Manter o pom.xml limpo.

---

# Resumo

O `pom.xml` é o coração de um projeto Maven.

Ele define:

```text
Projeto

↓

Dependências

↓

Plugins

↓

Build

↓

Aplicação funcionando
```

Entender o `pom.xml` é essencial para trabalhar profissionalmente com projetos Java e Spring Boot.
# Perfis

**Objetivo:** Entender como utilizar Maven Profiles para criar diferentes configurações de um projeto conforme o ambiente de execução.

---

# O que são?

Profiles são configurações alternativas dentro do Maven que permitem alterar o comportamento do projeto dependendo do ambiente.

Exemplos de ambientes:

```text
Desenvolvimento

Teste

Produção
```

Cada ambiente pode possuir configurações diferentes.

Fluxo:

```text
pom.xml

↓

Profile escolhido

↓

Configurações aplicadas

↓

Build da aplicação
```

---

# Por que utilizar?

Em projetos reais, cada ambiente possui necessidades diferentes.

Exemplo:

Desenvolvimento:

```text
Banco H2

Logs detalhados

Dados de teste
```

Produção:

```text
PostgreSQL

Logs reduzidos

Configurações seguras
```

O Profile permite manter tudo no mesmo projeto.

---

# Estrutura básica

Os Profiles ficam dentro da tag:

```xml
<profiles>

</profiles>
```

Exemplo:

```xml
<profiles>

    <profile>

    </profile>

</profiles>
```

---

# Criando um Profile

Exemplo:

```xml
<profile>

    <id>
        dev
    </id>


</profile>
```

O `id` identifica o profile.

---

# Exemplo completo

```xml
<profiles>


    <profile>

        <id>
            dev
        </id>


        <properties>

            <environment>
                development
            </environment>

        </properties>

    </profile>


</profiles>
```

---

# Ativando um Profile

Por comando:

```bash
mvn spring-boot:run -Pdev
```

ou:

```bash
mvn package -Pdev
```

O Maven utiliza o profile informado.

---

# Profiles no Spring Boot

O Maven Profiles normalmente trabalham junto com:

```text
Spring Profiles
```

Exemplo:

```text
Maven Profile

↓

application.properties correto

↓

Configuração do Spring
```

---

# Exemplo com arquivos de configuração

Estrutura:

```text
src/main/resources

├── application.properties

├── application-dev.properties

└── application-prod.properties
```

---

# Ambiente de desenvolvimento

Arquivo:

```text
application-dev.properties
```

Exemplo:

```properties
spring.datasource.url=jdbc:h2:mem:testdb
```

---

# Ambiente de produção

Arquivo:

```text
application-prod.properties
```

Exemplo:

```properties
spring.datasource.url=jdbc:postgresql://localhost/database
```

---

# Configurando pelo Maven

Exemplo:

```xml
<profile>

    <id>
        dev
    </id>


    <properties>

        <spring.profile>
            dev
        </spring.profile>

    </properties>

</profile>
```

---

# Recursos específicos por ambiente

Um Profile pode alterar:

- Dependências.
- Propriedades.
- Plugins.
- Configurações de build.

---

# Exemplo alterando dependência

Desenvolvimento:

```xml
<profile>

    <id>
        dev
    </id>


    <dependencies>

        <dependency>

            H2 Database

        </dependency>

    </dependencies>

</profile>
```

Produção:

```xml
<profile>

    <id>
        prod
    </id>


    <dependencies>

        <dependency>

            PostgreSQL Driver

        </dependency>

    </dependencies>

</profile>
```

---

# Profile ativo por padrão

É possível definir um profile padrão:

```xml
<activation>

    <activeByDefault>
        true
    </activeByDefault>

</activation>
```

Exemplo:

```xml
<profile>

    <id>
        dev
    </id>


    <activation>

        <activeByDefault>
            true
        </activeByDefault>

    </activation>

</profile>
```

---

# Profiles no projeto analise-dados

Uma estrutura profissional poderia ser:

```text
Maven Profile

↓

dev

↓

H2 Database


Maven Profile

↓

prod

↓

PostgreSQL
```

Fluxo:

```text
Desenvolvedor

↓

mvn spring-boot:run -Pdev

↓

API inicia com configurações de desenvolvimento
```

---

# Maven Profile x Spring Profile

É importante diferenciar.

---

# Maven Profile

Controla o processo de build.

Exemplo:

```text
Dependências

Plugins

Arquivos gerados
```

---

# Spring Profile

Controla o comportamento da aplicação em execução.

Exemplo:

```text
Banco utilizado

Configurações

Beans ativos
```

---

# Cola rápida

### Profile

Configuração alternativa do Maven.

---

### Utilizado para:

- Desenvolvimento.
- Testes.
- Produção.

---

### Ativar:

```bash
-Pnome
```

Exemplo:

```bash
mvn package -Pprod
```

---

### Trabalha junto com:

```text
Spring Profiles

application-dev.properties

application-prod.properties
```

---

# Quando utilizar?

Utilize Profiles quando:

- Existem múltiplos ambientes.
- Configurações mudam entre ambientes.
- Dependências variam.
- O deploy possui etapas diferentes.

---

# Erros comuns

- Colocar senhas diretamente no pom.xml.
- Criar muitos profiles sem necessidade.
- Confundir Maven Profile com Spring Profile.
- Não documentar qual profile usar.
- Misturar configurações de produção e desenvolvimento.

---

# Boas práticas

- Usar variáveis de ambiente para dados sensíveis.
- Manter profiles simples.
- Separar configurações por ambiente.
- Documentar comandos de execução.
- Utilizar profiles em conjunto com CI/CD.

---

# Resumo

Maven Profiles permitem criar diferentes configurações para diferentes ambientes.

Fluxo:

```text
Profile escolhido

↓

Configurações aplicadas

↓

Build personalizado

↓

Aplicação executada
```

Em projetos profissionais, Profiles ajudam a separar desenvolvimento, testes e produção mantendo o mesmo código-fonte.
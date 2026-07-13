# MapStruct

## O que é?

MapStruct é uma biblioteca Java que realiza o mapeamento entre objetos, como Entity e DTO, gerando o código automaticamente durante a compilação.

Diferente de bibliotecas que usam Reflection, o MapStruct gera classes Java, oferecendo melhor desempenho e maior segurança em tempo de compilação.

---

## Quando utilizar?

Utilize quando precisar converter:

- Entity → DTO
- DTO → Entity
- DTO de atualização → Entity

Evite criar métodos de conversão manualmente quando o projeto possuir muitos DTOs.

---

## 📌 Dependência principal

```xml
<dependency>
    <groupId>org.mapstruct</groupId>
    <artifactId>mapstruct</artifactId>
    <version>1.5.5.Final</version>
</dependency>

```
## 📌 Annotation Processor (Maven)

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <configuration>
        <annotationProcessorPaths>

            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.30</version>
            </path>

            <path>
                <groupId>org.mapstruct</groupId>
                <artifactId>mapstruct-processor</artifactId>
                <version>1.5.5.Final</version>
            </path>

        </annotationProcessorPaths>
    </configuration>
</plugin>
```
## Exemplo

Aluno

↓

AlunoResponseDto

```java
@Mapper(componentModel = "spring")
public interface AlunoMapper {

    AlunoResponseDto toResponseDto(Aluno aluno);

    Aluno toAluno(AlunoCreateDto dto);

}
```

---

## Erros comuns

- Esquecer o annotation processor.
- Não habilitar annotation processing no IntelliJ.
- Não usar `componentModel = "spring"`.

---

## Boas práticas

✔ Criar um mapper por entidade.

✔ Nunca colocar regra de negócio no mapper.

✔ Utilizar DTOs específicos para Create, Update e Response.

---

## Resumo

MapStruct automatiza o mapeamento entre objetos, reduz código repetitivo e deixa a aplicação mais organizada.


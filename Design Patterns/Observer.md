# Observer

**Objetivo:** Entender o padrão Observer, como funciona a comunicação baseada em eventos e como ele aparece em aplicações Java e Spring Boot.

---

# O que é?

Observer é um Design Pattern comportamental utilizado quando um objeto precisa notificar outros objetos sobre alguma mudança de estado.

A ideia principal:

```text
Um evento acontece

↓

Vários objetos são avisados
```

---

# Exemplo do mundo real

Imagine um canal de vídeos.

Quando um canal publica um vídeo:

```text
Canal

↓

Novo vídeo publicado

↓

Inscritos recebem notificação
```

O canal não precisa saber quem são todos os inscritos.

Ele apenas envia o evento.

---

# Qual problema resolve?

Sem Observer:

```java
usuario1.notificar();

usuario2.notificar();

usuario3.notificar();
```

Problemas:

- Alto acoplamento.
- Classe conhece todos os objetos.
- Difícil adicionar novos consumidores.

---

Com Observer:

```text
Evento

↓

Observers recebem notificação
```

O produtor não conhece detalhes dos consumidores.

---

# Estrutura do Observer

Possui normalmente:

```text
Subject

↓

Observers
```

---

# Subject

É o objeto que gera eventos.

Responsabilidades:

- Registrar observers.
- Remover observers.
- Notificar observers.

---

# Observer

É quem recebe a notificação.

Responsabilidade:

- Executar uma ação quando o evento ocorre.

---

# Exemplo simples

Interface Observer:

```java
public interface Observer {


    void atualizar(String mensagem);


}
```

---

Implementação:

```java
public class EmailObserver 
        implements Observer {


    @Override
    public void atualizar(
            String mensagem){

        System.out.println(
            "Email enviado: "
            + mensagem
        );

    }

}
```

---

Outro Observer:

```java
public class SmsObserver 
        implements Observer {


    @Override
    public void atualizar(
            String mensagem){

        System.out.println(
            "SMS enviado: "
            + mensagem
        );

    }

}
```

---

# Subject

```java
public class NotificacaoService {


    private List<Observer> observers =
            new ArrayList<>();


    public void adicionar(
            Observer observer){

        observers.add(observer);

    }


    public void notificar(
            String mensagem){

        for(Observer observer : observers){

            observer.atualizar(mensagem);

        }

    }

}
```

---

Uso:

```java
NotificacaoService service =
        new NotificacaoService();


service.adicionar(
        new EmailObserver()
);


service.adicionar(
        new SmsObserver()
);


service.notificar(
        "Novo pedido criado"
);
```

Resultado:

```text
Email enviado

SMS enviado
```

---

# Observer no Spring Boot

O Spring possui suporte nativo para eventos através de:

```java
ApplicationEventPublisher
```

Ele permite publicar eventos dentro da aplicação.

---

# Publicando evento

Exemplo:

```java
@Service
@RequiredArgsConstructor
public class UsuarioService {


    private final ApplicationEventPublisher publisher;


    public void criarUsuario(){

        UsuarioCriadoEvent event =
                new UsuarioCriadoEvent(
                    "usuario@email.com"
                );


        publisher.publishEvent(event);

    }

}
```

---

# Criando evento

```java
public record UsuarioCriadoEvent(
        String email
) {

}
```

---

# Consumindo evento

Utilizamos:

```java
@EventListener
```

Exemplo:

```java
@Component
public class EmailListener {


    @EventListener
    public void enviarEmail(
            UsuarioCriadoEvent event){

        System.out.println(
            event.email()
        );

    }

}
```

---

# Fluxo no Spring

```text
Service

↓

ApplicationEventPublisher

↓

Evento

↓

@EventListener

↓

Processamento
```

---

# Observer e Mensageria

Observer possui relação com sistemas orientados a eventos.

Exemplo:

Aplicação:

```text
Pedido criado

↓

Evento publicado

↓

Notificação

Estoque

Pagamento
```

---

Com mensageria:

```text
Pedido Service

↓

Kafka/RabbitMQ

↓

Consumidores
```

A ideia é semelhante:

Um evento gera reações em outros componentes.

---

# Observer no projeto analise-dados

Exemplo:

Usuário envia arquivo.

Evento:

```text
AnaliseSolicitada
```

Observadores:

```text
Processador de arquivo

↓

Gera análise


Notificador

↓

Envia aviso
```

Fluxo:

```text
Upload realizado

↓

Evento criado

↓

Listeners executam ações
```

---

# Observer x Strategy

São padrões diferentes.

## Strategy

Escolhe um comportamento.

Exemplo:

```text
Pagamento

↓

PIX ou Cartão
```

---

## Observer

Notifica vários interessados.

Exemplo:

```text
Pedido criado

↓

Email

Estoque

Pagamento
```

---

# Observer x Mensageria

Parecidos, mas com diferenças.

## Observer

Normalmente dentro da mesma aplicação.

```text
Mesmo sistema

↓

Eventos internos
```

---

## Mensageria

Entre sistemas ou serviços.

```text
Serviço A

↓

Broker

↓

Serviço B
```

---

# Quando utilizar Observer?

Utilize quando:

- Um evento deve disparar várias ações.
- Quer reduzir acoplamento.
- Existem vários consumidores.
- O sistema trabalha com eventos.

Exemplos:

- Notificações.
- Auditoria.
- Logs.
- Atualização de cache.
- Processos automáticos.

---

# Quando NÃO utilizar?

Evite quando:

- Existe apenas uma ação simples.
- O fluxo precisa ser totalmente previsível.
- O evento deixa o código difícil de acompanhar.

---

# Boas práticas

- Criar eventos com nomes claros.
- Não colocar muita lógica no evento.
- Separar produtores e consumidores.
- Evitar eventos demais.
- Documentar eventos importantes.

---

# Erros comuns

- Criar eventos para qualquer ação.
- Colocar regra de negócio dentro do Listener.
- Fazer chamadas lentas em eventos síncronos.
- Não tratar falhas.

---

# Cola rápida

### Observer

Um objeto avisa vários outros quando algo acontece.

---

Estrutura:

```text
Evento

↓

Listeners
```

---

Spring Boot:

Publicar:

```java
ApplicationEventPublisher
```

Consumir:

```java
@EventListener
```

---

Exemplo:

```text
UsuarioCriado

↓

Enviar email

Salvar log

Atualizar cache
```

---

# Resumo

Observer é um padrão comportamental baseado em eventos, permitindo que um objeto notifique vários outros sem conhecer detalhes de implementação.

No Spring Boot, ele aparece através do sistema de eventos da aplicação com `ApplicationEventPublisher` e `@EventListener`, sendo uma base importante para entender arquiteturas orientadas a eventos e mensageria.
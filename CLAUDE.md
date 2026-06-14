# CLAUDE.md — Warmup App

Use este projeto para estudar e praticar o stack Objective/Equifax.
Aplique os padrões corretos desde o início — sem atalhos.

---

## Stack

| Camada        | Tecnologia                                         |
|---------------|----------------------------------------------------|
| Runtime       | Java 21 (virtual threads habilitados)              |
| Framework     | Spring Boot 3.3.12 — **Spring MVC (imperativo)**   |
| Mensageria    | Apache Kafka (spring-kafka)                        |
| Cache         | Redis (spring-data-redis / Lettuce)                |
| Build         | Maven                                              |
| Testes        | JUnit 5 + Mockito + Testcontainers                 |

> **Não use WebFlux, Reactor ou qualquer API reativa** (`Mono`, `Flux`, `.subscribe()`, `.block()`).
> O modelo de concorrência adotado é **Spring MVC + virtual threads** (Project Loom).
> Virtual threads entregam a mesma escalabilidade sem a complexidade do modelo reativo.

---

## Estrutura de pacotes (DDD — nomenclatura e separação)

```
bureau.credit
├── domain
│   ├── model          # Entidades, Value Objects, Aggregates
│   ├── repository     # Interfaces de repositório (apenas contratos)
│   └── service        # Domain Services (lógica que não cabe na entidade)
├── application
│   ├── usecase        # Um arquivo por caso de uso (ex: ProcessOrderUseCase.java)
│   └── dto            # Request/Response DTOs (usar Java records)
├── infrastructure
│   ├── persistence    # Implementações de repositório (JPA, Redis)
│   ├── messaging      # Producers e Consumers Kafka
│   └── config         # Beans de configuração Spring
└── interfaces
    └── rest           # Controllers REST
```

**Respeite as regras de dependência:**
- Não importe nada de `infrastructure` ou `interfaces` dentro de `domain`
- Faça `application` depender somente de `domain`
- Faça `infrastructure` e `interfaces` dependerem de `application` e `domain`

---

## Ambiente de desenvolvimento

### Docker Compose

Suba os serviços antes de iniciar a aplicação:

```bash
docker compose up -d
```

| Serviço        | Imagem                          | Porta   |
|----------------|---------------------------------|---------|
| `credit-kafka` | `confluentinc/cp-kafka:7.6.1`   | `9092`  |
| `credit-redis` | `redis:7.2-alpine`              | `6379`  |

- Kafka roda em modo **KRaft** (sem ZooKeeper), com `KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`
- Redis com persistência AOF (`appendonly yes`, `appendfsync everysec`)
- Dados persistidos em volumes nomeados `kafka-data` e `redis-data`

### Tópicos Kafka

Tópicos devem ser criados manualmente — o broker não cria automaticamente:

```bash
docker exec -it credit-kafka kafka-topics \
  --bootstrap-server localhost:9092 \
  --create --topic cred.payment.event \
  --partitions 3 --replication-factor 1
```

### Verificação

```
GET http://localhost:8080/actuator/health
→ {"status":"UP"}
```

---

## Configuração (`application.yml`)

```yaml
spring:
  threads:
    virtual:
      enabled: true
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: credit-group
      auto-offset-reset: earliest
      enable-auto-commit: false
  data:
    redis:
      host: localhost
      port: 6379

kafka:
  topics:
    payment-event: cred.payment.event

management:
  endpoints:
    web:
      exposure:
        include: health
```

---

## Convenções de código

- **DTOs**: use sempre `record` (imutável por padrão)
- **Use cases**: crie uma classe com um único método público `execute(...)`, sem estado
- **Entidades de domínio**: não adicione anotações JPA — mantenha entidade de domínio separada da entidade de banco
- **Repositórios**: declare a interface em `domain.repository` e implemente em `infrastructure.persistence`
- **Nomes**: escreva em inglês; escreva comentários em PT-BR

---

## Kafka

- Injete `KafkaTemplate<String, Object>` nos producers dentro de `infrastructure.messaging`
- Crie consumers como classes dedicadas (`*Consumer.java`) com `@KafkaListener`
- Configure `AckMode.MANUAL` para controle explícito de ack
- Não processe lógica de negócio no Consumer — delegue ao use case correspondente

```java
// Padrão de consumer
@KafkaListener(topics = "${kafka.topics.payment-event}")
public void consume(ConsumerRecord<String, String> record, Acknowledgment ack) {
    exampleUseCase.execute(record.value());
    ack.acknowledge();
}
```

---

## Redis

- Use `RedisTemplate<String, Object>` ou `@Cacheable` conforme o caso
- Defina TTL explícito em toda chave — nunca deixe chave sem expiração
- Nomeie chaves com prefixo: `warmup:{entidade}:{id}`
- Não cache dados mutáveis sem definir a estratégia de invalidação

```java
// Padrão de chave
String key = "warmup:payment:" + paymentId;
redisTemplate.opsForValue().set(key, value, Duration.ofMinutes(30));
```

---

## Regras que nunca quebrar

- Não coloque lógica de negócio em Controllers ou Consumers — delegue sempre ao use case
- Não use `@Autowired` em campo — use injeção por construtor
- Não use `System.out.println` — use `@Slf4j` com `log.info/debug/error`
- Não hardcode valores — externalize tudo em `application.yml` ou variável de ambiente
- Habilite virtual threads: `spring.threads.virtual.enabled=true`
- **Não introduza WebFlux, Reactor, `Mono`, `Flux` ou `.block()`** — qualquer IO bloqueante é aceitável com virtual threads

---

## Testes

- **Unit**: teste domínio e use cases sem Spring context (`@ExtendWith(MockitoExtension.class)`)
- **Integração**: use Testcontainers para Kafka e Redis
- Nomeie os testes seguindo o padrão `given_when_then` ou `should_*`

```java
@Test
void should_publish_event_when_order_is_created() { ... }
```

---

## O que este projeto NÃO cobre (ainda)

- GCP (Pub/Sub, BigQuery, Bigtable, Dataflow) — evolua para este stack após dominar o atual
- Segurança/OAuth2
- Observabilidade avançada (Micrometer, tracing)

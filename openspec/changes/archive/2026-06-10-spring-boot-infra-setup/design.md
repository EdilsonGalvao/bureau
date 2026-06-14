## Context

O projeto `bureau.credit` é um skeleton Spring Boot 3.5.x sem dependências de mensageria ou cache. A stack alvo (Equifax/Objective) exige Kafka e Redis. O ambiente de desenvolvimento usa WSL2 (Ubuntu) para rodar Docker, com IntelliJ no Windows apontando para o JDK instalado no WSL2. O app Spring Boot é executado pelo IntelliJ no contexto do WSL2.

Estado atual: apenas `CreditApplication.java`, `application.properties` com `spring.application.name=credit`, dependências `spring-boot-starter` + `lombok` + `spring-boot-starter-test`.

## Goals / Non-Goals

**Goals:**
- Configurar Kafka producer/consumer pronto para uso (KafkaTemplate + AckMode.MANUAL)
- Configurar Redis com RedisTemplate e serialização consistente
- Ambiente Docker Compose reproduzível para desenvolvimento local no WSL2
- Virtual threads habilitadas (`spring.threads.virtual.enabled=true`)
- Health check funcional em `/actuator/health` provando conectividade

**Non-Goals:**
- Modelagem de domínio ou use cases
- Tópicos criados automaticamente pelo Spring — criação é manual via `kafka-topics.sh`
- Autenticação (Kafka SASL, Redis AUTH) — sem senha em dev
- Testcontainers — escopo de um change futuro
- Persistência JPA/banco relacional

## Decisions

### KRaft em vez de ZooKeeper
Kafka 3.3+ suporta KRaft (modo sem ZooKeeper). Elimina um container extra no compose, simplifica o `docker-compose.yml` e é a direção do projeto Kafka. Para single-node de desenvolvimento não há desvantagem.

**Alternativa considerada:** ZooKeeper + Kafka (2 serviços). Descartada por complexidade desnecessária em dev.

### Lettuce em vez de Jedis
`spring-boot-starter-data-redis` usa Lettuce por padrão. Lettuce é thread-safe e compatível com virtual threads sem pool de conexões. Jedis exigiria configuração de pool explícita.

### RedisTemplate em vez de @Cacheable
`RedisTemplate<String, Object>` dá controle explícito sobre TTL por chave (regra do projeto: toda chave deve ter TTL). `@Cacheable` abstrai o TTL num `CacheManager`, aceitável mas menos explícito para o objetivo de aprendizado.

### Jackson para serialização Redis (valores)
Valores serializados como JSON via `GenericJackson2JsonRedisSerializer`. Chaves como `StringRedisSerializer`. Permite inspecionar dados no Redis CLI sem deserialização opaca.

**Alternativa considerada:** `JdkSerializationRedisSerializer` (default). Descartada — produz bytes ilegíveis, dificulta debugging.

### AckMode.MANUAL no Kafka Consumer
Controle explícito de `ack.acknowledge()` evita perda de mensagem em caso de falha no processamento. Consumer deve chamar `ack.acknowledge()` somente após delegação bem-sucedida ao use case.

### ADVERTISED_LISTENERS = localhost
App Spring Boot roda no contexto WSL2 via IntelliJ. Docker também está no WSL2. A comunicação é `localhost:9092`. Se `ADVERTISED_LISTENERS` apontasse para o IP interno do container ou da rede Docker bridge, o Spring não conseguiria reconectar após o bootstrap.

### auto.create.topics.enable = false
Tópicos criados manualmente garantem particionamento e replication factor explícitos. Evita criação acidental com defaults inadequados.

## Risks / Trade-offs

- **[Risk] IntelliJ WSL JDK + Windows filesystem** → builds Maven podem ser lentos (`/mnt/c/...` no WSL2 tem overhead de I/O). Mitigação: para workloads pesados, mover projeto para filesystem WSL2 (`~/projects/...`). Para warmup é aceitável.
- **[Risk] Port forwarding WSL2 pode falhar após hibernação** → o serviço `wsl --shutdown` seguido de restart resolve. Mitigação: documentar no README do compose.
- **[Risk] CLUSTER_ID fixo no compose** → se o volume Kafka for deletado e recriado com ID diferente do volume persistido, o broker recusa iniciar. Mitigação: deletar volume junto com o container (`docker compose down -v`).

## Migration Plan

1. Subir Docker Compose no WSL2 (`docker compose up -d`)
2. Criar tópico manualmente via `kafka-topics.sh`
3. Ajustar `pom.xml` e `application.yml` no projeto
4. Criar beans de config
5. Verificar `/actuator/health` — `kafka: UP`, `redis: UP`
6. Rollback: remover dependências do pom.xml e reverter application.yml; Docker Compose é independente do código

## Open Questions

- Nenhuma pendente — todas as decisões foram tomadas na fase de exploração.

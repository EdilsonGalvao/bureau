## Why

O projeto `bureau.credit` existe como skeleton Spring Boot sem infraestrutura configurada. Para avançar com qualquer feature de domínio é preciso primeiro estabelecer a camada de plumbing: conexão com Kafka (mensageria) e Redis (cache/estado), ambiente de desenvolvimento reproduzível via Docker Compose no WSL2, e virtual threads habilitados.

## What Changes

- Adicionar dependências Maven: `spring-boot-starter-web`, `spring-kafka`, `spring-boot-starter-data-redis`, `spring-boot-starter-actuator`
- Migrar `application.properties` para `application.yml` com configurações externalizadas para Kafka, Redis e virtual threads
- Criar `docker-compose.yml` com Kafka (KRaft, single-node) e Redis (AOF persistence) para ambiente de desenvolvimento no WSL2
- Criar `infrastructure/config/KafkaConfig.java` — `ProducerFactory`, `ConsumerFactory`, `KafkaTemplate<String, Object>`, `ConcurrentKafkaListenerContainerFactory` com `AckMode.MANUAL`
- Criar `infrastructure/config/RedisConfig.java` — `LettuceConnectionFactory`, `RedisTemplate<String, Object>` com serialização Jackson
- Habilitar virtual threads via `spring.threads.virtual.enabled=true`
- Expor `/actuator/health` para validação de conectividade

## Capabilities

### New Capabilities

- `kafka-infrastructure`: Configuração do Kafka producer/consumer com KafkaTemplate e suporte a ack manual; tópico `cred.payment.event` criado manualmente
- `redis-infrastructure`: Configuração do Redis via Lettuce com RedisTemplate e estratégia de TTL explícito por chave
- `docker-compose-dev-env`: Ambiente de desenvolvimento local com Kafka (KRaft) e Redis (AOF) via Docker Compose no WSL2

### Modified Capabilities

## Impact

- `pom.xml`: adição de 4 dependências
- `src/main/resources/application.yml`: novo arquivo (substitui `application.properties`)
- `docker-compose.yml`: novo arquivo na raiz do projeto
- `src/main/java/bureau/credit/infrastructure/config/`: 2 novos arquivos
- Sem impacto em APIs externas — nenhum controller de domínio criado neste change

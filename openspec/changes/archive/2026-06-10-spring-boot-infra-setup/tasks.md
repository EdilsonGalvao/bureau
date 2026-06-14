## 1. Dependências e configuração Maven

- [x] 1.1 Adicionar `spring-boot-starter-web` ao `pom.xml`
- [x] 1.2 Adicionar `spring-kafka` ao `pom.xml`
- [x] 1.3 Adicionar `spring-boot-starter-data-redis` ao `pom.xml`
- [x] 1.4 Adicionar `spring-boot-starter-actuator` ao `pom.xml`

## 2. Configuração da aplicação

- [x] 2.1 Criar `src/main/resources/application.yml` substituindo `application.properties`
- [x] 2.2 Configurar `spring.threads.virtual.enabled=true` no `application.yml`
- [x] 2.3 Configurar `spring.kafka.bootstrap-servers`, `consumer.group-id`, `consumer.auto-offset-reset`, `consumer.enable-auto-commit=false` no `application.yml`
- [x] 2.4 Configurar serializers/deserializers Kafka (String key, JSON value) no `application.yml`
- [x] 2.5 Configurar `spring.data.redis.host` e `spring.data.redis.port` no `application.yml`
- [x] 2.6 Adicionar propriedade `kafka.topics.payment-event=cred.payment.event` no `application.yml`
- [x] 2.7 Expor endpoint `/actuator/health` via `management.endpoints.web.exposure.include=health`

## 3. Docker Compose

- [x] 3.1 Criar `docker-compose.yml` na raiz do projeto com serviço `credit-kafka` (imagem `confluentinc/cp-kafka`, KRaft, porta `9092:9092`)
- [x] 3.2 Configurar variáveis KRaft no serviço Kafka: `KAFKA_NODE_ID`, `KAFKA_PROCESS_ROLES`, `KAFKA_CONTROLLER_QUORUM_VOTERS`, `CLUSTER_ID`
- [x] 3.3 Configurar `KAFKA_LISTENERS`, `KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://localhost:9092`, `KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`
- [x] 3.4 Adicionar volume `kafka-data` para persistência no serviço Kafka
- [x] 3.5 Adicionar serviço `credit-redis` (imagem `redis:7.2-alpine`, porta `6379:6379`) com command `redis-server --appendonly yes --appendfsync everysec`
- [x] 3.6 Adicionar volume `redis-data` para persistência no serviço Redis
- [x] 3.7 Declarar volumes nomeados `kafka-data` e `redis-data` na seção `volumes:` do compose

## 4. KafkaConfig

- [x] 4.1 Criar classe `bureau.credit.infrastructure.config.KafkaConfig` com `@Configuration`
- [x] 4.2 Implementar bean `ProducerFactory<String, Object>` com `StringSerializer` e `JsonSerializer`
- [x] 4.3 Implementar bean `KafkaTemplate<String, Object>` usando o `ProducerFactory`
- [x] 4.4 Implementar bean `ConsumerFactory<String, Object>` com `StringDeserializer` e `JsonDeserializer`
- [x] 4.5 Implementar bean `ConcurrentKafkaListenerContainerFactory` com `AckMode.MANUAL` usando o `ConsumerFactory`

## 5. RedisConfig

- [x] 5.1 Criar classe `bureau.credit.infrastructure.config.RedisConfig` com `@Configuration`
- [x] 5.2 Implementar bean `LettuceConnectionFactory` lendo host/port do `application.yml` via `@Value`
- [x] 5.3 Implementar bean `RedisTemplate<String, Object>` com `StringRedisSerializer` para chaves e `GenericJackson2JsonRedisSerializer` para valores

## 6. Ambiente e validação

- [x] 6.1 Subir o Docker Compose no WSL2: `docker compose up -d`
- [ ] 6.2 Criar tópico `cred.payment.event` manualmente: `docker exec -it credit-kafka kafka-topics --bootstrap-server localhost:9092 --create --topic cred.payment.event --partitions 3 --replication-factor 1`
- [x] 6.3 Iniciar a aplicação pelo IntelliJ (com JDK WSL2 configurado)
- [x] 6.4 Verificar `GET /actuator/health` e confirmar `kafka: UP` e `redis: UP`

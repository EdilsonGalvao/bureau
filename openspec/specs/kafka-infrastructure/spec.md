# Spec: kafka-infrastructure

## Purpose

Define os requisitos de configuração da infraestrutura Kafka na aplicação Spring Boot: beans de produção e consumo, externalização de configuração e health check.

---

## Requirements

### Requirement: KafkaTemplate disponível para injeção
O sistema SHALL expor um bean `KafkaTemplate<String, Object>` configurado com `StringSerializer` para chave e `JsonSerializer` para valor, pronto para injeção em qualquer producer.

#### Scenario: Producer envia mensagem com sucesso
- **WHEN** um bean injeta `KafkaTemplate` e chama `kafkaTemplate.send(topic, key, payload)`
- **THEN** a mensagem é publicada no tópico Kafka sem erro

### Requirement: ConsumerFactory configurado com desserialização JSON
O sistema SHALL expor um `ConcurrentKafkaListenerContainerFactory` configurado com `StringDeserializer` para chave, `JsonDeserializer` para valor, e `AckMode.MANUAL`.

#### Scenario: Consumer recebe mensagem e faz ack manual
- **WHEN** um `@KafkaListener` recebe uma mensagem do tópico `cred.payment.event`
- **THEN** o consumer processa a mensagem e chama `ack.acknowledge()` explicitamente antes de retornar

### Requirement: Tópico cred.payment.event existente antes do start da aplicação
O sistema SHALL funcionar com o tópico `cred.payment.event` já existente no broker. A aplicação não cria tópicos automaticamente (`auto.create.topics.enable=false`).

#### Scenario: Aplicação inicia sem criar tópicos
- **WHEN** a aplicação sobe com `auto.create.topics.enable=false`
- **THEN** nenhum tópico é criado automaticamente, e a aplicação não lança erro de startup por ausência do tópico

### Requirement: Endereço do broker externalizado
O sistema SHALL ler o endereço do broker Kafka exclusivamente de `application.yml` via `${spring.kafka.bootstrap-servers}`, sem nenhum valor hardcoded em código Java.

#### Scenario: Configuração via arquivo de propriedades
- **WHEN** `application.yml` define `spring.kafka.bootstrap-servers: localhost:9092`
- **THEN** todos os beans Kafka usam esse endereço para conexão

### Requirement: Health check Kafka disponível
O sistema SHALL expor o status do Kafka em `/actuator/health` com indicador `kafka`.

#### Scenario: Kafka disponível
- **WHEN** o broker Kafka está acessível em `localhost:9092`
- **THEN** `GET /actuator/health` retorna `{ "kafka": { "status": "UP" } }`

#### Scenario: Kafka indisponível
- **WHEN** o broker Kafka não está acessível
- **THEN** `GET /actuator/health` retorna `{ "kafka": { "status": "DOWN" } }`

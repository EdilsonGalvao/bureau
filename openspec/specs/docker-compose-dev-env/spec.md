# Spec: docker-compose-dev-env

## Purpose

Define o ambiente de desenvolvimento local via Docker Compose, provendo Kafka (modo KRaft, sem ZooKeeper) e Redis (com persistência AOF) acessíveis a partir do host (WSL2/Windows).

---

## Requirements

### Requirement: Kafka KRaft single-node disponível via Docker Compose
O ambiente SHALL disponibilizar um broker Kafka em modo KRaft (sem ZooKeeper) acessível em `localhost:9092` após `docker compose up`.

#### Scenario: Kafka acessível após compose up
- **WHEN** `docker compose up -d` é executado no WSL2
- **THEN** o broker Kafka está disponível em `localhost:9092` para conexões externas (Windows e WSL2)

#### Scenario: ADVERTISED_LISTENERS configurado para localhost
- **WHEN** um cliente externo ao container (Spring Boot no WSL2/Windows) conecta em `localhost:9092`
- **THEN** o broker anuncia `localhost:9092` como endereço de reconexão, sem redirecionar para IP interno

### Requirement: auto.create.topics desabilitado no broker
O broker Kafka SHALL estar configurado com `KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`, exigindo criação manual de todos os tópicos.

#### Scenario: Tópico não criado automaticamente
- **WHEN** um producer publica em um tópico inexistente
- **THEN** o broker rejeita a publicação sem criar o tópico silenciosamente

### Requirement: Redis com persistência AOF disponível via Docker Compose
O ambiente SHALL disponibilizar Redis acessível em `localhost:6379` com persistência AOF habilitada (`appendonly yes`, `appendfsync everysec`), usando volume Docker para sobreviver a restarts.

#### Scenario: Redis persiste dados entre restarts do container
- **WHEN** um valor é gravado no Redis e o container é reiniciado com `docker compose restart redis`
- **THEN** o valor ainda está disponível após o restart

#### Scenario: Redis acessível após compose up
- **WHEN** `docker compose up -d` é executado no WSL2
- **THEN** Redis está disponível em `localhost:6379` sem autenticação

### Requirement: Volumes nomeados para persistência de dados
O ambiente SHALL usar volumes Docker nomeados (`kafka-data`, `redis-data`) para persistir dados de Kafka e Redis entre execuções do compose.

#### Scenario: Dados sobrevivem a docker compose stop/start
- **WHEN** `docker compose stop` seguido de `docker compose start` é executado
- **THEN** tópicos Kafka e dados Redis permanecem intactos

### Requirement: Criação manual do tópico cred.payment.event
O operador SHALL criar o tópico `cred.payment.event` manualmente via `kafka-topics.sh` com 3 partições e replication-factor 1 antes de iniciar a aplicação.

#### Scenario: Tópico criado com configuração correta
- **WHEN** o comando `kafka-topics --create --topic cred.payment.event --partitions 3 --replication-factor 1` é executado
- **THEN** o tópico existe no broker e está disponível para producers e consumers

# Spec: redis-infrastructure

## Purpose

Define os requisitos de configuração da infraestrutura Redis na aplicação Spring Boot: bean RedisTemplate, política obrigatória de TTL, convenção de nomenclatura de chaves, externalização de configuração e health check.

---

## Requirements

### Requirement: RedisTemplate disponível para injeção
O sistema SHALL expor um bean `RedisTemplate<String, Object>` com `StringRedisSerializer` para chaves e `GenericJackson2JsonRedisSerializer` para valores, pronto para injeção em qualquer classe de infraestrutura.

#### Scenario: Gravação e leitura de valor no Redis
- **WHEN** um bean injeta `RedisTemplate` e chama `opsForValue().set(key, value)`
- **THEN** o valor é armazenado e pode ser recuperado com `opsForValue().get(key)`

### Requirement: TTL explícito obrigatório em toda chave
O sistema SHALL garantir que toda chave gravada via `RedisTemplate` inclua TTL explícito na operação de escrita. Nenhuma chave pode ser gravada sem expiração definida.

#### Scenario: Gravação com TTL
- **WHEN** código grava uma chave via `redisTemplate.opsForValue().set(key, value, duration)`
- **THEN** a chave expira automaticamente após o período definido

### Requirement: Nomenclatura de chaves com prefixo de namespace
O sistema SHALL nomear todas as chaves Redis seguindo o padrão `warmup:{entidade}:{id}`, garantindo isolamento de namespace por entidade.

#### Scenario: Chave com prefixo correto
- **WHEN** um repositório Redis grava um objeto de pagamento com id `abc-123`
- **THEN** a chave no Redis é `warmup:payment:abc-123`

### Requirement: Conexão Redis externalizada
O sistema SHALL ler host e porta do Redis exclusivamente de `application.yml` via `spring.data.redis.host` e `spring.data.redis.port`, sem valores hardcoded.

#### Scenario: Configuração via arquivo de propriedades
- **WHEN** `application.yml` define `spring.data.redis.host: localhost` e `spring.data.redis.port: 6379`
- **THEN** o `LettuceConnectionFactory` usa esses valores para conexão

### Requirement: Health check Redis disponível
O sistema SHALL expor o status do Redis em `/actuator/health` com indicador `redis`.

#### Scenario: Redis disponível
- **WHEN** o Redis está acessível em `localhost:6379`
- **THEN** `GET /actuator/health` retorna `{ "redis": { "status": "UP" } }`

#### Scenario: Redis indisponível
- **WHEN** o Redis não está acessível
- **THEN** `GET /actuator/health` retorna `{ "redis": { "status": "DOWN" } }`

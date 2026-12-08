# 🌡️ fqsensors

Sistema de microsserviços para **gerenciamento e monitoramento de temperatura** de dispositivos, pensado para cenários como frigoríficos e caminhões frigoríficos.

> Projeto de estudo desenvolvido na formação **Microsserviços Especialista**, da AlgaWorks. Não há hardware: as leituras dos sensores são simuladas por requisições HTTP.

![Java](https://img.shields.io/badge/Java-21-orange) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.1-6DB33F) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-3-FF6600)

## O problema

Em uma cadeia de frio, uma temperatura fora do limite pode estragar uma carga inteira. O sistema permite cadastrar sensores, ativar o monitoramento, receber leituras, guardar o histórico e sinalizar quando um limite é atingido.

## Arquitetura

```mermaid
flowchart LR
    U([Cliente da API]) -->|REST| DM[Device Management :8080]
    S([Sensor simulado]) -->|POST text/plain| TP[Temperature Processing :8081]
    DM -->|REST: ativar, desativar, consultar| TM[Temperature Monitoring :8082]
    TP -->|publica leitura| EX{{Fanout exchange}}
    EX --> Q1[[fila process-temperature]]
    EX --> Q2[[fila alerting]]
    Q1 --> TM
    Q1 -.->|falha após retentativas| DLQ[[dead-letter queue]]
    Q2 --> TM
    U -->|limites e histórico| TM
    DM --- D1[(H2)]
    TM --- D2[(H2)]
```

| Serviço | Porta | Responsabilidade | Repositório |
|---|---|---|---|
| Device Management | 8080 | Cadastro, ativação e desativação de sensores | [device-management](https://github.com/fantestiQ/ems-fqsensors-device-management) |
| Temperature Processing | 8081 | Recebe a leitura, valida e publica no RabbitMQ | [temperature-processing](https://github.com/fantestiQ/ems-fqsensors-temperature-processing) |
| Temperature Monitoring | 8082 | Última temperatura, histórico, limites e alertas | [temperature-monitoring](https://github.com/fantestiQ/ems-fqsensors-temperature-monitoring) |

## Fluxo de uma leitura

1. O Processing recebe o valor e gera um evento com UUIDv7, sensor, data e temperatura.
2. O evento vai para a exchange `temperature-processing.temperature-received.v1.e`.
3. A exchange entrega uma cópia para cada fila:
   - `temperature-monitoring.process-temperature.v1.q`: se o sensor está ativo, atualiza a última temperatura e grava o histórico.
   - `temperature-monitoring.alerting.v1.q`: compara o valor com os limites do sensor.
4. Se o valor for **maior ou igual ao máximo** ou **menor ou igual ao mínimo**, o alerta é registrado no log da aplicação.

## Destaques técnicos

- **Comunicação síncrona** com `RestClient` e HTTP Interface (`@HttpExchange`), com timeout de conexão (3s) e de leitura (5s).
- **Tratamento de erros** com `ProblemDetail`: 502 para erro do serviço remoto e 504 para timeout.
- **Comunicação assíncrona** com RabbitMQ e fanout exchange.
- **Competing Consumers**: 2 a 3 consumidores por fila, com prefetch 5.
- **Retry**: até 4 novas tentativas com intervalo crescente (de 10s até 30s).
- **Dead-Letter Queue**: mensagens da fila de processamento que continuam falhando vão para `temperature-monitoring.process-temperature.v1.dlq`. O plugin Shovel está habilitado para movê-las pelo painel do RabbitMQ.
- **Identificadores** TSID para sensores e UUIDv7 para leituras.
- **Um banco por serviço** com estado (H2 em arquivo).

## Tecnologias

Java 21, Spring Boot 4.1, Spring Web MVC, Spring Data JPA, Spring AMQP, RabbitMQ, H2, Gradle, Lombok e Docker Compose.

## Como executar

Pré-requisitos: JDK 21, Docker e Git.

```bash
git clone --recurse-submodules https://github.com/fantestiQ/ems-fqsensors-meta.git
cd ems-fqsensors-meta
docker compose up -d
```

Em três terminais, **nesta ordem** (o Processing cria a exchange usada pelo Monitoring):

```bash
cd microservices/temperature-processing && ./gradlew bootRun
cd microservices/temperature-monitoring && ./gradlew bootRun
cd microservices/device-management && ./gradlew bootRun
```

No Windows, use `.\gradlew.bat bootRun`.

Painel do RabbitMQ: http://localhost:15672 (usuário e senha `rabbitmq`, apenas para desenvolvimento local).

Se você já tinha as filas criadas por uma versão anterior, apague a fila `temperature-monitoring.process-temperature.v1.q` no painel antes de subir o Monitoring, pois o RabbitMQ não altera os argumentos de uma fila existente.

## Testando o fluxo

Os exemplos usam sintaxe Bash (no Windows, use o Git Bash).

```bash
# 1. Cadastrar um sensor (guarde o "id" retornado)
curl -X POST http://localhost:8080/api/sensors \
  -H "Content-Type: application/json" \
  -d '{"name":"Camara fria 01","ip":"192.168.0.10","location":"Niteroi","protocol":"MQTT","model":"FQ-100"}'

ID=cole_o_id_aqui

# 2. Ativar o monitoramento
curl -X PUT http://localhost:8080/api/sensors/$ID/enable

# 3. Definir os limites
curl -X PUT http://localhost:8082/api/sensors/$ID/alert \
  -H "Content-Type: application/json" \
  -d '{"maxTemperature":8,"minTemperature":-5}'

# 4. Simular uma leitura acima do máximo
curl -X POST http://localhost:8081/api/sensors/$ID/temperatures/data \
  -H "Content-Type: text/plain" -d "12.5"

# 5. Consultar o histórico
curl http://localhost:8082/api/sensors/$ID/temperatures
```

No log do Monitoring deve aparecer `Alert Max Temp`.

## Endpoints

**Device Management (8080)**

| Método | Rota | Ação |
|---|---|---|
| POST | `/api/sensors` | Cadastrar |
| GET | `/api/sensors` | Listar (paginado) |
| GET | `/api/sensors/{id}` | Buscar |
| GET | `/api/sensors/{id}/detail` | Sensor com dados de monitoramento |
| PUT | `/api/sensors/{id}` | Atualizar |
| DELETE | `/api/sensors/{id}` | Remover |
| PUT / DELETE | `/api/sensors/{id}/enable` | Ativar / desativar |

**Temperature Processing (8081)**

| Método | Rota | Ação |
|---|---|---|
| POST | `/api/sensors/{id}/temperatures/data` | Enviar leitura (`text/plain`) |

**Temperature Monitoring (8082)**

| Método | Rota | Ação |
|---|---|---|
| GET | `/api/sensors/{id}/monitoring` | Estado e última temperatura |
| PUT / DELETE | `/api/sensors/{id}/monitoring/enable` | Ativar / desativar |
| GET / PUT / DELETE | `/api/sensors/{id}/alert` | Consultar, definir ou remover limites |
| GET | `/api/sensors/{id}/temperatures` | Histórico (paginado) |

## Próximos passos

- Enviar alertas por notificação (hoje ficam apenas no log).
- Ampliar os testes automatizados.
- Externalizar URLs e credenciais e trocar o H2 por um banco de produção.

## Autor

**Isac** · [GitHub](https://github.com/fantestiQ)

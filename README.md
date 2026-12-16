# Talleres360 — DSY1107 Desarrollo Cloud Native I · Evaluación Final Transversal

**Autor:** Heinrich Werner Gromsch Sanz (trabajo individual)

Código fuente completo del proyecto del semestre: una solución distribuida de
microservicios en AWS con **Amazon Cognito** (IDaaS, OAuth 2.0 / OIDC + PKCE),
**API Gateway** (API Manager con validación de JWT y scopes), **5 microservicios
Spring Boot** en ECS Fargate con **RDS PostgreSQL**, frontend **React** en Amplify,
**clúster RabbitMQ de 2 nodos** y **Kafka con 3 Zookeeper + 3 brokers y Kafka UI**,
todo declarado con Terraform y docker-compose.

| Evaluación | Qué se incorporó | Repositorio de esa etapa |
|---|---|---|
| EP1 · EP2 | Cognito, API Gateway con JWT, Spring Boot en ECS, RDS, React en Amplify, Terraform | [DSY1107-Prueba1](https://github.com/hgromsch/DSY1107-Prueba1) |
| EP3 · EP4 | Clúster RabbitMQ de 2 nodos, 3 colas + DLQ, exchanges direct y topic, `rabbit-admin-ms` | [DSY1107-Prueba2](https://github.com/hgromsch/DSY1107-Prueba2) |
| EP5 · EP6 | Kafka 3 ZK + 3 brokers, Kafka UI, 2 tópicos 3 × 3, `analitica-ms`, `kafka-admin-ms` | [DSY1107-Prueba3](https://github.com/hgromsch/DSY1107-Prueba3) |
| **EFT** | Todo integrado en este repositorio | este |

## Mapa de la pauta del encargo (EFT)

| Indicador | Dónde está |
|---|---|
| Backend completo, compila y responde a pruebas (11 %) | `backend/` — 5 microservicios; `mvn verify`: **75 pruebas en verde** |
| Frontend completo, modular, sin errores (9 %) | `frontend/` — React 19 + Vite; `npm run build` sin errores |
| Frontend con login del IDaaS y JWT en las llamadas (6 %) | `frontend/src/auth.js` (Authorization Code + PKCE), `frontend/src/api.js` (Bearer) |
| Backend con filtros que validan el JWT (6 %) | `config/SecurityConfig.java` + `config/CognitoClientIdValidator.java` en cada ms; `@PreAuthorize` por endpoint |
| Integración con base de datos cloud (6 %) | Entidades JPA (`model/`), `repository/*Repository.java`, datasource de RDS en `application.yml` |
| docker-compose del clúster RabbitMQ (8 %) | [`rabbitmq/docker-compose.yml`](rabbitmq/docker-compose.yml) (2 nodos) |
| Productores y consumidores RabbitMQ (12 %) | `mensajeria/productor` y `mensajeria/consumidor` de talleres-ms y notificaciones-ms |
| DLQ y registro de mensajes no entregados (6 %) | DLX por cola en `RabbitMQConfig`, `ConsumidorConAck`, `ManejadorMensajesNoEntregados` |
| Microservicio administrador de RabbitMQ (6 %) | [`backend/rabbit-admin-ms`](backend/rabbit-admin-ms) — colas, exchanges y bindings |
| docker-compose de Kafka: 3 Zookeeper + 3 brokers (15 %) | [`kafka/docker-compose.yml`](kafka/docker-compose.yml) + `kafka/scripts/topicos.conf` |
| Productores y consumidores Kafka (10 %) | `streaming/productor` y `streaming/consumidor` de talleres-ms, analitica-ms y notificaciones-ms |
| Microservicio administrador de Kafka (5 %) | [`backend/kafka-admin-ms`](backend/kafka-admin-ms) — tópicos y configuraciones |
| docker-compose de Kafka UI | [`kafka/docker-compose.kafka-ui.yml`](kafka/docker-compose.kafka-ui.yml) |

Verificado el 16-12-2026 sobre este repositorio: los 5 microservicios compilan y
pasan sus pruebas (talleres-ms 24, notificaciones-ms 14, rabbit-admin-ms 14,
analitica-ms 14, kafka-admin-ms 9), el frontend compila y los tres docker-compose
son válidos (`docker compose config`). El despliegue en AWS Academy se hizo en
las EP4 y EP6; el informe del examen reúne las capturas.

> El frontend es **React** (no Angular) por indicación del docente.

## Detalle de la última etapa (EP5 · EP6)

Sistema de **solicitud y aprobación de participación en talleres** (Pruebas 1 y 2)
al que se le incorpora **streaming de eventos con Apache Kafka**, sin quitar
nada de lo anterior:

- **Arquitectura Kafka con docker-compose:** ensemble de **3 Zookeeper + 3 brokers**
  y **Kafka UI**, en una EC2 de AWS.
- **2 tópicos de negocio de 3 particiones × 3 réplicas** (+ sus Dead Letter Topics),
  con políticas de retención y limpieza distintas según su uso.
- **Productores y consumidores con DTO** en Spring Boot, con **consumer groups**
  que muestran balanceo de carga y publicación/suscripción.
- **Manejo de errores:** validación, reintentos con backoff exponencial, DLT,
  idempotencia y logs con el contexto Kafka (tópico, partición, offset, clave).
- **kafka-admin-ms:** microservicio que crea, modifica, inspecciona y elimina
  tópicos y configuraciones, y supervisa consumer groups (offsets y lag).
- Todo lo de la Prueba 2 sigue funcionando: Cognito (OAuth2/OIDC + PKCE),
  API Gateway con validación JWT y scopes, ECS Fargate, RDS y el clúster
  RabbitMQ de 2 nodos con 3 colas + DLQ.

> El frontend es **React** (no Angular) por indicación del docente.

## Estructura del repositorio

```
backend/
  talleres-ms/        Talleres y solicitudes · PRODUCTOR de talleres360.solicitudes.eventos
                      · CONSUMIDOR de talleres360.ocupacion.talleres (grupo talleres360-catalogo)
  analitica-ms/       NUEVO · CONSUMIDOR de solicitudes (grupo talleres360-analitica, 3 hilos)
                      · calcula demanda/ocupación · PRODUCTOR de talleres360.ocupacion.talleres
                      · monitor de los DLT (grupo talleres360-monitor-dlt)
  notificaciones-ms/  RabbitMQ (Prueba 2) + CONSUMIDOR de ocupación (grupo talleres360-alertas-ocupacion)
  kafka-admin-ms/     NUEVO · API REST de administración de Kafka (AdminClient)
  rabbit-admin-ms/    API REST de administración de RabbitMQ (Prueba 2)
frontend/             SPA React + Vite: catálogo con nivel de demanda, "Analítica en vivo", consola "Kafka"
kafka/                docker-compose.yml (3 ZK + 3 brokers), docker-compose.kafka-ui.yml, scripts de tópicos
rabbitmq/             docker-compose.yml del clúster RabbitMQ de 2 nodos
terraform/            Toda la infraestructura AWS (Cognito, API Gateway, ECS, RDS, Amplify, EC2 RabbitMQ, EC2 Kafka)
.github/workflows/    build (matriz de 5 microservicios) y deploy
```

## Arquitectura

```mermaid
flowchart LR
    F[React · Amplify] -->|Bearer JWT| G[API Gateway<br/>JWT authorizer + scopes]
    G --> T[talleres-ms]
    G --> AN[analitica-ms]
    G --> N[notificaciones-ms]
    G --> KA[kafka-admin-ms]
    G --> RA[rabbit-admin-ms]
    subgraph EC2K [EC2 · Kafka · docker compose]
      ZK[zookeeper-1..3] --- K[kafka-1..3]
      UI[Kafka UI :8090] --- K
    end
    T -- "T1 solicitudes.eventos" --> K
    K -- "grupo talleres360-analitica" --> AN
    AN -- "T2 ocupacion.talleres" --> K
    K -- "grupo talleres360-catalogo" --> T
    K -- "grupo talleres360-alertas-ocupacion" --> N
    KA -- AdminClient --> K
    T & N -. Prueba 2 .-> R[(RabbitMQ 2 nodos)]
```

### Tópicos

| Tópico | Part. × répl. | Política | Clave | Productor | Consumer groups |
|---|---|---|---|---|---|
| `talleres360.solicitudes.eventos` | 3 × 3 | `delete`, 7 días, 1 GiB/partición, `min.insync.replicas=2`, lz4 | `tallerId` | talleres-ms | `talleres360-analitica` (3 consumidores) |
| `talleres360.ocupacion.talleres` | 3 × 3 | `compact` (último estado por taller), `min.insync.replicas=2` | `tallerId` | analitica-ms | `talleres360-catalogo` (talleres-ms), `talleres360-alertas-ocupacion` (notificaciones-ms) |
| `<tópico>.DLT` (×2) | 3 × 3 | `delete`, 14 días | la original | DeadLetterPublishingRecoverer | `talleres360-monitor-dlt` (analitica-ms) |

**RabbitMQ vs Kafka en este sistema:** RabbitMQ sigue llevando comandos y
avisos punto a punto (notificaciones, comprobantes); Kafka es el **registro
de eventos reproducible** que alimenta la analítica en tiempo real y permite
re-procesar la historia (reset de offsets).

### Garantías y manejo de errores

| Lado | Configuración | Para qué |
|---|---|---|
| Productor | `acks=all`, `enable.idempotence=true`, `retries=10` | no perder ni duplicar mensajes si cae un broker |
| Tópico | `replication.factor=3`, `min.insync.replicas=2` | se sigue escribiendo con 1 broker caído, sin perder datos |
| Consumidor | commit manual por registro (`ack-mode: record`), `read_committed` | at-least-once |
| Consumidor | `ErrorHandlingDeserializer` | un JSON ilegible no bloquea la partición |
| Consumidor | `DefaultErrorHandler` + backoff 1 s → 2 s → 4 s | reintento de errores transitorios |
| Consumidor | `EventoInvalidoException` no reintentable | un evento inválido va directo al DLT |
| Consumidor | `DeadLetterPublishingRecoverer` → `<tópico>.DLT` (misma partición) | nada se pierde; headers con el error |
| Consumidor | tabla de `eventoId` procesados | idempotencia ante reentregas |

## Puesta en marcha

```bash
# Local: Kafka (3 ZK + 3 brokers) + Kafka UI
cd kafka && cp .env.example .env
docker compose up -d                                   # crea también los tópicos (servicio kafka-init)
docker compose -f docker-compose.kafka-ui.yml up -d    # http://localhost:8090
scripts/estado.sh                                      # brokers, tópicos, ISR, consumer groups y lag

# AWS (Learner Lab con credenciales vigentes)
cd terraform && terraform init && terraform apply
terraform/scripts/publicar-ecs.sh            # build + push + redeploy de los 5 microservicios
terraform/scripts/deploy-frontend.sh         # build + deploy del front en Amplify
```

Usuarios de demostración (Cognito): `solicitante@duoc.cl`, `aprobador@duoc.cl`
(ve la analítica) y `admin@duoc.cl` (además administra RabbitMQ y Kafka).

Detalle en [`kafka/README.md`](kafka/README.md) y [`backend/README.md`](backend/README.md).

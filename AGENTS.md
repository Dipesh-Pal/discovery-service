# AGENTS.md — discovery-service

## System context
This repo is part of a Razorpay-like payment gateway made of Spring Boot 4.1.1 / Java 25 microservices, each in its own Git repo: `api-gateway-service` :8080, `merchant-service` :9010, `payment-service` :9020, `vault-service` :9040, `operations-service` :9030, shared `common-lib`, `config-service` :8888, and the config repo `distributed-razorpay-config`. If present, `../AGENTS.md` and `../docs/ai-kb/` describe the whole system.

**This service** is the Netflix Eureka server (`@EnableEurekaServer`, `DiscoveryServiceApplication`) on **port 8761**. Every other service registers here. The gateway routes use `lb://<service-name>`, and Feign clients resolve `@FeignClient(name = "<service-name>")` through Eureka.

## Safety rules
- Never open `.env` or `*.pem` files, and never print environment variables. Don't commit, push, or switch branches unless asked.

## Configuration (`src/main/resources/application.yml`; it does NOT use config-service)
- `server.port: 8761`, `eureka.client.register-with-eureka: false`, `fetch-registry: false`, `defaultZone: http://localhost:8761/eureka/`.
- `instance.prefer-ip-address: true`, `instance-id: ${spring.application.name}:${server.port}`.
- Imports `.env` files as properties (none are needed today).
- Dependencies: `spring-cloud-starter-netflix-eureka-server` and actuator. Spring Cloud `2025.1.3`.
- Clients point to it via `${EUREKA_SERVER_URL:http://localhost:8761/eureka/}` (shared `application.yml` in the config repo).

## Build and run
- `./mvnw spring-boot:run`. **Start it first.** The full order is discovery-service → config-service → api-gateway-service → the other services.
- Test: `contextLoads()` only.

## Notes
- It runs as a single node; there's no peer replication or security on the dashboard (local development setup).
- Service names that must stay stable: `api-gateway-service`, `merchant-service`, `payment-service`, `vault-service`, `operations-service`, `config-service`.

## Keep this file current
Update it if the port, replication, or security changes. If the workspace is present, also update `../docs/ai-kb/configuration-and-ops.md`.

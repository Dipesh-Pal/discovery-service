# Copilot instructions — discovery-service
Read [`AGENTS.md`](../AGENTS.md) first. It is the source of truth.
- Part of a Razorpay-like gateway made of Java 25 / Spring Boot 4.1.1 microservices, each in its own Git repo:
  - `api-gateway-service` :8080
  - `merchant-service` :9010
  - `payment-service` :9020
  - `vault-service` :9040
  - `operations-service` :9030
  - `common-lib`
  - Eureka :8761
  - `config-service` :8888 (serves the `distributed-razorpay-config` repo from GitHub)
- Never open `.env` or `*.pem` files, and never print environment variables or write secret values. Refer to secrets by variable name only.
- This is the Eureka server on port 8761, single node, and doesn't use config-service. Start it first.
- Gateway routes (`lb://`) and Feign clients resolve services by `spring.application.name`, so keep those names stable.

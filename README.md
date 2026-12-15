# customer-service

[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/dashaun-group/customer-service/badge)](https://scorecard.dev/viewer/?uri=github.com/dashaun-group/customer-service) [![CodeQL](https://github.com/dashaun-group/customer-service/actions/workflows/codeql.yml/badge.svg)](https://github.com/dashaun-group/customer-service/actions/workflows/codeql.yml) [![Known Vulnerabilities](https://snyk.io/test/github/dashaun-group/customer-service/badge.svg)](https://snyk.io/test/github/dashaun-group/customer-service) [![Security Policy](https://img.shields.io/badge/Security-Policy-blue?logo=github)](https://github.com/dashaun-group/customer-service/security/policy)
![Java 8](https://img.shields.io/badge/Java-8-b07219?logo=openjdk&logoColor=white) ![Spring Boot 2.7.0](https://img.shields.io/badge/Spring%20Boot-2.7.0-6db33f?logo=springboot&logoColor=white) ![Spring Cloud 2021.0.3](https://img.shields.io/badge/Spring%20Cloud-2021.0.3-6db33f?logo=spring&logoColor=white)

**Customer and member profiles for the dashaun-group insurance platform.** Every journey through the platform starts with a member, and this service answers who they are.

> Part of **[dashaun-group](https://github.com/dashaun-group)**, a Spring Cloud microservices platform on Java 8 and Spring Boot 2.7, built as the baseline for live [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) upgrade demos.
>
> [api-gateway](https://github.com/dashaun-group/api-gateway) · [eureka-server](https://github.com/dashaun-group/eureka-server) · **customer-service** · [quote-service](https://github.com/dashaun-group/quote-service) · [underwriting-service](https://github.com/dashaun-group/underwriting-service) · [policy-service](https://github.com/dashaun-group/policy-service) · [payment-service](https://github.com/dashaun-group/payment-service) · [claims-service](https://github.com/dashaun-group/claims-service)

## Where it fits

customer-service registers with [eureka-server](https://github.com/dashaun-group/eureka-server) on startup. The [api-gateway](https://github.com/dashaun-group/api-gateway) routes `/api/customers/**` to it by name (`lb://customer-service`), so on Cloud Foundry it only needs the internal route `customer-service.apps.internal`.

```mermaid
flowchart LR
    user(["Client"])
    gw["api-gateway"]
    eureka[("eureka-server")]
    svc["<b>customer-service</b><br/>/api/customers"]

    user -->|"/api/customers/**"| gw
    gw -->|"lb://customer-service"| svc
    svc -.->|register| eureka
    gw -.->|discover| eureka

    classDef me fill:#14361f,stroke:#6db33f,color:#ecfdf5,stroke-width:3px
    classDef other fill:#111827,stroke:#4b5563,color:#e5e7eb
    class svc me
    class user,gw,eureka other
```

## Its role in the story

The story starts here. Member `C-1001`, Dana Rivera, has been a member since 2016 and holds the `PREFERRED` tier. That customer ID is what [quote-service](https://github.com/dashaun-group/quote-service) prices, what [underwriting-service](https://github.com/dashaun-group/underwriting-service) scores, and what [policy-service](https://github.com/dashaun-group/policy-service) issues a policy to.

```mermaid
flowchart LR
    customer["customer-service<br/>C-1001"]
    quote["quote-service<br/>Q-2026-0117"]
    underwriting["underwriting-service<br/>ACCEPT"]
    policy["policy-service<br/>PL-40012"]
    payment["payment-service<br/>$184.50/mo"]
    claims["claims-service<br/>CL-90021"]

    customer --> quote --> underwriting --> policy --> payment
    policy --> claims

    classDef me fill:#14361f,stroke:#6db33f,color:#ecfdf5,stroke-width:3px
    classDef other fill:#111827,stroke:#4b5563,color:#e5e7eb
    class customer,quote,underwriting,policy,payment,claims other
    class customer me
```

The services do not call each other and there is no database. Every response is static JSON, which keeps the demo fast and predictable while the IDs still line up across services. The [organization overview](https://github.com/dashaun-group#the-business-story) tells the whole story.

## Endpoints

| Method | Path | Returns |
| :--- | :--- | :--- |
| GET | `/api/customers` | All customers (`C-1001`, `C-1002`) |
| GET | `/api/customers/{id}` | One customer profile with tier and address |
| GET | `/actuator/health` | Health check used by Cloud Foundry |
| GET | `/actuator/info` | Spring Boot version, Java runtime, start time, and uptime |
| GET | `/actuator/metrics/{name}` | Standard Actuator metrics; the gateway dashboard reads `application.ready.time` and `jvm.memory.used` |

Example through the gateway:

```bash
curl http://localhost:8080/api/customers/C-1001
```

```json
{"id":"C-1001","name":"Dana Rivera","memberSince":"2016-03-14","tier":"PREFERRED","address":{"city":"San Antonio","state":"TX"}}
```

## What `/actuator/info` reports

This is the data behind the [gateway dashboard](https://github.com/dashaun-group/api-gateway#the-live-dashboard), and the evidence that an upgrade really happened:

```json
{
  "spring": { "boot": { "version": "2.7.0" } },
  "java": { "version": "1.8.0_<update>", "vendor": "<vendor>", "vm": "<vm name>" },
  "startup": { "startedAt": "4:34PM on October 6, 2026", "epochMillis": 1791322440000, "uptimeSeconds": 42 }
}
```

## Configuration

| Property | Environment variable | Default | Purpose |
| :--- | :--- | :--- | :--- |
| `server.port` | `PORT` | `8080` | HTTP port; Cloud Foundry sets `PORT` |
| `eureka.client.serviceUrl.defaultZone` | `EUREKA_URL` | `http://eureka-server.apps.internal:8080/eureka` | Where to find the registry |
| `eureka.instance.hostname` | `EUREKA_INSTANCE_HOSTNAME` | `customer-service.apps.internal` | Hostname this instance registers with |
| `demo.timezone` | | `America/Chicago` | Time zone for `startup.startedAt` |

## Built with

- Spring Boot 2.7.0 on Java 8 (Spring Web MVC)
- Spring Cloud Netflix Eureka client (Spring Cloud 2021.0.3)
- Spring Boot Actuator with custom `InfoContributor` beans for Spring Boot version, Java runtime, and startup time

## Run locally

Start [eureka-server](https://github.com/dashaun-group/eureka-server) on port 8090 first, then run this service on a free port:

```bash
PORT=8081 EUREKA_URL=http://localhost:8090/eureka EUREKA_INSTANCE_HOSTNAME=localhost ./mvnw spring-boot:run
curl http://localhost:8081/api/customers/C-1001
```

The [organization overview](https://github.com/dashaun-group#run-it-locally) has the full start order for the platform.

## Deploy to Cloud Foundry

```bash
./mvnw package && cf push
cf add-network-policy customer-service eureka-server --port 8080 --protocol tcp
cf add-network-policy api-gateway customer-service --port 8080 --protocol tcp
```

[`manifest.yml`](manifest.yml) uses the Java buildpack with a JRE 8, 1G of memory, an HTTP health check on `/actuator/health`, and the internal-only route `customer-service.apps.internal`.

## In the upgrade demo

Like every application in the platform, this one starts on Java 8, Spring Boot 2.7.0, and Spring Cloud 2021.0.3. [Spring Application Advisor](https://enterprise.spring.io/spring-application-advisor) builds an upgrade plan for it, applies each step as reviewable code changes, and the service is pushed again. It is a plain Spring MVC service, which makes it a good first application to upgrade on stage: the audience sees the dashboard row change from Spring Boot 2.7.0 and Java 1.8 to the new versions within 10 seconds. The [organization overview](https://github.com/dashaun-group#the-upgrade-demo) walks through the full flow.

## Security

See [SECURITY.md](SECURITY.md) to report a vulnerability privately. CodeQL and OpenSSF Scorecard run on every push to `main`.

---

<sub>Built and maintained by [DaShaun Carter](https://dashaun.com), Spring Developer Advocate at Broadcom. More talks, workshops, and demos at [dashaun.com](https://dashaun.com). The company, people, and data in this platform are fictional.</sub>

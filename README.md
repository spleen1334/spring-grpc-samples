# Spring gRPC Samples — Learning Project

Personal learning archive for Spring Boot gRPC samples covering a server, a client, and a servlet/Tomcat variant.

## Attribution and notice

These samples are copied/adapted from Spring/gRPC sample material referenced in the module READMEs, including:

- Spring gRPC samples
- gRPC Spring Boot Starter examples: <https://github.com/yidongnan/grpc-spring-boot-starter>

This repository is published as a learning archive with attribution preserved in the original module READMEs. It is not an official Spring project.

## Project structure

```text
.
├── grpc-server/   # Spring Boot gRPC server with health/reflection and SSL test resources
├── grpc-client/   # Spring Boot gRPC client sample
└── grpc-tomcat/   # gRPC over servlet/Tomcat sample with tracing
```

## Learning goals

- Define protobuf service contracts and generate Java stubs.
- Run a Spring Boot gRPC server and call it with `grpcurl`.
- Build a standalone Spring Boot gRPC client.
- Compare Netty gRPC server behavior with servlet/Tomcat-based gRPC.
- Explore native image build support for simple gRPC apps.

## Running locally

Server:

```bash
cd grpc-server
./mvnw spring-boot:run
grpcurl -d '{"name":"Hi"}' -plaintext localhost:9090 Simple.SayHello
```

Client:

```bash
cd grpc-client
export LAUNCHED_GRPC_PORT=9090
./mvnw spring-boot:run
```

Tomcat variant:

```bash
cd grpc-tomcat
./mvnw spring-boot:run
```

## Test SSL resources

`grpc-server/src/test/resources/test.jks` and `application-ssl.properties` contain test-only SSL material and placeholder passwords for local tests. Do not reuse them for real systems.

## Validation

```bash
mvn -f grpc-server/pom.xml test
mvn -f grpc-client/pom.xml test
mvn -f grpc-tomcat/pom.xml test
```

## Suggested GitHub topics

`java`, `spring-boot`, `grpc`, `protobuf`, `spring-grpc`, `maven`, `gradle`, `native-image`, `tomcat`, `learning-project`

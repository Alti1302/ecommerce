# E-commerce API

API REST em Spring Boot com persistência JPA/Hibernate utilizando PostgreSQL em container Docker.

## Tecnologias

- **Java 17**
- **Spring Boot 4.0.10** (Spring Data JPA, WebMVC)
- **PostgreSQL** (banco de dados relacional)
- **Maven Wrapper**

## Como Executar

### 1. Subir o Banco de Dados (Docker)
Na pasta do projeto, navegue até o diretório do Docker e suba o container do PostgreSQL:
```bash
cd docker
docker compose up -d
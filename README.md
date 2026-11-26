# Baozi Store API

API REST desenvolvida em **Java 25** com **Spring Boot 4.2.0**, **Spring Data JPA / Hibernate 7.4.15** e **MySQL** (`baozi_store`) para gestão de clientes, produtos e pedidos da *Baozi Store*.

## Tecnologias Utilizadas

* **Java 25**
* **Spring Boot 4.2.0** (Spring Web, Spring Data JPA)
* **Hibernate / JPA 7.4.15**
* **MySQL** (base de dados `baozi_store`)
* **Maven**

## Endpoints Principais

* **Clientes (`/clientes`):** `POST /clientes`, `GET /clientes`, `GET /clientes/{id}`, `DELETE /clientes/{id}`
* **Produtos (`/produtos`):** `POST /produtos`, `GET /produtos`, `GET /produtos/{id}`, `DELETE /produtos/{id}`
* **Pedidos (`/pedidos`):** `POST /pedidos`, `GET /pedidos`, `GET /pedidos/{id}`, `DELETE /pedidos/{id}` (com validação de cliente, produto e quantidade na criação)

## Como Executar Localmente

1. Crie a base de dados no MySQL:
   ```sql
   CREATE DATABASE baozi_store;
   ```
2. Configure o acesso ao MySQL em `src/main/resources/application.properties` (ou `application.yml`).
3. Execute a aplicação na porta `8080`:
   ```bash
   mvn spring-boot:run
   ```
4. Teste os endpoints no Postman em `http://localhost:8080`.
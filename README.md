# Baozi Store – API REST

API REST para controle de clientes, produtos e pedidos da Baozi Store.
Java 17 · Spring Boot · Spring Data JPA · MySQL 8.4.

## Como rodar

```bash
docker compose up -d       # sobe o MySQL em localhost:3306 (root/root, banco baozi_store)
./mvnw spring-boot:run     # sobe a API em http://localhost:8080
```

As tabelas são criadas automaticamente pelo Hibernate (`ddl-auto=update`).

## Estrutura

```
src/main/java/br/com/baozistore
├── model        Cliente, Produto, Pedido (entidades JPA)
├── repository   repositórios Spring Data JPA
└── controller   endpoints REST
```

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| POST | `/clientes` · `/produtos` · `/pedidos` | Criar |
| GET | `/clientes` · `/produtos` · `/pedidos` | Listar todos |
| GET | `/{recurso}/{id}` | Consultar por ID |
| PUT | `/{recurso}/{id}` | Atualizar |
| DELETE | `/{recurso}/{id}` | Apagar |

Exemplos de corpo:

```json
POST /clientes  {"nome": "Breno4735404", "clienteDesde": "2026-11-30"}
POST /produtos  {"nome": "Baozi de Porco", "preco": 8.50, "estoque": true}
POST /pedidos   {"cliente": {"id": 1}, "produto": {"id": 1}, "quantidade": 6}
```

`POST /pedidos` retorna 404 se o cliente ou o produto não existir.

## Postman

Importe `docs/baozi-store.postman_collection.json`.

## Diagrama de caso de uso

`docs/caso-de-uso.png` (fonte: `docs/caso-de-uso.svg`; versão PlantUML em `docs/caso-de-uso.puml`).

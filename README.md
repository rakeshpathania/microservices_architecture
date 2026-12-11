# Microservices Architecture (E-commerce Backend)

An e-commerce backend split into independent Node.js services that communicate asynchronously over RabbitMQ, sit behind an NGINX reverse proxy, and run together with Docker Compose. The same app also exists as a single service in [monolithic_architecture](https://github.com/rakeshpathania/monolithic_architecture) for comparison.

## Services

| Service | Port | Responsibility |
|---|---|---|
| customer | 8001 | Sign-up, login (JWT), addresses, profile, wishlist and order history |
| products | 8002 | Product catalogue, categories, wishlist and cart actions |
| shopping | 8003 | Cart and order placement |
| gateway | 8000 | Express API gateway (express-http-proxy) for local development |
| nginx-proxy | 80 | Routes `/customer`, `/shopping` and `/` to the right service |

Each service owns its data in MongoDB and publishes events to a RabbitMQ exchange (amqplib), so a cart or order change in one service updates the others without direct HTTP calls between them.

## Tech stack

Node.js · Express · RabbitMQ · MongoDB (Mongoose) · NGINX · Docker Compose · JWT

## Running locally

```bash
docker compose up --build
```

This starts MongoDB, RabbitMQ, the three services and NGINX. The API is then available at `http://localhost`. Each service reads its settings from its own `.env.dev` file.

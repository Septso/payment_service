# Desafio de Microsserviços — Sistema de Pagamentos e Notificações

## 📖 Introdução

Este projeto implementa uma solução baseada em **microsserviços** para simular o processamento de pagamentos com envio de notificações de forma assíncrona, utilizando **Node.js**, **PostgreSQL**, **RabbitMQ** e **Docker Compose**.

O desafio foi desenvolvido em contexto acadêmico com o objetivo de:
- Compreender a arquitetura de microsserviços;
- Aplicar comunicação assíncrona com mensageria;
- Persistir dados em um banco relacional;
- Orquestrar serviços com Docker Compose.

---

## 🏗 Arquitetura da Solução

A arquitetura proposta é composta por dois microsserviços independentes:

- **Payment Service**  
  Responsável por receber requisições de criação de pagamento, salvar no banco de dados com status `pending`, publicar mensagens no RabbitMQ e posteriormente confirmar a transação (atualizando o status para `success`).

- **Notification Service**  
  Consome mensagens publicadas no RabbitMQ e envia notificações (nesta implementação, via `console.log`, mas facilmente extensível para e-mail, SMS ou push notification).

---

## 🔄 Fluxo de Execução

1. O cliente envia uma requisição `POST /payments` para o **Payment Service**.  
2. O serviço grava o pagamento no banco PostgreSQL com status `pending`.  
3. Uma mensagem `payment_requested` é publicada no RabbitMQ.  
4. O **Notification Service** consome essa mensagem e notifica que o pagamento foi solicitado.  
5. Após alguns segundos (simulação de processamento), o **Payment Service** atualiza o pagamento para `success`.  
6. Uma nova mensagem `payment_confirmed` é publicada no RabbitMQ.  
7. O **Notification Service** consome a mensagem e notifica que o pagamento foi confirmado.  

---

## ⚙️ Tecnologias Utilizadas

- [Node.js](https://nodejs.org/) — plataforma para execução dos microsserviços  
- [Express](https://expressjs.com/) — framework web minimalista  
- [PostgreSQL](https://www.postgresql.org/) — banco de dados relacional  
- [RabbitMQ](https://www.rabbitmq.com/) — broker de mensageria  
- [Docker Compose](https://docs.docker.com/compose/) — orquestração de containers  
- [Nodemon](https://nodemon.io/) — utilitário para desenvolvimento em Node.js  

---

## 📂 Estrutura de Pastas

```
projeto-pagamentos/
│
├── docker-compose.yml        # Orquestra Postgres e RabbitMQ
│
├── payment-service/          # Microsserviço de Pagamentos
│   ├── .env
│   ├── db.js
│   ├── index.js
│   ├── init-db.js
│   ├── package.json
│   └── sql/
│       └── init.sql
│
└── notification-service/     # Microsserviço de Notificações
    ├── .env
    ├── index.js
    └── package.json
```

---

## ▶️ Como Executar o Projeto

### 1. Pré-requisitos
- [Docker Desktop](https://www.docker.com/products/docker-desktop) instalado e em execução  
- [Node.js LTS](https://nodejs.org/) instalado  

### 2. Subir os containers do Postgres e RabbitMQ
Na raiz do projeto:
```bash
docker compose up -d
```

Verifique se os serviços estão ativos:
```bash
docker compose ps
```

### 3. Inicializar o banco de dados
Entre na pasta do `payment-service` e execute:
```bash
npm.cmd run init-db
```

Isso cria a tabela `payments` no Postgres.

### 4. Executar o Payment Service
```bash
npm.cmd run dev
```

### 5. Executar o Notification Service
Em outro terminal:
```bash
npm.cmd run dev
```

---

## 🧪 Testes de Funcionamento

### Criar um pagamento
```bash
curl -X POST http://localhost:3001/payments   -H "Content-Type: application/json"   -d "{\"amount\":149.90, \"currency\":\"BRL\", \"customer_email\":\"cliente@teste.com\"}"
```

### Resposta esperada
```json
{
  "payment": {
    "id": 1,
    "amount": "149.90",
    "currency": "BRL",
    "customer_email": "cliente@teste.com",
    "status": "pending",
    "created_at": "...",
    "updated_at": "..."
  }
}
```

### Logs esperados no Notification Service
```
📩 NOTIF -> Pedido recebido. ID: 1 Valor: 149.90
✅ NOTIF -> Pagamento confirmado. ID: 1
```

---

## 📊 Validação no Banco de Dados
Para visualizar diretamente no Postgres:
```bash
docker compose exec -it postgres psql -U pguser -d payments_db
```

E no console do Postgres:
```sql
\dt
SELECT * FROM payments;
```

---

## 📌 Considerações Finais

Este trabalho apresenta, de forma prática e funcional, uma arquitetura baseada em microsserviços com persistência de dados e comunicação assíncrona via mensageria.  

O projeto pode ser facilmente expandido para casos reais, adicionando:
- Envio de notificações por e-mail ou SMS;
- Microsserviços adicionais (ex.: relatórios, auditoria);
- Deploy em nuvem utilizando Kubernetes.  

Este repositório serve como **demonstração acadêmica** de domínio sobre conceitos modernos de desenvolvimento distribuído, comunicação entre serviços e orquestração de containers.  

---

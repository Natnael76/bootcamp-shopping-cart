# Full-Stack E-Commerce Platform

A full-stack online store built during GoDaddy's 2026 Software Engineering Internship bootcamp. The storefront is built with Next.js, Redux and Material UI, and it talks to a containerized Python REST API backed by PostgreSQL.

![Storefront](images/store.png)
![Cart](images/cart.png)

## Team

Built by a 5-person intern team using GitHub pull requests. My contributions: the checkout page, order confirmation, cart-to-wishlist improvements, add-to-cart/wishlist toast notifications, and merging feature branches into main.

## Features

- **Product catalog**: browse products and add them to the cart or wishlist
- **Cart**: update quantities, remove items and apply promo codes
- **Wishlist**: save items for later and move them to the cart
- **Cart sharing**: create a shareable link that rebuilds a cart snapshot
- **Checkout and order confirmation**: place an order and view its details
- **Login**: user login flow with a loading animation
- **Shopping chatbot**: an assistant that answers product and cart questions through the API's `/v1/chatbot` endpoint

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Next.js (Gasket), React, Redux, Material UI |
| Backend | Python, Falcon, Peewee ORM |
| Database | PostgreSQL |
| DevOps | Docker, Docker Compose |
| Docs | Swagger / OpenAPI |
| Testing | pytest (API), Node test runner (frontend) |

## Backend

The REST API lives in [group-project/BootCampCart-API](https://github.com/Natnael76/group-project/tree/main/BootCampCart-API). It exposes 14 routes covering products, cart items, wishlist items, checkout, orders, promo codes and the chatbot.

## Running Locally

Prerequisites: Node.js 20+ and Docker Desktop.

1. Start the API and database (from the backend repo):

   ```bash
   cd BootCampCart-API
   make start
   ```

   The API runs at http://localhost:8000.

2. Start the storefront:

   ```bash
   npm install
   npm run local
   ```

   Open http://localhost:8080.

## Tests

```bash
node --test tests/
```

The frontend tests cover creating and decoding shared-cart links. The API tests run with pytest through `make test` in the backend repo.

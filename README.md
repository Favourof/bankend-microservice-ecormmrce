# 🛒 E-commerce Checkout System (Microservices POC)

This repository contains the **Cart + Auth Service** implementation for the E-commerce Checkout System Challenge.  
It demonstrates how to break down a monolithic checkout process into microservices, focusing on authentication, cart management, and integration with a product catalog (via an external FakeStore API).

---

## 1. Architectural Proposal (Microservices View)

### Services (High Level)

#### **API Gateway / BFF**

- **Purpose**: Single entry point for the frontend. Handles routing, rate-limiting, security headers, and proxies requests to services and third-party APIs.
- **Responsibilities**:
  - Proxy requests to Cart Service (`/api/cart`, `/api/auth`).
  - Proxy product data from FakeStore API (`/api/products`).
- **Data**: No persistent data; only configuration and runtime logs.

#### **Auth Service (implemented inside Cart Service)**

- **Purpose**: Handle user registration, login, JWT issuance, and user profiles.
- **Data**: User records (username, email, hashed password, role, timestamps).

#### **Cart Service (this repo)**

- **Purpose**: Manage users’ carts. (POC includes `add-to-cart` and `get-cart` endpoints).
- **Data**: Cart items (`userId`, `productId`, `title`, `category`, `description`, `price`, `image`, `quantity`).

#### **Product Catalog**

- **Purpose**: Canonical product data (pricing, images, stock).
- **POC**: Uses [FakeStore API](https://fakestoreapi.com) proxied through the gateway.

#### **Order / Payment Service (Future Work)**

- **Purpose**: Checkout flow, payment capture, order creation, stock reservation.

### Why This Split?

- ✅ **Separation of concerns** → Auth, cart, payments, and catalog evolve independently.
- ✅ **Independent scaling** → Cart vs payment have different load patterns.
- ✅ **Frontend simplicity** → Gateway acts as a BFF (Backend-for-Frontend).

---

## 2. Architecture Diagram

![Architecture Diagram](./e-commerce.jpg)

---

## 3. How to Run Locally (Backend)

### Prerequisites

- Node.js 18+ (or recent LTS)
- npm
- MongoDB (local or Atlas)

### Cart Service Setup

```bash
# Clone the repo
git clone <your-backend-repo-url>
cd cart-service

# Install dependencies
npm install

# Create .env file
PORT=4001
MONGO_URI=mongodb://127.0.0.1:27017/cart-service
JWT_SECRET=yudrdvy6ygfe468378rt3rwdvscfdt3fcedriscudsjdcsatdcfjsvdsjfjvcjcvoqwjdncdihdgcvgdhewdfjewdgvewdfsdvsfcwtyefcdew

# Run the service
npm run dev
```

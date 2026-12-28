# 📈 Verity Wealth

A stock trading platform demo built with React, Node.js and MongoDB. It has a marketing website, a trading dashboard and a REST API.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)

> This is a learning project. It does not place real trades, and prices are sample data.

## 📑 Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Order flow](#-order-flow)
- [Pages](#-pages)
- [Getting started](#-getting-started)
- [API reference](#-api-reference)
- [Data model](#-data-model)
- [Project structure](#-project-structure)
- [Current status](#-current-status)

## ✨ Features

**Website (`frontend/`)**
- Home, About, Products, Pricing and Support pages
- Page-not-found screen

**Dashboard (`dashboard/`)**
- Account summary
- Watchlist with hover actions and a doughnut chart
- Buy order window
- Holdings table with a bar chart
- Positions table
- Funds overview

**Backend (`backend/`)**
- REST API for holdings, positions and new orders
- MongoDB storage through Mongoose

## 🏗 Architecture

```mermaid
flowchart LR
    User((User))
    subgraph FE["frontend (React)"]
        W[Website pages]
    end
    subgraph DB_APP["dashboard (React)"]
        D[Trading dashboard]
        S[(Sample data.js)]
    end
    subgraph BE["backend (Express, port 3002)"]
        API[REST API]
    end
    M[(MongoDB)]

    User --> W
    User --> D
    S -- "watchlist, positions" --> D
    D -- "GET holdings, POST order" --> API
    API --> M
```

The website and the dashboard are separate React apps. Only the dashboard calls the backend.

## 🔄 Order flow

```mermaid
sequenceDiagram
    actor U as User
    participant W as Watchlist
    participant B as Buy window
    participant A as Express API
    participant M as MongoDB

    U->>W: Hover a stock and click Buy
    W->>B: Open with stock name
    U->>B: Enter quantity and price
    B->>A: POST /newOrder
    A->>M: Save order
    A-->>B: Order saved!
```

## 🧭 Pages

```mermaid
flowchart TD
    subgraph Website
        H["/"]
        AB["/about"]
        PR["/product"]
        PC["/pricing"]
        SU["/support"]
        SI["/signup (coming soon)"]
    end
    subgraph Dashboard
        SM["/ Summary"]
        OR["/orders"]
        HO["/holdings"]
        PO["/positions"]
        FU["/funds"]
        AP["/apps (placeholder)"]
    end
```

## 🚀 Getting started

### Prerequisites

- Node.js 18 or later, and npm
- A MongoDB database (local or MongoDB Atlas)

### 1. Clone

```bash
git clone https://github.com/aayeshapathan/Verity-Wealth.git
cd Verity-Wealth
```

### 2. Backend

Create `backend/.env`:

```env
MONGO_URL=your-mongodb-connection-string
PORT=3002
```

```bash
cd backend
npm install
npm start
```

### 3. Dashboard

In a second terminal, from the project root:

```bash
cd dashboard
npm install
npm start          # http://localhost:3000
```

### 4. Website

In a third terminal, from the project root:

```bash
cd frontend
npm install
npm start          # accept the prompt to use another port
```

## 📡 API reference

Base URL: `http://localhost:3002`

| Method | Endpoint        | Body                          | Result              |
| ------ | --------------- | ----------------------------- | ------------------- |
| GET    | `/allHoldings`  | none                          | List of holdings    |
| GET    | `/allPositions` | none                          | List of positions   |
| POST   | `/newOrder`     | `name`, `qty`, `price`, `mode` | Saves an order     |

Example:

```bash
curl -X POST http://localhost:3002/newOrder \
  -H "Content-Type: application/json" \
  -d '{"name":"INFY","qty":1,"price":1555.45,"mode":"BUY"}'
```

A new database is empty, so the Holdings page shows no rows until you add some. `backend/index.js` contains commented-out `/addHoldings` and `/addPositions` routes you can use once to load sample data.

## 🗃 Data model

The three collections are independent of each other.

```mermaid
classDiagram
    class Holding {
        String name
        Number qty
        Number avg
        Number price
        String net
        String day
    }
    class Position {
        String product
        String name
        Number qty
        Number avg
        Number price
        String net
        String day
        Boolean isLoss
    }
    class Order {
        String name
        Number qty
        Number price
        String mode
    }
```

## 📂 Project structure

```text
Verity-Wealth/
├── backend/
│   ├── index.js          # Server and routes
│   ├── model/            # Mongoose models
│   └── schemas/          # Mongoose schemas
├── dashboard/
│   └── src/
│       ├── components/   # Watchlist, holdings, orders, charts
│       └── data/         # Sample data
└── frontend/
    └── src/
        └── landing_page/ # Website pages by section
```

## 🚧 Current status

- [ ] Sign up and login (the Passport packages are installed but not used)
- [ ] Sell orders
- [ ] Orders page showing saved orders
- [ ] Positions read from the API
- [ ] Summary, funds and holdings totals calculated from data
- [ ] Final images in place of the placeholders

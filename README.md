# AI-Powered Stock Market Simulation Platform

A full-stack stock market simulation platform that combines real-time dashboard updates, portfolio tracking, trading strategies, market data, and machine-learning-based trading signals and anomaly detection.

Built using **React.js, Node.js, Express.js, MongoDB, Redis, Socket.IO, Python, FastAPI, and Scikit-learn**.

The platform integrates a Python-based machine learning service with the Node.js backend to generate experimental trading signals and identify unusual price and volume patterns.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Application Screenshots](#application-screenshots)
- [System Architecture](#system-architecture)
- [Market Data and Real-Time Communication](#market-data-and-real-time-communication)
- [AI and Machine Learning](#ai-and-machine-learning)
- [Machine Learning Models](#machine-learning-models)
- [Technology Stack](#technology-stack)
- [API Reference](#api-reference)
- [WebSocket Events](#websocket-events)
- [Project Structure](#project-structure)
- [Environment Configuration](#environment-configuration)
- [Installation and Setup](#installation-and-setup)
- [Running the Application](#running-the-application)
- [Testing](#testing)
- [Limitations and Future Improvements](#limitations-and-future-improvements)
- [Author](#author)

---

## Overview

The AI-Powered Stock Market Platform is a full-stack application designed to simulate stock trading activities and provide users with a centralized environment for monitoring market information, managing portfolios, and exploring algorithmic trading strategies.

The application combines a React frontend, Node.js backend services, and a Python-based machine learning microservice.

The backend handles authentication, order management, portfolio operations, market information, and real-time communication. The Python microservice performs trading signal classification and anomaly detection using trained Scikit-learn models.

Redis is used for caching frequently requested data, while MongoDB provides persistent storage for application records.

### Core Capabilities

- Stock market information through Finnhub API.
- Portfolio and holdings management.
- Simulated buy and sell order operations.
- Trading strategy management.
- Real-time dashboard updates using Socket.IO.
- Machine learning-based trading signal prediction.
- Price and volume anomaly detection.
- FastAPI-based ML inference service.
- Redis caching for market data and ML results.
- Market news integration.
- Trading analytics and visualization.

### Demo Deployments

| Service | URL |
|---|---|
| Node.js Backend | [Open Backend Service](https://stockmarket-14.onrender.com) |
| Python ML Service | [Open ML Service](https://stockmarket-15.onrender.com) |
| ML API Documentation | [Open Swagger UI](https://stockmarket-15.onrender.com/docs) |
| GitHub Repository | [rohi5431/stockmarket](https://github.com/rohi5431/stockmarket) |

The links above identify the deployed backend and ML services; they are not a separate frontend application link.

---

## Key Features

### 1. Market Data Management

- Retrieve stock quotes using Finnhub API.
- Display stock prices and previous closing prices.
- Fetch market news.
- Cache stock quotes using Redis.
- Cache market news to reduce repeated external API requests.
- Display market information through the React interface.

### 2. Portfolio Management

- View stock holdings.
- Track quantities and average purchase prices.
- Retrieve market quotes for portfolio symbols.
- Display portfolio-related information.
- Track trading history and orders.
- Visualize portfolio information through dashboard charts.

### 3. Order Management

- Create simulated buy and sell orders.
- Record order details.
- Retrieve historical orders.
- Track order quantity, price, and profit/loss information.
- Persist order records using MongoDB and Mongoose.

### 4. Trading Strategy Management

- Retrieve available trading strategies.
- Create new strategies.
- Toggle strategy status.
- Retrieve market prices for supported strategy symbols.
- Broadcast strategy updates through Socket.IO.

### 5. Real-Time Dashboard

- Real-time dashboard updates using Socket.IO.
- Market update events.
- Portfolio history updates.
- Profit and loss history updates.
- Strategy update events.
- Live analytics and charts.

### 6. AI-Powered Trading Signals

- Logistic Regression-based binary classification.
- Buy and Sell signal generation.
- Confidence score calculation.
- FastAPI-based inference.
- Integration with the Node.js backend.

### 7. Anomaly Detection

- Isolation Forest-based anomaly detection.
- Identification of unusual price movements.
- Detection of abnormal trading volume patterns.
- Anomaly scoring.
- Integration with the trading insights endpoint.

---

## Application Screenshots

The following screenshots demonstrate the application's dashboard, trading signals, market information, news, and portfolio interfaces.

### 1. AI Trading Dashboard

<p align="center">
  <img src="./Frontend/public/Screenshot%202026-04-30%20181904.png" width="95%" alt="AI Trading Dashboard"/>
</p>

### 2. AI Trading Signals and Anomaly Detection

<p align="center">
  <img src="./Frontend/public/Screenshot%202026-04-30%20175959.png" width="95%" alt="Trading Signals and Anomaly Detection"/>
</p>

### 3. Market Overview

<p align="center">
  <img src="./Frontend/public/Market.png" width="95%" alt="Market Overview"/>
</p>

### 4. Latest Market News

<p align="center">
  <img src="./Frontend/public/News.png" width="95%" alt="Market News"/>
</p>

### 5. Portfolio Tracking

<p align="center">
  <img src="./Frontend/public/Portfolio.png" width="95%" alt="Portfolio Tracking and Analytics"/>
</p>

---

## System Architecture

The application follows a multi-service architecture that separates frontend interactions, backend business logic, market data retrieval, and machine learning inference.

### High-Level Architecture

```mermaid
flowchart TD
    USER[User]

    subgraph FRONTEND["Frontend Layer"]
        REACT[React and Vite]
        DASH[Trading Dashboard]
        PORT[Portfolio and Strategies]
        CHART[Analytics and Charts]
    end

    subgraph BACKEND["Node.js Backend"]
        API[Express REST API]
        AUTH[Authentication Service]
        MARKET[Market Data Service]
        ORDER[Order and Portfolio Service]
        CACHE[Redis Cache]
        SOCKET[Socket.IO Server]
        STRATEGY[Strategy Server]
    end

    subgraph EXTERNAL["External Market Data"]
        FINNHUB[Finnhub REST API]
    end

    subgraph ML["Python ML Service"]
        FASTAPI[FastAPI]
        LOGREG[Logistic Regression]
        ISO[Isolation Forest]
    end

    subgraph STORAGE["Persistence Layer"]
        MONGO[(MongoDB)]
        REDIS[(Redis)]
    end

    USER --> REACT
    REACT --> DASH
    REACT --> PORT
    REACT --> CHART

    REACT --> API
    REACT <--> SOCKET
    REACT <--> STRATEGY

    API --> AUTH
    API --> MARKET
    API --> ORDER

    MARKET --> FINNHUB
    MARKET <--> CACHE
    CACHE <--> REDIS

    ORDER --> MONGO
    AUTH --> MONGO

    API --> FASTAPI
    FASTAPI --> LOGREG
    FASTAPI --> ISO

    FASTAPI --> API
    API --> SOCKET
    STRATEGY --> SOCKET
    SOCKET --> REACT
```

### Architecture Components

| Component | Responsibility |
|---|---|
| React Frontend | User interface and trading dashboard |
| Express.js API | REST API request processing |
| Authentication Service | Registration and login |
| Market Data Service | Stock quotes and market news |
| Portfolio Service | Holdings and trading information |
| Order Service | Simulated order creation and retrieval |
| Strategy Service | Strategy management and updates |
| Redis | Caching and temporary data storage |
| Socket.IO | Real-time frontend communication |
| MongoDB | Persistent application records |
| FastAPI | Machine learning inference endpoints |
| Logistic Regression | Trading signal classification |
| Isolation Forest | Anomaly detection |

### Request Processing Workflow

1. The user interacts with the React dashboard.
2. The frontend sends requests to the appropriate Node.js service.
3. Express.js processes the request.
4. Market information is retrieved from Finnhub where required.
5. Redis is checked for cached responses.
6. The backend invokes the FastAPI service for ML insights.
7. The ML models generate trading signals and anomaly results.
8. The backend aggregates the prediction results.
9. Socket.IO broadcasts dashboard updates where configured.
10. The frontend displays the updated information.

---

## Market Data and Real-Time Communication

The application combines external market data retrieval with real-time dashboard communication.

### 1. Finnhub Market Data Integration

Finnhub REST APIs are used to retrieve:

- Stock quotes.
- Current prices.
- Previous closing prices.
- Market news.

The market service uses Redis caching to reduce repeated external API requests.

| Data | Cache Duration |
|---|---:|
| Stock quotes | 30 seconds |
| Market news | 5 minutes |

### 2. Socket.IO Communication

Socket.IO provides bidirectional communication between the frontend and backend.

The application uses separate backend services for market/portfolio dashboard updates and strategy updates.

**Realtime capabilities:**

- Market dashboard updates.
- Portfolio history updates.
- Profit and loss history updates.
- Strategy updates.
- Client reconnection handling.

### 3. Data Source Behavior

The current implementation has two different data flows:

- Finnhub REST integration retrieves stock quotes and market news.
- The current Socket.IO server periodically broadcasts simulated market, portfolio-history, and P&L updates.

The direct Finnhub WebSocket client in `Backend/src/server.js` is currently disabled. Consequently, periodic Socket.IO events should not be described as a direct live Finnhub WebSocket market feed.

---

## AI and Machine Learning

The platform integrates a Python-based machine learning microservice with the Node.js backend.

FastAPI exposes independent inference endpoints that allow the backend to request trading signals and anomaly detection results.

### ML Processing Architecture

```mermaid
flowchart TD
    A[User Requests AI Insights] --> B[Node.js Backend]
    B --> C[Redis Cache Check]

    C -->|Cache Hit| D[Return Cached Insights]

    C -->|Cache Miss| E[FastAPI ML Service]

    E --> F[Feature Processing]

    F --> G[Logistic Regression]
    F --> H[Isolation Forest]

    G --> I[Trading Signal]
    H --> J[Anomaly Result]

    I --> K[Combine Predictions]
    J --> K

    K --> L[Cache Results in Redis]
    L --> M[Return AI Insights]
```

### Model Input Features

Both models use the following input features:

| Feature | Description |
|---|---|
| `price_change` | Price movement feature |
| `moving_average` | Moving-average feature |
| `volume` | Trading volume feature |

### ML Inference Workflow

1. The frontend requests trading insights for a stock.
2. The Node.js backend receives the symbol and feature values.
3. The backend checks Redis for a cached ML result.
4. If no cached result exists, the backend calls FastAPI.
5. FastAPI prepares the model input features.
6. Logistic Regression generates a trading signal.
7. Isolation Forest evaluates potential anomalies.
8. FastAPI returns both model results.
9. The backend combines the outputs.
10. Redis caches the combined result for 60 seconds.
11. The frontend displays the trading insights.

---

## Machine Learning Models

The project uses two Scikit-learn models for different prediction tasks.

### 1. Trading Signal Prediction

**Algorithm:** Logistic Regression

| Attribute | Description |
|---|---|
| Model | Logistic Regression |
| Library | Scikit-learn |
| Learning Type | Supervised Learning |
| Problem Type | Binary Classification |
| Output | Buy or Sell |
| Confidence | Maximum predicted class probability |

The model generates a binary trading signal based on three input features:

- Price change.
- Moving average.
- Trading volume.

**Model Output Example:**

```json
{
  "signal": "Buy",
  "confidence": 0.87
}
```

The confidence value represents the model's predicted class probability, not a guarantee that the trading signal will be profitable.

### 2. Anomaly Detection

**Algorithm:** Isolation Forest

| Attribute | Description |
|---|---|
| Model | Isolation Forest |
| Library | Scikit-learn |
| Learning Type | Unsupervised Learning |
| Problem Type | Anomaly Detection |
| Output | Anomaly classification |
| Additional Output | Anomaly score |

Isolation Forest identifies observations that differ from the learned distribution of the input data.

**Detection examples:**

- Unusual price movements.
- Abnormal trading volume.
- Unusual combinations of input features.

**Model Output Example:**

```json
{
  "is_anomaly": true,
  "score": -0.18
}
```

Isolation Forest returns `-1` for anomalies and `1` for normal observations. The raw `score_samples` value is also returned; lower values indicate observations that are more anomalous relative to the fitted model.

### 3. Model Training

The repository includes a training script:

```text
ML_Service/train.py
```

The current training script generates a synthetic dataset of 1,000 samples using NumPy.

For Logistic Regression, the synthetic training labels follow this rule:

```python
price_change > 0 and volume > 5000
```

The Isolation Forest model is trained with a configured contamination value of `0.05`.

The trained models are serialized using Joblib:

```text
ML_Service/models/
├── logistic_model.pkl
└── isolation_forest.pkl
```

**Important:** These models are baseline demonstration models trained on synthetic data, not validated models trained on historical market datasets. Their predictions should be treated as experimental outputs, not investment recommendations.

---

## Technology Stack

### Backend

| Technology | Purpose |
|---|---|
| Node.js | Server-side runtime |
| Express.js | REST API framework |
| MongoDB | Persistent data storage |
| Mongoose | MongoDB object modeling |
| Redis | Caching |
| Socket.IO | Real-time communication |
| JWT | Authentication |
| bcrypt / bcryptjs | Password hashing |
| Axios | External API communication |

### Frontend

| Technology | Purpose |
|---|---|
| React.js | User interface |
| Vite | Development and build tooling |
| React Router | Client-side routing |
| Context API | Application state management |
| React Hooks | Component state and lifecycle |
| Axios | HTTP requests |
| Socket.io-client | Real-time updates |
| Chart.js | Data visualization |
| Recharts | Analytics charts |
| Tailwind CSS | UI styling |
| Material UI | Interface components |

### AI and Machine Learning

| Technology | Purpose |
|---|---|
| Python | ML service development |
| FastAPI | ML inference API |
| Scikit-learn | Machine learning algorithms |
| Logistic Regression | Trading signal classification |
| Isolation Forest | Anomaly detection |
| NumPy | Numerical computation |
| Pandas | Data handling |
| Joblib | Model serialization |

### External Services and Infrastructure

| Technology | Purpose |
|---|---|
| Finnhub API | Stock quotes and financial news |
| Docker | Containerization |
| Render | Backend and ML deployment |
| Git and GitHub | Version control |
| Postman | API testing |

---

## API Reference

The application exposes REST APIs through the Node.js backend and Python ML service.

### 1. Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate a user |

### 2. Portfolio and Trading APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/portfolio` | Retrieve portfolio holdings |
| GET | `/api/quote/:symbol` | Retrieve a stock quote |
| GET | `/api/trades` | Retrieve trading records |
| GET | `/api/order` | Retrieve orders |
| POST | `/api/order` | Create a simulated order |

### 3. Market APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/market/quote/:symbol` | Retrieve market quote |
| GET | `/api/market/news` | Retrieve market news |

### 4. Strategy APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/strategies` | Retrieve available strategies |
| POST | `/api/strategies` | Create a strategy |
| POST | `/api/strategies/toggle/:symbol` | Toggle strategy status |

### 5. AI Insights API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/ai/insights/:symbol` | Retrieve trading signals and anomaly insights |

### 6. Python ML Service APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | ML service status |
| POST | `/predict-signal` | Generate trading signal |
| POST | `/detect-anomaly` | Detect unusual market patterns |

---

## Example API Usage

### 1. Retrieve Portfolio Data

**Request**

```http
GET /api/portfolio
```

**Example Response**

```json
[
  {
    "symbol": "AAPL",
    "quantity": 10,
    "avgPrice": 150
  },
  {
    "symbol": "TSLA",
    "quantity": 5,
    "avgPrice": 700
  }
]
```

### 2. Retrieve Market Data

**Request**

```http
GET /api/market/quote/AAPL
```

**Example Response**

```json
{
  "c": 155.2,
  "pc": 154.4
}
```

Where:

- `c` represents the current price.
- `pc` represents the previous closing price.

### 3. Create a Trading Order

**Request**

```http
POST /api/order
Content-Type: application/json
```

**Example Request**

```json
{
  "symbol": "AAPL",
  "side": "BUY",
  "orderType": "MARKET",
  "qty": 5,
  "price": 156,
  "pnl": 0
}
```

**Example Response**

```json
{
  "message": "Order saved successfully",
  "order": {
    "symbol": "AAPL",
    "side": "BUY",
    "type": "MARKET",
    "qty": 5,
    "price": 156,
    "pnl": 0
  }
}
```

The request and response are illustrative; the exact response also contains database-generated fields.

### 4. User Authentication

**Request**

```http
POST /api/auth/login
Content-Type: application/json
```

**Example Request**

```json
{
  "email": "user@example.com",
  "password": "your_password"
}
```

**Example Response**

```json
{
  "token": "your_jwt_token",
  "user": {
    "id": "user_id",
    "name": "Example User",
    "email": "user@example.com"
  }
}
```

### 5. Retrieve AI Trading Insights

**Request**

```http
POST /api/ai/insights/AAPL
Content-Type: application/json
```

**Example Request**

```json
{
  "price_change": 2.5,
  "moving_average": 150.0,
  "volume": 7500
}
```

**Example Response**

```json
{
  "symbol": "AAPL",
  "signal": "Buy",
  "confidence": 0.87,
  "is_anomaly": false,
  "anomaly_score": -0.12
}
```

The numerical values above are illustrative.

---

## WebSocket Events

Socket.IO is used to deliver dashboard updates without relying on repeated frontend polling.

### Events from `server.js`

| Event | Description |
|---|---|
| `portfolioUpdate` | Broadcast portfolio history updates |
| `pnlUpdate` | Broadcast profit and loss history updates |
| `marketUpdate` | Broadcast market dashboard updates |

### Events from `str.js`

| Event | Description |
|---|---|
| `strategiesUpdate` | Broadcast strategy updates |

### Real-Time Communication Flow

```text
Backend Service
      |
      v
Socket.IO Server
      |
      v
Emit Event
      |
      v
WebSocket Connection
      |
      v
React Frontend
      |
      v
Update Dashboard
```

---

## Project Structure

The following structure reflects the main application directories in the repository.

```text
stockmarket/
│
├── Backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js
│   │   │   ├── redis.js
│   │   │   └── websocket.js
│   │   │
│   │   ├── controllers/
│   │   │   ├── aiController.js
│   │   │   └── marketController.js
│   │   │
│   │   ├── middleware/
│   │   │   └── authMiddleware.js
│   │   │
│   │   ├── models/
│   │   │   ├── History.js
│   │   │   ├── Market.js
│   │   │   ├── Order.js
│   │   │   ├── Portfolio.js
│   │   │   ├── Position.js
│   │   │   ├── Strategy.js
│   │   │   ├── Trade.js
│   │   │   └── User.js
│   │   │
│   │   ├── routes/
│   │   │   ├── aiRoutes.js
│   │   │   ├── authRoutes.js
│   │   │   ├── authStrategy.js
│   │   │   ├── marketRoutes.js
│   │   │   ├── orderRoutes.js
│   │   │   ├── portfolioRoutes.js
│   │   │   └── strategyRoutes.js
│   │   │
│   │   ├── services/
│   │   │   └── marketService.js
│   │   │
│   │   ├── store/
│   │   │   └── strategyStore.js
│   │   │
│   │   ├── server.js
│   │   └── str.js
│   │
│   ├── Dockerfile
│   ├── package.json
│   └── package-lock.json
│
├── Frontend/
│   ├── public/
│   │   ├── Market.png
│   │   ├── News.png
│   │   ├── Portfolio.png
│   │   ├── Screenshot 2026-04-30 175959.png
│   │   └── Screenshot 2026-04-30 181904.png
│   │
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── config/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── Landing.jsx
│   │   │   ├── Leaderboard.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Logout.jsx
│   │   │   ├── Market.jsx
│   │   │   ├── Mentors.jsx
│   │   │   ├── Portfolio.jsx
│   │   │   ├── Register.jsx
│   │   │   └── Strategies.jsx
│   │   │
│   │   ├── services/
│   │   │   ├── marketService.js
│   │   │   ├── socket.js
│   │   │   └── authService.js
│   │   │
│   │   ├── styles/
│   │   ├── utils/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── Dockerfile
│   ├── package.json
│   └── vite.config.js
│
├── ML_Service/
│   ├── models/
│   │   ├── isolation_forest.pkl
│   │   └── logistic_model.pkl
│   │
│   ├── main.py
│   ├── train.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── docker-compose.yml
└── README.md
```

---

## Environment Configuration

The application requires separate configuration for the backend and frontend.

### 1. Backend Environment Variables

Create a `.env` file inside the `Backend/` directory.

```env
# Backend ports
PORT1=5000
PORT2=7000

# MongoDB
MONGO_URI=mongodb://localhost:27017/stockmarket

# Redis
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your_secure_jwt_secret

# Market data
FINNHUB_API_KEY=your_finnhub_api_key

# Machine learning service
FASTAPI_URL=http://127.0.0.1:8000
```

### 2. Frontend Environment Variables

Create a `.env` file inside the `Frontend/` directory.

```env
VITE_API_URL=http://localhost:5000
VITE_STRATEGY_URL=http://localhost:7000
```

### 3. ML Service

The ML service loads its model files from:

```text
ML_Service/models/
```

The required model artifacts are generated by `train.py` and are included in the repository.

---

## Installation and Setup

### Prerequisites

Install the following tools and services:

- Node.js and npm.
- Python 3.10+.
- MongoDB.
- Redis.
- Finnhub API key.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/rohi5431/stockmarket.git

cd stockmarket
```

### 2. Start MongoDB and Redis

Ensure that MongoDB and Redis are running locally or provide cloud connection strings through the backend environment variables.

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Configure the `Backend/.env` file using the environment variables described above.

### 4. ML Service Setup

Open another terminal from the project root:

```bash
cd ML_Service
```

Create a Python virtual environment:

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

Install Python dependencies:

```bash
pip install -r requirements.txt
```

If the model files are missing, train and generate them:

```bash
python train.py
```

### 5. Frontend Setup

Open another terminal:

```bash
cd Frontend
```

Install dependencies:

```bash
npm install
```

Configure `Frontend/.env` with the backend and strategy service URLs.

---

## Running the Application

The application consists of three independently running parts.

### 1. Start Backend Services

From the `Backend/` directory:

```bash
npm run dev
```

The configured script starts:

| Service | Default Port |
|---|---:|
| Main Express API and Socket.IO | 5000 |
| Strategy and authentication service | 7000 |

### 2. Start ML Service

From the `ML_Service/` directory:

```bash
uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

The ML service will be available at:

```text
http://127.0.0.1:8000
```

FastAPI interactive documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Start Frontend

From the `Frontend/` directory:

```bash
npm run dev
```

Open the Vite development URL:

```text
http://localhost:5173
```

---

## Testing

The application can be tested using Postman or Thunder Client.

### Backend API Testing

Verify the following operations:

- User registration.
- User login.
- Portfolio retrieval.
- Market quote retrieval.
- Market news retrieval.
- Order creation.
- Order retrieval.
- Strategy creation.
- Strategy status updates.
- AI trading insights.

### ML Service Testing

Verify the following operations:

- FastAPI root endpoint.
- Logistic Regression prediction.
- Isolation Forest anomaly detection.
- Model loading.
- Handling of missing model artifacts.

### Real-Time Testing

Verify:

- Socket.IO client connection.
- `marketUpdate` event.
- `portfolioUpdate` event.
- `pnlUpdate` event.
- `strategiesUpdate` event.
- Client disconnection and reconnection.

---

## Limitations and Future Improvements

### Current Implementation Notes

- The trading models use synthetic training data rather than validated historical market datasets.
- The current periodic market and portfolio Socket.IO broadcasts include simulated data.
- Direct Finnhub WebSocket streaming is disabled in the current backend entrypoint.
- Historical chart data generated by the frontend currently includes simulated values.
- Some portfolio and strategy data are maintained in in-memory demo structures rather than fully persisted database records.

### Future Improvements

- [ ] Train trading models using historical market datasets.
- [ ] Add model evaluation using precision, recall, F1-score, and ROC-AUC.
- [ ] Implement time-series forecasting models.
- [ ] Integrate direct Finnhub WebSocket streaming.
- [ ] Add real historical price data and technical indicators.
- [ ] Improve portfolio persistence and transaction consistency.
- [ ] Add advanced risk management and position sizing.
- [ ] Introduce backtesting for trading strategies.
- [ ] Implement paper-trading performance analytics.
- [ ] Add automated model retraining.
- [ ] Implement more comprehensive authentication and API authorization.
- [ ] Add automated tests for backend APIs and ML inference.
- [ ] Improve Docker Compose configuration and deployment automation.
- [ ] Add centralized monitoring and structured logging.

---

## Important Disclaimer

This project is an educational stock market simulation and machine learning demonstration.

The trading signals and anomaly detection outputs are experimental. They are based on baseline models trained using synthetic data and have not been validated for real-world investment decisions.

The platform does not provide guaranteed trading returns or personalized investment recommendations. Do not use its experimental predictions as the sole basis for financial decisions.

---

## Author

**Rohit Kumar**

Computer Science and Engineering  
IIIT Nagpur

**Areas of Interest**

- Full-Stack Development
- Backend Engineering
- Applied AI and Machine Learning
- System Design
- Real-Time Applications
- Data-Driven Applications

**Connect with me:**

- GitHub: [rohi5431](https://github.com/rohi5431)
- LinkedIn: [Rohit Kumar](https://www.linkedin.com/in/rohit-kumar-3707382a2/)
- Email: [rohitk60316@gmail.com](mailto:rohitk60316@gmail.com)

---

<p align="center">
  <strong>AI-Powered Stock Market Platform</strong>
  <br/>
  Built to explore full-stack development, real-time systems, and machine learning integration.
</p>

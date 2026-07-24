# 🩺✈️ HealTrip: AI-Powered Global Medical Travel & Recovery Platform

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.0-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Node.js-20.x-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4.x-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

---

## 📌 Executive Summary & Vision

**HealTrip** is an all-in-one, AI-driven medical tourism platform designed to remove friction from cross-border healthcare navigation. Every year, millions of patients travel internationally for specialized medical treatments, complex surgeries, or affordable care. However, the ecosystem remains severely fragmented: patients must manually cross-examine hospital credentials, coordinate flight schedules with recovery timelines, source post-op accessible hotels near care centers, navigate medical visas, and calculate total costs across currencies.

HealTrip unifies **clinical AI extraction**, **intelligent hospital ranking**, **recovery-focused travel planning**, **holistic post-treatment wellness tracking**, and **dual international payments** into a seamless, trusted end-to-end portal.

---

## 🏗️ System Architecture & Workflow

HealTrip employs a modular, microservices-oriented architecture designed for scalability, low-latency AI inference, and deployment efficiency on cloud platforms.

### High-Level System Architecture

```mermaid
flowchart TB
    subgraph Client ["Frontend Layer (Vite + React)"]
        UI["React 18 SPA / Tailwind CSS"]
        Auth["Clerk & JWT Authentication"]
        State["React Context & State Store"]
    end

    subgraph API Gateway ["Node.js/Express Core Backend (Port 5000)"]
        Server["Express Server"]
        Routes["API Router (/api/*)"]
        Middleware["Auth & Validation Middlewares"]
        Proxy["Proxy ML Bridge (ports 8001-8005)"]
    end

    subgraph Payments ["Payment Microservice (Port 5001)"]
        PayServer["Express Payment Gateway"]
        Razorpay["Razorpay API (INR / India)"]
        Stripe["Stripe API (USD / Global)"]
    end

    subgraph MLEngine ["FastAPI Unified ML Engine (Port 8000 / Sub-Apps)"]
        UnifiedApp["FastAPI Master Runner (unified_app.py)"]
        HospitalML["/hospitals - Disease Extraction & Ranking"]
        HotelML["/hotels - Recovery Stay Filter"]
        FlightML["/flights - Medical Flight Suitability"]
        VisaML["/visa - Medical Visa Requirements"]
        MentalML["/mental - Post-Op Stress & Recovery Predictor"]
        YogaML["/yoga - Post-Treatment Physical Therapy"]
    end

    subgraph External ["External Services & Databases"]
        MongoDB[("MongoDB Atlas")]
        Groq["Groq Cloud LLM API"]
        OpenWeather["OpenWeather API"]
    end

    UI -->|HTTP / REST| Server
    UI -->|Direct SDK| Auth
    Server -->|Mongoose| MongoDB
    Server -->|JSON Payload| PayServer
    Server -->|Internal Proxy| Proxy
    Proxy -->|Local Forward| UnifiedApp
    Server -->|Groq Client| Groq
    Server -->|Weather API| OpenWeather
    PayServer --> Razorpay
    PayServer --> Stripe
    UnifiedApp --> HospitalML
    UnifiedApp --> HotelML
    UnifiedApp --> FlightML
    UnifiedApp --> VisaML
    UnifiedApp --> MentalML
    UnifiedApp --> YogaML
```

### End-to-End Patient Journey Sequence Flow

```mermaid
sequenceDiagram
    autonumber
    actor Patient as Patient / User
    participant FE as React Frontend (Vite)
    participant BE as Express Backend (Port 5000)
    participant ML as Unified ML Engine (Port 8000)
    participant DB as MongoDB Atlas
    participant Pay as Payment Service (Port 5001)

    Patient->>FE: Upload Medical Report (PDF) / Input Symptoms
    FE->>BE: POST /api/diagnosis/extract (FormData)
    BE->>ML: Forward to /hospitals/extract-disease
    ML-->>BE: Extracted Disease & Specialty Mapping
    BE->>ML: Query /hospitals/top-hospitals?disease=X
    ML-->>BE: Accredited Hospitals & Match Scores
    BE-->>FE: Return AI Diagnosis & Top Recommended Hospitals

    Patient->>FE: Select Hospital & Trigger Travel Planner
    FE->>BE: GET /api/planner/generate (Location, Dates, Budget)
    BE->>ML: Query /hotels/recommend & /flights/rank
    ML-->>BE: Recovery Hotels & Comfort-Ranked Flights
    BE-->>FE: Synthesized Recovery Itinerary (Visa + Weather + Flights + Hotel)

    Patient->>FE: Confirm Package & Proceed to Checkout
    FE->>BE: POST /api/payment/create-order
    BE->>Pay: Forward to Payment Microservice (Port 5001)
    Pay-->>BE: Razorpay / Stripe Order Details
    BE-->>FE: Return Payment Credentials
    Patient->>FE: Complete Payment (Razorpay / Stripe)
    FE->>BE: Verify Signature & Save Booking
    BE->>DB: Store Booking & Update Patient Dashboard
    BE-->>FE: Confirmation & Post-Op Recovery Plan (Yoga/Wellness)
```

---

## 💡 Key Features & Modules

### 1. 🏥 AI Disease Extraction & Hospital Ranking
- **Medical Report Parsing**: Upload PDF medical records or paste clinical notes. The extractor extracts primary disease conditions using NLP entity recognition.
- **Specialty Mapping**: Maps extracted diagnoses directly to specialized medical departments (e.g., Cardiology, Oncology, Orthopedics).
- **Multi-Factor Hospital Scoring Algorithm**: Ranks accredited hospitals using a weighted score factoring in accreditation, specialist expertise, patient satisfaction reviews, treatment cost efficiency, and success metrics.

### 2. ✈️ AI Smart Travel & Recovery Planner
- **Recovery-Centric Flight Analysis**: Ranks flights based on layover stress, total flight duration, cabin legroom, and airline medical assistance availability.
- **Hospital-Proximity Hotel Search**: Recommends accommodations filtered by distance to the chosen hospital, wheelchair/elevator accessibility, quiet environment scores, and post-op room amenities.
- **Medical Visa Intelligence**: Auto-determines visa requirements based on patient nationality and target medical destination, delivering customized document checklists.
- **Weather & Climate Context**: Integrates live weather forecasts for recovery destination planning.
- **Dynamic Day-by-Day Itineraries**: Synthesizes medical appointments, rest days, pre-op tests, and light recovery activities into a structured schedule.

### 3. 🤖 HealChat — AI Medical Companion
- **Real-time Patient Support**: Powered by Groq's low-latency LLM API.
- **Contextual Guidance**: Answers pre-travel preparation queries, packing lists for hospital stays, medical jargon explanations, and local travel advisories.

### 4. 🧘 Post-Treatment Holistic Wellness & Yoga Predictor
- **Procedure-Specific Physical Therapy**: Recommends safe, post-operative yoga postures and light mobility exercises categorized by procedure phase.
- **Mental Recovery Assessment**: Evaluates post-op stress and anxiety indices to suggest mindfulness practices and mental health resources.

### 5. 💳 Dual International Payment Engine
- **Seamless Checkout**: Microservice integrating **Razorpay** (for domestic INR payments) and **Stripe** (for international USD transactions).
- **Flexible Package Booking**: Allows partial deposit or full payment for treatment bundles, hotel reservations, and logistics services.

### 6. 🚨 Emergency SOS & Local Assistance
- **Instant Location-Based Emergency**: Immediate trigger for localized emergency contact lists, ambulance hotlines, and nearest embassy details.

---

## 🔬 Machine Learning & Algorithmic Foundations

HealTrip utilizes a blend of supervised machine learning, natural language processing, vector similarity scoring, and statistical regression to optimize recommendations.

### 1. Hospital Recommendation & Match Score
The hospital ranking model computes a normalized match score $S_{\text{hospital}} \in [0, 1]$:

$$S_{\text{hospital}} = w_1 \cdot R_{\text{accreditation}} + w_2 \cdot R_{\text{doctor}} + w_3 \cdot S_{\text{sentiment}} + w_4 \cdot (1 - C_{\text{normalized}})$$

Where:
- $R_{\text{accreditation}}$ is a normalized weight for Joint Commission International (JCI) or NABH accreditation.
- $R_{\text{doctor}}$ is the weighted average rating of attending specialists.
- $S_{\text{sentiment}} \in [0, 1]$ is derived from NLP sentiment analysis on patient reviews.
- $C_{\text{normalized}}$ is the relative cost percentile for the required treatment package.

### 2. Hotel Recovery & Amenity Matching (TF-IDF + Cosine Similarity)
To match patient preferences (e.g., *"quiet room with wheelchair ramp and room service"*):
1. **Feature Extraction**: TF-IDF (Term Frequency-Inverse Document Frequency) vectorization transforms hotel reviews and amenity descriptions into feature vector $\mathbf{v}_{\text{hotel}}$.
2. **User Query Vectorization**: User preferences are vectorized into query vector $\mathbf{v}_{\text{query}}$.
3. **Cosine Similarity**:

$$\text{Sim}(\mathbf{v}_{\text{query}}, \mathbf{v}_{\text{hotel}}) = \frac{\mathbf{v}_{\text{query}} \cdot \mathbf{v}_{\text{hotel}}}{\|\mathbf{v}_{\text{query}}\| \|\mathbf{v}_{\text{hotel}}\|}$$

### 3. Hotel Price Prediction (Random Forest Regressor)
Predicts expected nightly rates based on star rating ($R$), amenity density ($A$), and city location code ($L$):

$$\hat{P} = f_{\text{RandomForest}}(R, A, \text{Encode}(L))$$

### 4. Flight Medical Comfort Score
Ranks flight options by minimizing physical stress:

$$\text{Score}_{\text{flight}} = 100 - \left( \alpha \cdot \text{Layovers} + \beta \cdot \text{DurationHours} - \gamma \cdot \text{LegroomInches} - \delta \cdot I_{\text{medical\_assistance}} \right)$$

---

## 🌟 Novelty & Technical Innovations

1. **Integrated Healthcare-Travel Domain Coupling**: Existing travel apps ignore surgical recovery constraints, while medical portals ignore travel logistics. HealTrip bridges this gap by scoring travel choices explicitly on medical recovery safety.
2. **Memory-Optimized Unified FastAPI Microservice Architecture**:
   - Deploying 6 separate FastAPI services normally requires over 1GB RAM, exceeding free-tier cloud limits.
   - HealTrip introduces `backend/ml/unified_app.py`, which dynamically mounts all 6 sub-applications inside a single FastAPI instance.
   - **Lazy Model Loading**: Machine learning models and embeddings are loaded into memory on first request rather than at server startup, enabling instant boot times and operating under **512MB RAM**.
3. **Zero-Refactor Port Proxy Bridge (`proxy_ml.js`)**:
   - Allows legacy Node.js code targeting individual ports (`8001`, `8002`, `8003`, etc.) to communicate seamlessly with the consolidated engine (`port 8000`) without modifying existing route definitions.
4. **Dual Gateway Cross-Border Payment Microservice**: Decouples payment processing into a dedicated microservice, offering dynamic currency switching (INR/USD) and security isolation.

---

## ⚡ Performance & Resource Consolidation Benchmark

| Metric | Standalone Services (Legacy) | Unified Engine (HealTrip Architecture) | Improvement |
| :--- | :--- | :--- | :--- |
| **Active Python Processes** | 6 distinct processes | 1 master FastAPI instance | **83.3% reduction** |
| **Baseline Memory Usage (RAM)** | ~950 MB | ~180 MB (Lazy-loaded baseline) | **77.0% RAM savings** |
| **Cold Boot Time** | ~28 seconds | ~2.4 seconds | **91.4% faster startup** |
| **Deployability on Free Tier** | Failed (Exceeded 512MB limit) | Passed (Fits easily within limits) | **100% Cloud Compatible** |

---

## 🗄️ Database Schemas & Data Model

HealTrip utilizes **MongoDB Atlas** with **Mongoose ODM**. Below are the primary entities:

```mermaid
erDiagram
    USER ||--o{ BOOKING : places
    USER ||--o{ MEDICAL_RECORD : owns
    USER ||--o{ CHAT_HISTORY : interacts
    HOSPITAL ||--o{ TREATMENT_PACKAGE : offers
    BOOKING }|--|| HOSPITAL : references
    BOOKING }|--|| HOTEL : books
    BOOKING }|--|| FLIGHT : reserves

    USER {
        string _id PK
        string email
        string name
        string clerkId
        string role
        date createdAt
    }

    HOSPITAL {
        string _id PK
        string name
        string city
        string country
        float rating
        string accreditation
        array specialties
        array reviews
    }

    TREATMENT_PACKAGE {
        string _id PK
        string hospitalId FK
        string title
        string specialty
        float estimatedCostUSD
        float estimatedCostINR
        int recoveryDays
    }

    BOOKING {
        string _id PK
        string userId FK
        string hospitalId FK
        string packageId FK
        string paymentStatus
        string transactionId
        float totalAmount
        date appointmentDate
    }

    MEDICAL_RECORD {
        string _id PK
        string userId FK
        string extractedDisease
        string pdfUrl
        date uploadedAt
    }
```

---

## 🛠️ Technology Stack

| Domain | Technology / Library | Purpose |
| :--- | :--- | :--- |
| **Frontend** | React 18, Vite | SPA framework and ultra-fast build tool |
| **Styling & UI** | Tailwind CSS, Lucide React, Framer Motion | Premium responsive UI, modern design, glassmorphism |
| **Authentication** | Clerk Auth, JWT | User sign-in, sign-up, SSO, session security |
| **Core Backend** | Node.js, Express.js | REST API server, authentication, business logic |
| **Database** | MongoDB Atlas, Mongoose | NoSQL data store for users, packages, bookings, records |
| **Machine Learning** | Python 3.10+, FastAPI, PyTorch, Scikit-learn, Pandas, NumPy, Spacy, PDFPlumber | Disease extraction, recommendation scoring, FastAPI endpoints |
| **LLM & AI** | Groq API (Llama 3 / Mixtral models) | Conversational AI companion (`HealChat`) |
| **Payments** | Stripe Node SDK, Razorpay Node SDK | Global and domestic payment processing |
| **DevOps & Container** | Docker, Docker Compose, Render, Vercel | Containerization and cloud hosting |

---

## 📁 Repository Directory Structure

```files
HealTrip/
├── Dockerfile                        # Multi-stage Docker build for Backend + ML
├── render-start.sh                   # Startup script launching Unified ML, Proxy, & Express Backend
├── start_ml_services.py              # Local development orchestrator for starting all 6 ML services
├── deployment_guide.md               # Step-by-step production deployment guide
├── backend/
│   ├── package.json                  # Express backend dependencies
│   ├── src/
│   │   ├── server.js                 # Entry point for main Node.js server (Port 5000)
│   │   ├── config/                   # Database configuration (MongoDB Atlas)
│   │   ├── controllers/              # Business logic for auth, diagnosis, booking, payment
│   │   ├── middlewares/              # Auth verification & error handlers
│   │   ├── models/                   # Mongoose schemas (User, Hospital, Hotel, Flight, Booking)
│   │   ├── routes/                   # Express routes (/api/auth, /api/hospitals, etc.)
│   │   ├── services/                 # External service integrations (Groq, Weather, ML Bridge)
│   │   └── utils/                    # Helper functions & loggers
│   └── ml/                           # Machine Learning Microservices Directory
│       ├── unified_app.py            # Master FastAPI runner consolidating sub-apps (Port 8000)
│       ├── proxy_ml.js               # Node.js proxy routing ports 8001-8005 -> 8000
│       ├── requirements.txt          # Python dependencies for ML modules
│       ├── hospitals/                # Disease Extraction & Hospital Ranker
│       ├── hotels/                   # Recovery Hotel Filter & Distance Ranker
│       ├── flights/                  # Medical Flight Comfort & Layover Ranker
│       ├── visa/                     # Medical Visa Requirement Engine
│       ├── ml-mental/                # Post-Op Mental Health & Stress Assessment
│       └── ml-yoga/                  # Post-Operative Yoga & Wellness Recommender
├── frontend/
│   ├── package.json                  # React + Vite dependencies
│   ├── tailwind.config.js            # Tailwind styling tokens & theme
│   ├── src/
│   │   ├── App.js                    # Router setup & main application layout
│   │   ├── index.js                  # DOM Mount & Provider Wrappers
│   │   ├── pages/                    # Core view components
│   │   │   ├── Landing.jsx           # Main homepage with hero & interactive features
│   │   │   ├── Login.jsx             # User authentication - Sign In
│   │   │   ├── Signup.jsx            # User authentication - Register
│   │   │   ├── Dashboard.jsx         # Patient portal dashboard
│   │   │   ├── Hospitals.jsx         # AI Hospital search & filtering
│   │   │   ├── PackageDetails.jsx    # Detailed hospital treatment package view
│   │   │   ├── TravelPlanner.jsx     # All-in-one AI travel, flight, hotel, visa planner
│   │   │   ├── DiagnosisResult.jsx   # Symptom analysis & medical report diagnosis output
│   │   │   ├── MedicalForm.jsx       # Interactive symptom intake form
│   │   │   ├── HealChat.jsx          # AI Medical companion chatbot interface
│   │   │   ├── YogaWellness.jsx      # Post-treatment wellness & physical therapy
│   │   │   ├── EmergencySOS.jsx      # Instant emergency contact trigger page
│   │   │   ├── Payment.jsx           # Razorpay / Stripe checkout screen
│   │   │   └── Profile.jsx           # User profile & saved medical records
│   │   └── components/               # Shared reusable UI widgets (Navbar, Footer, Cards)
└── payment-service/                  # Microservice dedicated to Payment Gateway API Calls
    ├── package.json                  # Payment microservice dependencies
    └── src/
        ├── server.js                 # Express payment server (Port 5001)
        ├── razorpay/                 # Razorpay order generation & signature verification
        └── stripe/                   # Stripe payment intent creation & webhook handlers
```

---

## ⚡ API Endpoints Summary

### 🔌 Main Backend (`http://localhost:5000/api`)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/auth/register` | Create a new user account |
| `POST` | `/api/auth/login` | User login and JWT token issuance |
| `GET` | `/api/hospitals` | Search and filter medical centers |
| `POST` | `/api/diagnosis/extract` | Send report PDF/text to ML extractor |
| `POST` | `/api/buddy/chat` | Send prompt to Groq AI companion |
| `POST` | `/api/payment/create-order` | Delegate order creation to payment microservice |

### 🤖 Unified ML Engine (`http://localhost:8000`)

| Prefix | Endpoint | Method | Description |
| :--- | :--- | :--- | :--- |
| `/hospitals` | `/extract-disease` | `POST` | Extracts disease entities from text or uploaded PDF |
| `/hospitals` | `/top-hospitals` | `GET` | Ranks top hospitals based on disease/specialty |
| `/hotels` | `/recommend` | `POST` | Returns recovery-friendly hotels near a target hospital |
| `/flights` | `/rank` | `POST` | Ranks flight options by medical comfort score |
| `/visa` | `/requirements` | `POST` | Computes medical visa checklist by country pair |
| `/mental` | `/assess` | `POST` | Calculates post-op stress and anxiety index |
| `/yoga` | `/recommend-poses` | `POST` | Returns safe physical recovery exercises |

---

## 🔒 Security, Privacy & Compliance

- **Data Transport Security**: All communications rely on HTTPS/TLS 1.3 encryption.
- **Medical Report Sanitization**: Sensitive Personally Identifiable Information (PII) is stripped prior to sending extracted clinical tokens to NLP recommendation models.
- **Payment PCI-DSS Isolation**: Credit card details and bank credentials never touch HealTrip servers; all billing operations are processed securely via Stripe Elements or Razorpay Checkout modal SDKs.
- **Authentication & RBAC**: JWT access tokens are validated on every protected backend route.

---

## 🚀 Getting Started & Local Setup

### Prerequisites
- **Node.js**: `v18.x` or `v20.x` installed
- **Python**: `v3.10` or higher installed with `pip`
- **MongoDB**: Local instance or MongoDB Atlas connection URI
- **Git**: Installed on system

---

### Step 1: Clone Repository

```bash
git clone https://github.com/Naman-1508/HealTrip.git
cd HealTrip
```

---

### Step 2: Environment Setup

Create `.env` files in `backend/`, `frontend/`, and `payment-service/`:

#### `backend/.env`
```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/healtrip?retryWrites=true&w=majority
JWT_SECRET=your_jwt_secret_key_here
GROQ_API_KEY=gsk_your_groq_api_key
WEATHER_API_KEY=your_openweather_api_key
PAYMENT_SERVICE_URL=http://localhost:5001
ML_ENGINE_URL=http://localhost:8000
```

#### `frontend/.env`
```env
VITE_API_URL=http://localhost:5000
VITE_CLERK_PUBLISHABLE_KEY=pk_test_your_clerk_key
```

#### `payment-service/.env`
```env
PORT=5001
RAZORPAY_KEY_ID=rzp_test_your_id
RAZORPAY_KEY_SECRET=your_razorpay_secret
STRIPE_SECRET_KEY=sk_test_your_stripe_secret
STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_public
```

---

### Step 3: Install Dependencies

```bash
# 1. Install Backend Dependencies
cd backend
npm install

# 2. Install ML Dependencies
cd ml
pip install -r requirements.txt
cd ../..

# 3. Install Payment Microservice Dependencies
cd payment-service
npm install
cd ..

# 4. Install Frontend Dependencies
cd frontend
npm install
cd ..
```

---

### Step 4: Run Services Locally

You can launch all 6 ML services automatically using the Python runner:

```bash
# Terminal 1: ML Services Launcher
python start_ml_services.py

# Terminal 2: Payment Microservice
cd payment-service
npm start

# Terminal 3: Core Node.js Backend
cd backend
npm run dev

# Terminal 4: Frontend Development Server
cd frontend
npm run dev
```

Open your browser at `http://localhost:5173` to explore **HealTrip**!

---

## 🐳 Docker & Production Deployment Guide

HealTrip provides a unified containerization workflow for hosting the backend and ML services under memory-constrained platforms like **Render**.

### Option 1: Docker Local Run

```bash
docker build -t healtrip-backend .
docker run -p 5000:5000 --env-file backend/.env healtrip-backend
```

### Option 2: Deploy Backend & ML to Render
1. Connect your repository to **Render.com**.
2. Select **New Web Service** -> Runtime **Docker**.
3. Set environment variables (`MONGODB_URI`, `GROQ_API_KEY`, `RAZORPAY_KEY_ID`, `STRIPE_SECRET_KEY`, etc.).
4. Deploy! Render will build via `Dockerfile` and execute `render-start.sh` seamlessly.

### Option 3: Deploy Frontend to Vercel
1. Import repository on **Vercel.com**.
2. Set Root Directory to `frontend`.
3. Set Environment Variable `VITE_API_URL` to your Render backend URL (e.g., `https://healtrip-backend.onrender.com`).
4. Click **Deploy**.

---

## ❓ Frequently Asked Questions (FAQ) & Troubleshooting

<details>
<summary><b>1. Why does the ML Engine fail to load models on startup?</b></summary>
HealTrip uses <i>Lazy Loading</i> to conserve memory. Models are loaded into memory on the first request to the specific endpoint rather than during initial app startup. Make sure your Python dependencies in <code>backend/ml/requirements.txt</code> are installed correctly.
</details>

<details>
<summary><b>2. How does the Proxy Bridge handle legacy port routing?</b></summary>
The script <code>backend/ml/proxy_ml.js</code> creates small proxy servers listening on ports 8001 through 8005. When Express makes a request to <code>http://localhost:8001/top-hospitals</code>, the proxy rewrites and forwards the request to <code>http://localhost:8000/hospitals/top-hospitals</code>.
</details>

<details>
<summary><b>3. How do I switch between Razorpay and Stripe payments?</b></summary>
The frontend automatically detects the patient's selected currency/location. Transactions in Indian Rupees (INR) route to Razorpay, while USD and global currencies route to Stripe.
</details>

---

## 🔮 Future Roadmap

- 🛌 **Real-Time Hospital Bed & ICU Slot API Integration**
- 🎙️ **Multilingual Voice Assistance for Pre-Op Consultation**
- 🔒 **Blockchain-Verified Electronic Health Record (EHR) Passport**
- 🚑 **Air Ambulance Emergency Booking Integration**

---

## 📄 License & Attribution

This project is licensed under the **MIT License** - see the `LICENSE` file for details.

Developed with ❤️ for seamless global healthcare travel.

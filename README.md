# ⌚ TIMELESS — Haute Horlogerie Luxury Watch Storefront 🏛️

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6.0-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-38B2AC?logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.21-000000?logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![JWT](https://img.shields.io/badge/JWT-Protected-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

An enterprise-grade, full-stack luxury timepiece storefront and private collector salon crafted for the haute horlogerie industry. Converted from high-fidelity Google Stitch UI designs into a modular React single-page application with a resilient Node.js / Express / MongoDB REST backend.

---

## 🌐 Live Links & Project URLs 🔗

| 🌍 Service | ☁️ Platform | 🔗 URL |
|---|---|---|
| 🖥️ **Live Frontend Website** | ▲ Vercel | https://timeless-luxury-watches-chi.vercel.app |
| ⚙️ **Live Backend API** | 🟣 Render | https://timeless-luxury-watches.onrender.com |
| 💚 **Backend Health Check** | 🟣 Render | https://timeless-luxury-watches.onrender.com/api/health |
| 💻 **Source Code Repository** | 🐙 GitHub | https://github.com/navdeepkashyap908-max/timeless-luxury-watches |

> [!NOTE]
> 😴 The backend runs on Render's free plan, so if nobody visits it for 15 minutes, it goes to sleep. The first click after that takes about **30–60 seconds** to wake up — after that it works fast! ⚡

---

## 🏛️ Project Overview

**TIMELESS** embodies the heritage, prestige, and mechanical artistry of Swiss haute horlogerie. It delivers an exclusive digital salon experience for ultra-high-net-worth collectors, offering bespoke timepiece configuration, institutional escrow checkout with armored transit, instant pre-owned liquidation appraisals, and personalized concierge task management.

---

## ✨ Key Features

### 🌟 High Horology Frontend (React 19 + Vite + Tailwind CSS)
* **Flagship Showcase & Curated Vault**: Interactive catalog of 34 master calibres (Flying Tourbillons, Perpetual Calendars, Minute Repeaters, 18K Rose Gold, and 950 Platinum).
* **Calibre Technical Inspection**: Detailed watch view with real-time specs: frequency (VPH), power reserve, jewels, water resistance, and case geometry.
* **Bespoke Configurator**: Real-time strap allocation (alligator cognac, vulcanized rubber, solid gold bracelet) and dial selection with dynamic pricing in INR (₹).
* **Institutional Escrow Custody (`TL-ESCROW-XXXXXX`)**: Tier-1 private banking escrow checkout with insured armored vehicle doorstep handover across India (Mumbai, New Delhi, Bengaluru, Hyderabad).
* **Acquisition Salon & Trade-In Appraisal (`TL-VAL-XXXXXX`)**: 3-step liquidation appraisal calculator generating real-time Geneva secondary market valuation ranges and dispatching appraisals directly to salon directors.
* **Salon Viewing Reservation**: Private champagne viewing booking at flagship salons in Mumbai BKC, New Delhi, Zurich, and Geneva.
* **Private Bag & Wishlist Synchronization**: Local storage and backend-synced wishlist and shopping bag with drawer views.
* **Collector Authentication & Demo Access**: Modal sign-in with 1-Click Connoisseur Demo Login (`collector@timeless.ch`).

### ⚙️ REST API Backend (Node.js + Express.js + Mongoose)
* **JWT Authentication & Authorization**: Stateless token verification with salted password hashing using `bcryptjs` (10 rounds).
* **Concierge & Collector Tasks CRUD (`/api/tasks`)**: Complete REST API allowing collectors to create, retrieve, update status (`pending`, `in_progress`, `completed`), and archive horological requests.
* **Master Timepiece Catalog API (`/api/watches`)**: Dynamic querying with full-text search, category filters, and sorting.
* **Institutional Escrow Orders API (`/api/orders`)**: Secure order placement generating custody reference IDs.
* **Pre-Owned Valuations API (`/api/valuations`)**: Appraisal dossier submission with automated concierge task assignment.
* **Zero-Config Database Resiliency**: Automatic fallback to an embedded in-memory MongoDB instance if no local MongoDB service is running, ensuring the platform works immediately out of the box.

---

## 🏗️ Architecture & Directory Structure

```
timeless-luxury-watches/
├── frontend/                                # React 19 + Vite Single Page Application
│   ├── src/
│   │   ├── components/
│   │   │   ├── common/                      # Header, Footer, BottomNav, MenuDrawer, SearchModal, AuthModal, TasksModal
│   │   │   ├── product/                     # WatchCard, BespokeConfigurator, EscrowModal, SalonViewingModal
│   │   │   ├── home/                        # HeroSection, FeaturedTimepieces, BrandStory, Testimonials
│   │   │   ├── catalog/                     # CatalogFilterBar, CatalogGrid, MetricBar
│   │   │   └── bag/                         # BagDrawer
│   │   ├── context/
│   │   │   ├── StoreContext.jsx             # Global state & backend synchronization
│   │   │   └── useStore.js                  # Custom context consumer hook
│   │   ├── services/
│   │   │   └── api.js                       # Unified REST API client (Auth, Tasks, Watches, Orders, Valuations)
│   │   ├── pages/                           # HomePage, CatalogPage, ProductDetailPage, SellWatchPage, BagPage, WishlistPage
│   │   └── data/                            # Offline high-res watch data & master technical specs
│   ├── package.json
│   ├── tailwind.config.js
│   └── vite.config.js
│
├── backend/                                 # Node.js + Express.js REST API
│   ├── src/
│   │   ├── config/
│   │   │   └── db.js                        # Resilient Mongoose connection manager with in-memory fallback
│   │   ├── middleware/
│   │   │   ├── auth.js                      # JWT protect, optionalAuth, authorize
│   │   │   ├── validate.js                  # Request validation for auth & tasks
│   │   │   └── errorHandler.js              # Centralized error handler
│   │   ├── models/
│   │   │   ├── User.js                      # Collector profile schema (bcrypt hashing)
│   │   │   ├── Task.js                      # Concierge & collector tasks schema
│   │   │   ├── Watch.js                     # Curated Vault timepieces schema
│   │   │   ├── Order.js                     # Escrow custody orders schema
│   │   │   └── Valuation.js                 # Pre-owned liquidation dossier schema
│   │   ├── routes/
│   │   │   ├── authRoutes.js                # /api/auth (register, login, me, profile, wishlist)
│   │   │   ├── taskRoutes.js                # /api/tasks (full REST CRUD)
│   │   │   ├── watchRoutes.js               # /api/watches (catalog query, search, filters)
│   │   │   ├── orderRoutes.js               # /api/orders (escrow custody registration)
│   │   │   └── valuationRoutes.js           # /api/valuations (liquidation appraisals)
│   │   ├── seed.js                          # Database seeder (11 timepieces, demo user, tasks)
│   │   └── server.js                        # Express server entry point & CORS configuration
│   ├── tests/
│   │   ├── api.test.js                      # 13 automated unit API tests
│   │   └── e2e-integration.js               # 14 end-to-end integration tests
│   ├── .env.example                         # Environment variable template
│   └── package.json
│
├── stitch_timeless_luxury_watch_storefront/ # Original Google Stitch design references & HTML layouts
├── .gitignore                               # Protects .env, node_modules, and build outputs
└── README.md                                # Root documentation
```

---

## 📡 REST API Endpoints

### Authentication & Profile (`/api/auth`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/auth/register` | Public | Register new collector (`name`, `email`, `password`, `phone`, `city`) |
| `POST` | `/api/auth/login` | Public | Sign in (`email`, `password`) $\rightarrow$ returns JWT token & user |
| `GET` | `/api/auth/me` | Protected (JWT) | Get currently authenticated collector profile |
| `PUT` | `/api/auth/profile` | Protected (JWT) | Update collector contact and delivery preferences |
| `POST` | `/api/auth/wishlist/toggle` | Protected (JWT) | Add/remove timepiece ID from user wishlist |

### Concierge & Collector Tasks CRUD (`/api/tasks`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/tasks` | Protected (JWT) | **Create** new concierge/collector service request |
| `GET` | `/api/tasks` | Protected (JWT) | **Retrieve** all tasks for user (supports `?status=`, `?category=`, `?priority=`) |
| `GET` | `/api/tasks/:id` | Protected (JWT) | **Retrieve** a single task by ID |
| `PUT` | `/api/tasks/:id` | Protected (JWT) | **Update** task status (`pending` $\rightarrow$ `in_progress` $\rightarrow$ `completed`) or details |
| `DELETE` | `/api/tasks/:id` | Protected (JWT) | **Archive / Delete** task with ownership authorization check |

### Watches Catalog (`/api/watches`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `GET` | `/api/watches` | Public | Query master catalog (search `?search=tourbillon`, category `?category=rose-gold`, sort) |
| `GET` | `/api/watches/:id` | Public | Retrieve single timepiece by ID or slug |

### Escrow Custody Orders (`/api/orders`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/orders` | Optional Auth | Initialize ICICI Private Banking escrow order (`TL-ESCROW-XXXXXX`) |
| `GET` | `/api/orders` | Protected (JWT) | List collector's escrow custody orders |

### Pre-Owned Valuations & Trade-Ins (`/api/valuations`)
| Method | Endpoint | Access | Description |
|---|---|---|---|
| `POST` | `/api/valuations` | Optional Auth | Submit secondary market trade-in appraisal dossier (`TL-VAL-XXXXXX`) |
| `GET` | `/api/valuations` | Protected (JWT) | List collector's submitted appraisal dossiers |

---

## 🚀 Quick Start Guide (Run on Your Computer) 💻

### 📋 What You Need First
* 🟢 **Node.js** (v18 or higher, v22 recommended)
* 📦 **npm** (comes with Node.js)

### 1️⃣ Download the Project (Clone) 📥
```bash
git clone https://github.com/navdeepkashyap908-max/timeless-luxury-watches.git
cd timeless-luxury-watches
```

### 2️⃣ Set Up Secret Settings (`.env`) 🔐
Go into the `backend/` folder and copy the example settings file:
```bash
cd backend
cp .env.example .env
```
Default local settings:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=
JWT_SECRET=timeless_haute_horlogerie_dev_secret_jwt_2026
JWT_EXPIRE=30d
CLIENT_URL=http://localhost:3000
```
> [!TIP]
> 💡 If you leave `MONGODB_URI` empty on your own computer, the backend automatically starts a **built-in practice database** (`mongodb-memory-server`), so you can run the project right away without installing MongoDB! 🎉

### 3️⃣ Start the Backend Server ⚙️
```bash
cd backend
npm install
npm run dev
```
✅ Your backend API will run at `http://127.0.0.1:5000`.

### 4️⃣ Start the Frontend Website 🎨
Open a **second terminal** window and run:
```bash
cd frontend
npm install
npm run dev
```
✅ Your website will open at `http://127.0.0.1:3000`. 🎉

---

## 🛠️ How This Website Was Created & Deployed (Simple Steps) 🗺️

Here is the simple story of how we built this full-stack website and put it live on the internet:

### 🎨 Step 1: Built the Website Design (`frontend/`)
* 🖼️ Turned the luxury watch store designs (`stitch_timeless_luxury_watch_storefront/`) into real interactive pages using **React 19, Vite, and Tailwind CSS**.
* 🔌 Connected the website to the backend using one clean helper file: `frontend/src/services/api.js`. It reads `VITE_API_BASE_URL` when live online, and uses `http://127.0.0.1:5000/api` on your computer.

### ⚙️ Step 2: Built the Backend Server (`backend/`)
* 🧠 Created a separate **Node.js + Express.js** backend in the `backend/` folder to handle logins, watches, shopping orders, trade-in appraisals, and concierge tasks.
* 🔐 Added **JWT login tokens** and `bcryptjs` password hashing so user passwords are never saved as plain text.
* 🌱 Added a starter data script (`backend/src/seed.js`) so the store already has luxury watches and a demo collector account ready to test.

### 🗄️ Step 3: Connected the Database (MongoDB Atlas) ☁️
* 🛠️ Set up `backend/src/config/db.js` to connect to **MongoDB Atlas** (cloud database) using `MONGODB_URI` when live (`NODE_ENV=production`).
* 💻 When running locally on your computer, if MongoDB isn't installed, it safely uses an in-memory database—and skips it in production so Render builds cleanly without errors.

### 🐙 Step 4: Saved Code Safely to GitHub
* 🙈 Created a `.gitignore` file so private `.env` passwords, `node_modules/`, and build files (`frontend/dist/`) are **never** uploaded to GitHub.
* 🚀 Pushed the clean project to GitHub: https://github.com/navdeepkashyap908-max/timeless-luxury-watches

### 🟣 Step 5: Put the Backend Live on Render
1. 🌐 Created a **Web Service** on [Render](https://render.com) linked to our GitHub repo.
2. ⚙️ Entered these exact Render settings:
   * 📁 **Root Directory**: `backend`
   * 🔨 **Build Command**: `npm install`
   * ▶️ **Start Command**: `npm start`
3. 🔑 Added the secret environment variables inside Render's dashboard:
   * `MONGODB_URI` — MongoDB Atlas cloud database link (with Network Access set to allow `0.0.0.0/0`)
   * `JWT_SECRET` — A strong random secret key for logins
   * `JWT_EXPIRE` — `7d`
   * `NODE_ENV` — `production`
   * `CLIENT_URL` — `https://timeless-luxury-watches-chi.vercel.app`
4. ✅ Checked https://timeless-luxury-watches.onrender.com/api/health and confirmed `"database": "connected"`! 💚

### ▲ Step 6: Put the Frontend Live on Vercel & Connected Both 🔗
1. 🌍 Imported the GitHub repo into [Vercel](https://vercel.com) with **Root Directory** set to `frontend`.
2. 🔗 Added the backend URL in Vercel's Environment Variables:
   * `VITE_API_BASE_URL` = `https://timeless-luxury-watches.onrender.com/api`
3. 🚀 Published the live site at: https://timeless-luxury-watches-chi.vercel.app
4. 🛡️ Updated **CORS** security in `backend/src/server.js` so the Render backend allows requests from our Vercel website (`https://timeless-luxury-watches-chi.vercel.app`). ✅

---

## 🧪 Testing

The platform includes comprehensive automated test suites:

```bash
# Run unit API test suite (13 passing tests)
cd backend
npm test

# Run full end-to-end integration test suite (14 passing tests)
node tests/e2e-integration.js
```

### Test Coverage Highlights:
* ✅ Server health check and CORS verification
* ✅ Bcrypt password hashing and JWT authentication
* ✅ Full Task CRUD operations (Create, Read List, Read Single, Update Status, Delete) with ownership checks
* ✅ Calibre catalog queries with search and category filtering
* ✅ Escrow custody order generation (`TL-ESCROW-XXXXXX`)
* ✅ Secondary market appraisal dossier generation (`TL-VAL-XXXXXX`)
* ✅ Private wishlist synchronization

---

## 👤 Demonstration Account Credentials

For instant evaluation, you can log in using the pre-seeded collector account or click the **"Connoisseur 1-Click Demo Login"** button in the sign-in modal:

* **Email**: `collector@timeless.ch`
* **Password**: `Password123!`
* **Tier**: `Geneva VIP Connoisseur`

---

## 🔒 Security & Privacy

* Sensitive configuration files (`.env`) and heavy dependencies (`node_modules/`) are strictly excluded via `.gitignore`.
* Passwords are never stored in plain text (hashed using `bcryptjs` with 10 salt rounds).
* JWT tokens are passed via Bearer authorization headers and validated on protected endpoints.
* Task management APIs enforce strict user ownership checks.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

*Manufacture de Haute Horlogerie • Geneva Seal Standard • Every Second Tells a Story*

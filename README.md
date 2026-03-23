# 📡 Terminal-Crypto: High-Precision Asset Tracker
**Advanced Web-Integrated Systems Project**

An engineering-focused cryptocurrency monitoring system utilizing a **React-Vite-Firebase** stack. Optimized for low-latency data fetching and high-fidelity visualization of market trends.

---

## 🏗️ System Architecture

* **Frontend:** React.js (Functional Components + Hooks)
* **State Management:** Context API (CryptoContext)
* **API Layer:** Asynchronous Axios instances interfacing with CoinGecko V3
* **Backend-as-a-Service:** Firebase Authentication & Cloud Firestore (NoSQL)
* **Real-time Stream:** Firebase `onSnapshot` for live Watchlist synchronization



## 🛠️ Technical Specifications

* **Vite Implementation:** Migrated from CRA to Vite for 80% faster hot-reload performance.
* **Responsive Design:** Implemented Material-UI Breakpoints for cross-device compatibility.
* **Data Consistency:** Standardized 24h/30d/1y data sampling via Chart.js integration.

## 📊 Performance Optimization
- **Memoization:** Utilized React Hooks to prevent unnecessary re-renders during high-frequency API updates.
- **Async Handling:** Implemented Error Boundaries and Optional Chaining to manage API rate-limiting (429 errors).

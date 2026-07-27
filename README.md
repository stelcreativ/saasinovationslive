# 🔗 SyncPipeline: SaaS Pipeline Connection Service

SyncPipeline is a high-throughput data automation pipeline service that bridges external data pipelines directly into CRM ecosystems. Built for modern businesses, it features instant visual metrics, reactive pricing tiers, fluid promotional marquees, and a zero-middleware HubSpot pipeline interface.

## 🚀 Core Features & Technical Implementation

* **📈 Core Infrastructure Metrics:** High-fidelity dashboard arrays that render real-time pipeline bandwidth, latency data, failure rates, and delivery success ratios.
* **💳 Dynamic Billing Engine:** A sleek pricing selector utilizing structural billing math to instantly toggle views between monthly and annual plans (applying automatically calculated discounts).
* **🎪 Fluid Testimonial Loop:** Infinite marquee sliders engineered with `framer-motion`, leveraging hardware-accelerated transforms (`x: ["0%", "-50%"]`) for seamless multi-item infinite loops.
* **📬 Direct HubSpot Integration:** A robust, built-in asynchronous client connection form hooked directly into the official HubSpot CRM API via optimized `axios` network requests.

---

## 🛠️ Architecture & Tech Stack

* **Frontend Engine:** React.js + Vite (optimized single-page build lifecycle)
* **Animation Matrix:** `framer-motion` (for layout transitions and infinite marquee math)
* **HTTP Client:** `axios` (configured with strict timeout layers and request retry patterns)
* **Styling Layer:** Tailwind CSS (utility-first flexbox/grid layout system)

---

## 🔒 Production Security Note (Crucial)

To protect your system architecture, **never expose your private HubSpot API Bearer Token in your client-side source code.** 

Because this project is built on standard React/Vite, compiling code embeds raw keys into the bundle, exposing them to browsers via the Inspect tool. Ensure all production HubSpot requests are piped through an isolated backend proxy or serverless function layer where the token stays protected in environment variables.

---

## 🏃‍♂️ Quick Start (Local Development)

### 📋 Prerequisites
* [Node.js](https://nodejs.org) (v18.0.0 or higher recommended)
* A valid **HubSpot Private App Access Token**

### 🔧 Installation Steps

1. **Clone the system repository:**
   ```bash
   git clone https://github.com
   cd sync-pipeline-saas
   ```

2. **Configure your environment architecture:**
   Create a `.env` file in the root directory:
   ```text
   # For local backend/proxy connection configuration
   VITE_API_PROXY_URL=http://localhost:8000
   HUBSPOT_ACCESS_TOKEN=your_private_hubspot_token_here
   ```

3. **Install the dependencies:**
   ```bash
   npm install
   ```

4. **Launch the development environment:**
   ```bash
   npm run dev
   ```
   *The system will boot instantly at `http://localhost:5173`.*

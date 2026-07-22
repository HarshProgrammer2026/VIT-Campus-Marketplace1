# Campus Cart - Campus Peer-to-Peer Marketplace

A real-time student marketplace application built for university campuses. Buy and sell textbooks, bicycles, calculators, and electronics directly with fellow students without middleman commissions.

Designed with a checked notebook & corkboard aesthetic using React, Vite, Tailwind CSS, and Firebase Firestore.

---

## Features

- **Live Real-time Feed**: Real-time Firestore document updates via `onSnapshot` synced across all open tabs.
- **Client-Side Image Compression**: Photos selected in the sell form are automatically compressed to base64 Data URLs client-side.
- **Search & Category Filters**: Live filtering by item name and interactive category chips (Books, Cycles, Electronics, Other).
- **Persistent Favourites**: Save items to a "My favourites" tab backed by `localStorage`.
- **Direct Student Messaging**: Direct contact modal with preset quick prompts for fast pickup negotiation.
- **Native Share & Clipboard**: Paper-plane Share button on every card with native mobile share sheet (`navigator.share`) and desktop clipboard fallback.
- **Open Graph Metadata**: Social unfurl support for WhatsApp, Instagram, and Twitter sharing.

---

## Local Setup Instructions

1. **Clone & Install Dependencies**
   ```bash
   git clone <repository-url>
   cd campus-cart
   npm install
   ```

2. **Configure Environment Variables**
   Create a `.env` file in the root directory based on `.env.example`:
   ```env
   VITE_FIREBASE_API_KEY="your-api-key"
   VITE_FIREBASE_AUTH_DOMAIN="your-app.firebaseapp.com"
   VITE_FIREBASE_PROJECT_ID="your-project-id"
   VITE_FIREBASE_STORAGE_BUCKET="your-app.firebasestorage.app"
   VITE_FIREBASE_MESSAGING_SENDER_ID="1234567890"
   VITE_FIREBASE_APP_ID="1:1234567890:web:abcdef"
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000` in your browser.

---

## Deployment Steps (Vercel)

Deploying **Campus Cart** to Vercel takes less than 2 minutes:

### 1. Push to GitHub
Push your code repository to your GitHub account:
```bash
git add .
git commit -m "Prepare Campus Cart for Vercel deployment"
git push origin main
```

### 2. Import into Vercel
1. Log in to your [Vercel Dashboard](https://vercel.com).
2. Click **Add New…** → **Project**.
3. Select your `campus-cart` GitHub repository.

### 3. Configure Project Settings
- **Framework Preset**: Select `Vite`.
- **Root Directory**: `./`
- **Build Command**: `npm run build` (or `vite build`)
- **Output Directory**: `dist`

### 4. Add Environment Variables
Under **Environment Variables**, add the following keys from your Firebase Console:

| Key | Example Value |
| --- | --- |
| `VITE_FIREBASE_API_KEY` | `AIzaSyBW80pypieG...` |
| `VITE_FIREBASE_AUTH_DOMAIN` | `vit-campus-marketplace-76ac3.firebaseapp.com` |
| `VITE_FIREBASE_PROJECT_ID` | `vit-campus-marketplace-76ac3` |
| `VITE_FIREBASE_STORAGE_BUCKET` | `vit-campus-marketplace-76ac3.firebasestorage.app` |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | `1011156133273` |
| `VITE_FIREBASE_APP_ID` | `1:1011156133273:web:a3ead7448f9fb34de81f08` |

### 5. Deploy!
Click **Deploy**. Vercel will compile the bundle and assign a production URL (e.g., `https://campus-cart.vercel.app`).

---

## Tech Stack

- **Frontend Framework**: React 18 with TypeScript & Vite
- **Styling**: Tailwind CSS with custom graph-paper grid pattern
- **Icons**: Lucide React
- **Database & Real-time**: Firebase Firestore

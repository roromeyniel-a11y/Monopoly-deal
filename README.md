# 🎴 Monopoly Deal — Multiplayer Online

A complete browser-based multiplayer Monopoly Deal card game built with React + Firebase.

## Features

- ✅ Full 110-card deck (all official cards)
- ✅ 2–5 players via shared room code
- ✅ Real-time sync via Firestore listeners
- ✅ All action cards: Rent, Double Rent, Birthday, Debt Collector, Sly Deal, Forced Deal, Deal Breaker, Just Say No, House, Hotel
- ✅ Just Say No counter-chain logic
- ✅ Complete set detection (auto)
- ✅ Win detection (3 complete sets)
- ✅ Discard to 7 at end of turn
- ✅ Anonymous Firebase Auth (no account needed)
- ✅ Reconnect on browser refresh
- ✅ Mobile responsive

---

## 🚀 Quick Start (Local Dev)

### 1. Clone / Download the project

```bash
cd monopoly-deal
npm install
```

### 2. Create a Firebase project

1. Go to https://console.firebase.google.com
2. Click **Add project** → name it (e.g. `monopoly-deal`)
3. Disable Google Analytics (optional) → Create project

### 3. Enable Firestore

1. In Firebase Console → **Build → Firestore Database**
2. Click **Create database**
3. Choose **Start in test mode** (you'll add rules later)
4. Pick a region (e.g. `us-central1`) → Enable

### 4. Enable Anonymous Auth

1. In Firebase Console → **Build → Authentication**
2. Click **Get started**
3. Under Sign-in providers → **Anonymous** → Enable → Save

### 5. Get your Firebase config

1. In Firebase Console → Project Settings (gear icon ⚙️)
2. Scroll to **Your apps** → click Web icon `</>`
3. Register app (name it anything)
4. Copy the `firebaseConfig` object

### 6. Paste config into the project

Open `src/firebase/config.js` and replace the placeholder values:

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
};
```

### 7. Run locally

```bash
npm run dev
```

Open http://localhost:5173 in your browser (or share your local network IP with friends on the same WiFi).

---

## 🌐 Deploy for Free (Firebase Hosting)

### 1. Install Firebase CLI

```bash
npm install -g firebase-tools
```

### 2. Login

```bash
firebase login
```

### 3. Update .firebaserc

Open `.firebaserc` and replace `YOUR_FIREBASE_PROJECT_ID` with your actual project ID (from Firebase Console URL or Project Settings).

```json
{
  "projects": {
    "default": "your-project-id"
  }
}
```

### 4. Build the app

```bash
npm run build
```

### 5. Deploy Firestore rules + hosting

```bash
firebase deploy
```

That's it! Firebase will give you a URL like:
```
https://your-project-id.web.app
```

Share this URL with friends to play online from anywhere!

---

## 📤 Invite Friends Online

1. Deploy the app (steps above)
2. Open the URL in your browser
3. Enter a nickname → **Create Room**
4. Copy the 6-character room code
5. Send the URL + room code to friends
6. Friends open the URL → **Join Room** → paste the code
7. Host clicks **Start Game** when everyone is in

---

## 🃏 How to Play

### Turn structure
1. **Draw 2 cards** from the deck
2. **Play up to 3 actions**:
   - Place property card on your board (1 action)
   - Add money to your bank (1 action)
   - Play an action card (1 action)
3. **End turn** — if you have more than 7 cards, discard the excess

### Win condition
Collect **3 complete property sets** to win instantly!

### Complete sets required
| Color | Properties needed |
|-------|-----------------|
| Brown | 2 |
| Light Blue | 3 |
| Pink | 3 |
| Orange | 3 |
| Red | 3 |
| Yellow | 3 |
| Green | 3 |
| Dark Blue | 2 |
| Railroad | 4 |
| Utility | 2 |

### Action cards
- **Rent** — Collect rent from all players for a color you own
- **Wild Rent** — Collect rent from all players (any color)
- **Double Rent** — Doubles the next rent card you play (play before rent)
- **Birthday** — All players pay you $2M
- **Debt Collector** — One player pays you $5M
- **Sly Deal** — Steal 1 property from an incomplete set
- **Forced Deal** — Swap one of your properties with any opponent's
- **Deal Breaker** — Steal an entire complete set!
- **Just Say No** — Cancel any action targeting you
- **House** — Add to a complete set (+$3M rent bonus)
- **Hotel** — Add to a set with a house (+$4M rent bonus)

### Payment rules
- Pay from **bank first** (recommended) or properties
- **No change given** — overpayment is accepted
- If you can't pay the full amount, pay everything you have

---

## 🏗️ Project Structure

```
monopoly-deal/
├── src/
│   ├── firebase/
│   │   ├── config.js          # Firebase init + auth
│   │   └── gameService.js     # All Firestore operations
│   ├── data/
│   │   └── cards.js           # All 110 card definitions
│   ├── utils/
│   │   └── gameLogic.js       # Game rules helpers
│   ├── hooks/
│   │   └── useGame.js         # Main React state hook
│   ├── components/
│   │   ├── lobby/
│   │   │   ├── Lobby.jsx      # Create/Join screen
│   │   │   └── WaitingRoom.jsx
│   │   └── game/
│   │       ├── GameBoard.jsx  # Main game UI
│   │       ├── Card.jsx       # Card renderer
│   │       ├── PropertyArea.jsx
│   │       ├── OpponentPanel.jsx
│   │       ├── ActionModal.jsx    # Pending action handler
│   │       ├── PlayCardModal.jsx  # Card targeting
│   │       ├── PlaceWildModal.jsx
│   │       ├── DiscardModal.jsx
│   │       └── WinScreen.jsx
│   ├── styles/
│   │   └── main.css
│   ├── App.jsx
│   └── main.jsx
├── firestore.rules
├── firebase.json
├── .firebaserc
├── index.html
├── vite.config.js
└── package.json
```

---

## 🔒 Firebase Security Rules

The included `firestore.rules` ensures:
- Only the host can start the game
- Players can only modify their own data
- No one can act out of turn
- Room creation requires authentication

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite 5 |
| Database | Firebase Firestore |
| Auth | Firebase Anonymous Auth |
| Hosting | Firebase Hosting (free tier) |
| Real-time | Firestore onSnapshot listeners |

Firebase free tier (Spark plan) limits:
- 1 GB storage
- 50K reads/day, 20K writes/day
- 10 GB hosting/month

More than enough for personal/friend use!

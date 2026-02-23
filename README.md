# 🎓 JMU Canvas Connect

A premium, information-rich dashboard for James Madison University students. This application centralizes campus life essentials including real-time transit, dining balances, academic tracking, and study room booking.

## ✨ Features

- **📊 High-Fidelity Dashboard**: Dynamic widgets for Canvas, Outlook, LinkedIn, Handshake, and more.
- **🚌 Real-Time Transit**: Deep-integrated bus tracking with route cards and arrival predictions.
- **🍽️ Dining Hub**: Monitor meal plan balances, daily budgets, and campus dining hours.
- **📚 Academic Insight**: Smart Canvas integration showing upcoming assignments and priority tasks.
- **🏫 Study Room Booking**: A complete system to find and reserve study spaces across campus.
- **💪 UREC Dashboard**: Facility status, class schedules, and recreational events.
- **🅿️ Parking Tracker**: Live lot availability and occupancy metrics.

## 🛠️ Tech Stack

- **Framework**: React 18 + TypeScript
- **Tooling**: Vite (Development Server), Lucide Icons
- **State Management**: React Context
- **Deployment**: Optimized for Vercel

## Project Structure

```
campus-hub/
├── public/
├── src/
│   ├── components/        # Reusable UI components
│   │   ├── Layout.tsx     # App shell (Navbar + Outlet + Footer)
│   │   ├── Navbar.tsx     # Responsive navigation bar
│   │   └── Navbar.css
│   ├── contexts/          # React contexts
│   │   └── AuthContext.tsx # Authentication state (stub)
│   ├── pages/             # Route-level page components
│   │   ├── Home.tsx       # Landing page with hero + feature cards
│   │   ├── Dashboard.tsx  # Student dashboard with widgets
│   │   └── Settings.tsx   # User preferences
│   ├── services/          # API layer
│   │   └── api.ts         # Axios instance with interceptors
│   ├── types/             # TypeScript interfaces
│   │   └── index.ts       # User, NavItem, AuthState
│   ├── App.tsx            # Root component with routing
│   └── index.css          # Global styles & design tokens
└── README.md
```

## Color Scheme

- **JMU Purple** `#450084`
- **JMU Gold** `#FFD700`

## 🚀 Getting Started

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Routes

| Path | Page |
|------|------|
| `/` | Home |
| `/dashboard` | Dashboard |
| `/settings` | Settings |
| `/bus` | Bus Tracker (coming soon) |
| `/dining` | Dining (coming soon) |
| `/canvas` | Canvas (coming soon) |
| `/parking` | Parking (coming soon) |

## Authentication

The `AuthContext` provides a stub `login` / `logout` interface ready to be connected to a real backend. Import `useAuth()` in any component to access the current user state.

## 📄 License

MIT

# 💧 Jal Rakshak

> **An intelligent water-management and environmental awareness platform designed to help users understand, analyze, and make better decisions about water resources.**

[![React](https://img.shields.io/badge/React-18-61DAFB?logo=react\&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript\&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite\&logoColor=white)](https://vitejs.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss\&logoColor=white)](https://tailwindcss.com/)
[![Express](https://img.shields.io/badge/Express-5-000000?logo=express\&logoColor=white)](https://expressjs.com/)
[![React Query](https://img.shields.io/badge/React_Query-5-FF4154?logo=reactquery\&logoColor=white)](https://tanstack.com/query)

---

## 🌊 Overview

**Jal Rakshak** is a modern web application focused on water awareness, environmental analysis, and accessible information around water resources.

The platform provides an interactive interface where users can explore water-related information through dedicated **analysis, weather, structural, and informational modules**.

The application is built as a full-stack TypeScript project with a React frontend, reusable UI components, client-side routing, authentication, API communication, data visualization, and a server layer.

---

## 🎯 Problem

Water management requires users to understand multiple factors such as:

* 🌦️ Weather conditions
* 💧 Water availability
* 📊 Environmental data
* 🏗️ Water-related infrastructure
* 📈 Data trends and analysis
* 🌍 Sustainable water usage

However, this information is often fragmented and difficult to understand.

**Jal Rakshak aims to bring these concepts together into a single, accessible digital platform.**

---

## ✨ Key Features

### 📊 Analysis Dashboard

Provides an interactive analysis interface for exploring water-related information and data.

The application includes dedicated analysis routes and reusable visualization components for presenting information in a more understandable format.

### 🌦️ Weather Module

A dedicated weather section allows the application to present weather-related information relevant to water awareness and analysis.

### 🏗️ Water Structure Information

The platform contains a dedicated **Structure** section for presenting information about water-related structures and infrastructure.

### 🔐 Authentication

The application includes an authentication flow with:

* Login page
* Authentication context
* Protected routes
* User session state
* Route-level access control

### 🌍 Multilingual Support

The application includes an internationalization layer through a dedicated language provider, allowing the interface to support multiple languages.

### 🎨 Modern UI

The frontend uses a component-based design system with:

* Responsive layouts
* Dark/light theme support
* Reusable UI components
* Toast notifications
* Tooltips
* Interactive elements
* Smooth animations

### 📈 Data Visualization

The project uses **Recharts** to create interactive data visualizations and dashboards.

### 🧩 Modular Architecture

The application is organized into reusable:

* Components
* Pages
* Hooks
* Libraries
* Authentication modules
* Shared utilities

---

# 🏗️ Architecture

```text
                         ┌─────────────────────┐
                         │       User          │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   React Frontend    │
                         │   + TypeScript      │
                         └──────────┬──────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    │               │               │
                    ▼               ▼               ▼
              Authentication    React Router    React Query
                    │               │               │
                    │               │               ▼
                    │               │          API Requests
                    │               │               │
                    └───────────────┼───────────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │   Express Server    │
                         │    / API Layer      │
                         └──────────┬──────────┘
                                    │
                                    ▼
                         ┌─────────────────────┐
                         │ External / Shared   │
                         │ Data & Services     │
                         └─────────────────────┘
```

The current application is structured around React Router routes for the main application, analysis, weather, structure, about, FAQ, and login flows.

---

# 🧠 Application Flow

```text
User
 │
 ▼
Landing Page
 │
 ├──────────────► Analysis
 │
 ├──────────────► Weather
 │
 ├──────────────► Water Structures
 │
 ├──────────────► About
 │
 └──────────────► FAQs

Authentication
 │
 ▼
Login
 │
 ▼
Protected Application Features
```

---

# 🛠️ Tech Stack

## Frontend

| Technology        | Purpose                              |
| ----------------- | ------------------------------------ |
| **React 18**      | UI development                       |
| **TypeScript**    | Type-safe application development    |
| **Vite**          | Development server and build tooling |
| **React Router**  | Client-side routing                  |
| **Tailwind CSS**  | Styling                              |
| **Radix UI**      | Accessible UI primitives             |
| **Lucide React**  | Icons                                |
| **Framer Motion** | Animations                           |
| **Three.js**      | 3D/interactive graphics              |
| **Recharts**      | Data visualization                   |

## State & Data

| Technology               | Purpose                              |
| ------------------------ | ------------------------------------ |
| **TanStack React Query** | Server-state and API data management |
| **React Hook Form**      | Form management                      |
| **Zod**                  | Schema validation                    |
| **Axios**                | HTTP requests                        |

## Backend

| Technology          | Purpose                       |
| ------------------- | ----------------------------- |
| **Node.js**         | Server runtime                |
| **Express 5**       | Backend/API framework         |
| **Serverless HTTP** | Serverless deployment support |
| **dotenv**          | Environment configuration     |

These dependencies and build scripts are defined in the repository's `package.json`.

---

# 📁 Project Structure

```text
JAL-RAKSHAK/
│
├── public/
│
├── src/
│   ├── components/
│   │   └── UI components
│   │
│   ├── hooks/
│   │   └── Custom React hooks
│   │
│   ├── lib/
│   │   └── Shared utilities
│   │
│   ├── pages/
│   │   ├── Index
│   │   ├── Analysis
│   │   ├── Weather
│   │   ├── Structure
│   │   ├── About
│   │   ├── FAQs
│   │   └── NotFound
│   │
│   ├── App.tsx
│   ├── AuthContext.tsx
│   ├── LoginPage.tsx
│   ├── ProtectedRoute.tsx
│   ├── i18n.tsx
│   └── global.css
│
├── server/
│   └── Backend/server logic
│
├── shared/
│   └── Shared application logic
│
├── netlify/
│   └── Serverless functions
│
├── package.json
├── vite.config.ts
├── vite.config.server.ts
├── tailwind.config.ts
├── tsconfig.json
└── README.md
```

The repository currently separates the frontend into `components`, `hooks`, `lib`, and `pages`, with authentication and routing handled from the `src` layer.

---

# 🚀 Getting Started

## Prerequisites

Make sure you have installed:

* **Node.js**
* **npm** or **pnpm**
* Git

---

## 1. Clone the Repository

```bash
git clone https://github.com/HV476/JAL-RAKSHAK.git
```

```bash
cd JAL-RAKSHAK
```

---

## 2. Install Dependencies

Using npm:

```bash
npm install
```

Or using pnpm:

```bash
pnpm install
```

The repository specifies **pnpm 10** as its package manager.

---

## 3. Configure Environment Variables

Create a `.env` file in the project root:

```env
# Add required API keys and environment variables here
```

> Do not commit API keys, credentials, tokens, or other secrets to GitHub.

---

## 4. Start Development Server

```bash
npm run dev
```

or:

```bash
pnpm dev
```

The project uses Vite for local development.

---

# 🏭 Production Build

Build the frontend:

```bash
npm run build:client
```

Build the server:

```bash
npm run build:server
```

Or build the complete application:

```bash
npm run build
```

Start the production server:

```bash
npm start
```

The available scripts include development, client/server builds, production start, testing, formatting, and TypeScript type checking.

---

# 🧪 Testing

Run the test suite with:

```bash
npm test
```

The project uses **Vitest** for testing.

For TypeScript validation:

```bash
npm run typecheck
```

For formatting:

```bash
npm run format.fix
```

---

# 🔐 Authentication Architecture

Authentication is implemented through a dedicated `AuthContext` and `ProtectedRoute`.

```text
                User
                  │
                  ▼
             Login Page
                  │
                  ▼
            Auth Context
                  │
          ┌───────┴───────┐
          │               │
      Authenticated    Unauthenticated
          │               │
          ▼               ▼
   Protected Routes    Login Page
```

The main application initializes `AuthProvider` around the router, while the login and protected-route components manage access to authenticated sections.

---

# 🌍 Internationalization

Jal Rakshak includes an internationalization layer through `LanguageProvider`.

This architecture makes it possible to:

* Add additional languages
* Translate navigation
* Translate application content
* Improve accessibility for different user groups

The language provider is initialized at the application root.

---

# 🎨 UI Architecture

The application follows a reusable component architecture rather than placing all UI logic directly inside pages.

```text
Pages
  │
  ▼
Reusable Components
  │
  ├── Navigation
  ├── Cards
  ├── Forms
  ├── Charts
  ├── Dialogs
  ├── Tooltips
  └── Notifications
```

This makes the frontend easier to maintain and extend.

---

# 📊 Data Visualization

Data visualization is an important part of Jal Rakshak.

The project includes **Recharts**, allowing the application to represent complex information using visual components such as:

* Charts
* Graphs
* Data trends
* Analytical dashboards

This helps transform raw environmental information into something easier for users to understand.

---

# ☁️ Deployment

The repository includes Netlify configuration and serverless functions, making the project suitable for deployment using modern web-hosting infrastructure.

Potential deployment architecture:

```text
                    GitHub
                       │
                       ▼
                CI / Deployment
                       │
                       ▼
              ┌─────────────────┐
              │     Netlify     │
              └────────┬────────┘
                       │
          ┌────────────┴────────────┐
          ▼                         ▼
     React Frontend          Serverless Functions
                                      │
                                      ▼
                                External APIs
```

---

# 🔮 Future Improvements

The platform can be extended into a more comprehensive water intelligence system.

### 🤖 AI & Machine Learning

* Water-quality prediction
* Water-demand forecasting
* Anomaly detection
* Flood-risk prediction
* Drought prediction
* AI-powered recommendations

### 📡 Real-Time Monitoring

* IoT sensor integration
* Real-time water-level monitoring
* Water-quality sensors
* Reservoir monitoring
* Automated alerts

### 📊 Advanced Analytics

* Historical trend analysis
* Regional comparisons
* Predictive dashboards
* Geographic visualization
* Environmental risk scoring

### 🌐 Accessibility

* More Indian languages
* Voice-based interaction
* Text-to-speech
* Mobile-first experience
* Low-bandwidth support

---

# 🌱 Vision

Jal Rakshak aims to evolve from an informational platform into a broader **digital water-intelligence ecosystem**.

The long-term vision is to combine:

```text
             Data
               │
               ▼
        ┌─────────────┐
        │ Jal Rakshak │
        └──────┬──────┘
               │
       ┌───────┼────────┐
       ▼       ▼        ▼
    Weather  Analysis   IoT
       │       │        │
       └───────┼────────┘
               ▼
          AI / ML Layer
               │
               ▼
       Intelligent Insights
               │
               ▼
       Better Water Decisions
```

The goal is to make water-related information **more accessible, understandable, and actionable**.

---

# 🤝 Contributing

Contributions are welcome.

### 1. Fork the repository

### 2. Create a feature branch

```bash
git checkout -b feature/your-feature
```

### 3. Make your changes

### 4. Run checks

```bash
npm run typecheck
npm test
```

### 5. Commit

```bash
git commit -m "Add: your feature"
```

### 6. Push

```bash
git push origin feature/your-feature
```

### 7. Open a Pull Request

---

# 📜 License

Add the project's license information here.

If this project is intended to be open source, consider adding an appropriate `LICENSE` file to the repository.

---

# 👨‍💻 Author

**HV476**

GitHub:
https://github.com/HV476

---

# ⭐ Support

If you find **Jal Rakshak** useful or interesting:

* ⭐ Star the repository
* 🐛 Report bugs
* 💡 Suggest improvements
* 🤝 Contribute
* 📢 Share the project

---

## 🔗 Repository

**Jal Rakshak:**
https://github.com/HV476/JAL-RAKSHAK

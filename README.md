# CurrencyConTV - Real-Time Currency Converter

CurrencyConTV is a modern, real-time currency conversion web application built with **React**, **Vite**, and **Tailwind CSS**. It fetches live exchange rates from a public API, allowing users to seamlessly convert amounts between global currencies.

---

## 🚀 Features

- **Live Exchange Rates**: Dynamically fetches real-time rates via the [Fawaz Ahmed's Currency API](https://github.com/fawazahmed0/currency-api).
- **Interactive UI**: Clean, responsive layout designed with glassmorphism effects and modern styling.
- **Custom React Hooks**: Encapsulated API fetching logic using a custom `useCurrencyInfo` hook.
- **Bidirectional Swapping**: Instantly swap the source ("From") and target ("To") currencies and their values.
- **Reusable Components**: Built with modular components like the custom `InputBox`.

---

## 🛠️ Tech Stack

- **Framework**: React 19
- **Build Tool / Dev Server**: Vite 8
- **Styling**: Tailwind CSS 4
- **API Source**: Currency API (JSDelivr CDN)

---

## 📁 Directory Structure

```text
currencycontv/
├── public/                 # Static assets
├── src/
│   ├── assets/             # Images, icons, and illustrations
│   ├── components/         # Reusable React components
│   │   ├── InputBox.jsx    # Input control for currency and amount
│   │   └── index.jsx       # Component exports index
│   ├── hooks/              # Custom React hooks
│   │   └── CurrencyInfo.jsx # Hook to fetch live currency rates
│   ├── App.css             # Main styling configurations
│   ├── App.jsx             # Main application layout and state logic
│   ├── index.css           # Global Tailwind utility directives
│   └── main.jsx            # Application entry point
├── package.json            # Scripts and project dependencies
├── vite.config.js          # Vite configurations
└── README.md               # Project documentation
```

---

## ⚙️ Installation & Setup

Follow these steps to run the project locally on your machine.

### 📋 Prerequisites

Make sure you have [Node.js](https://nodejs.org/) installed (v18.x or higher recommended).

### 🔧 Getting Started

1. **Navigate to the Project Directory**:
   ```bash
   cd currencycontv
   ```

2. **Install Dependencies**:
   Install all package dependencies listed in `package.json`:
   ```bash
   npm install
   ```

3. **Start the Development Server**:
   Launch the Vite development server:
   ```bash
   npm run dev
   ```

4. **Open the Application**:
   Once the development server starts, it will display the local URL. Open your browser and go to:
   ```text
   http://localhost:5173 (or the port specified in terminal)
   ```

---

## 📜 Available Scripts

In the project directory, you can run:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Runs the app in the development mode with Hot Module Replacement (HMR). |
| `npm run build` | Builds the app for production to the `dist` folder. |
| `npm run preview` | Locally previews the production build. |
| `npm run lint` | Runs ESLint to analyze static code and catch issues. |

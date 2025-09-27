# React

A modern React-based project utilizing the latest frontend technologies and tools for building responsive web applications.

## 🚀 Features

- **React 18** - React version with improved rendering and concurrent features
- **Vite** - Lightning-fast build tool and development server
- **Redux Toolkit** - State management with simplified Redux setup
- **TailwindCSS** - Utility-first CSS framework with extensive customization
- **React Router v6** - Declarative routing for React applications
- **Data Visualization** - Integrated D3.js and Recharts for powerful data visualization
- **Form Management** - React Hook Form for efficient form handling
- **Animation** - Framer Motion for smooth UI animations
- **Express Backend** - Dedicated API server with Groq-powered AI responses
- **Testing** - Jest and React Testing Library setup

## 📋 Prerequisites

- Node.js (v18.x or higher)
- npm or yarn

## 🛠️ Installation

1. Install dependencies:
   ```bash
   npm install
   # or
   yarn install
   ```
   
2. Start the development server:
   ```bash
   npm start
   # or
   yarn start
   ```

### Backend API (Express + Groq)

1. Install backend dependencies:
  ```powershell
  cd "server"
  npm install
  ```
2. Copy the environment template and add your Groq key:
  ```powershell
  Copy-Item .env.example .env
  ```
3. Launch the API server:
  ```powershell
  npm run dev
  ```
4. The API is available at `http://localhost:5000/api`. Update the frontend to point to this base URL (for example, via `VITE_API_BASE_URL`).

## 📁 Project Structure

```
Samadhan_New_Project/
├── public/                  # Static assets for the frontend
├── src/                     # React application source
│   ├── components/
│   ├── pages/
│   ├── styles/
│   ├── App.jsx
│   ├── Routes.jsx
│   └── index.jsx
├── server/                  # Express API service (Groq integration)
│   ├── src/
│   │   ├── data/           # In-memory data sources
│   │   ├── middleware/     # Shared middleware
│   │   ├── routes/         # Modular API routes
│   │   ├── services/       # Groq SDK wrapper
│   │   ├── app.js
│   │   └── index.js
│   ├── package.json
│   ├── README.md
│   └── .env.example
├── package.json             # Frontend dependencies and scripts
├── tailwind.config.js
├── vite.config.mjs
└── README.md
```

## 🧩 Adding Routes

To add new routes to the application, update the `Routes.jsx` file:

```jsx
import { useRoutes } from "react-router-dom";
import HomePage from "pages/HomePage";
import AboutPage from "pages/AboutPage";

const ProjectRoutes = () => {
  let element = useRoutes([
    { path: "/", element: <HomePage /> },
    { path: "/about", element: <AboutPage /> },
    // Add more routes as needed
  ]);

  return element;
};
```

## 🎨 Styling

This project uses Tailwind CSS for styling. The configuration includes:

- Forms plugin for form styling
- Typography plugin for text styling
- Aspect ratio plugin for responsive elements
- Container queries for component-specific responsive design
- Fluid typography for responsive text
- Animation utilities

## 📱 Responsive Design

The app is built with responsive design using Tailwind CSS breakpoints.


## 📦 Deployment

Build the application for production:

```bash
npm run build
```

## 🙏 Acknowledgments

- Built with [Rocket.new](https://rocket.new)
- Powered by React and Vite
- Styled with Tailwind CSS

Built with ❤️ on Rocket.new

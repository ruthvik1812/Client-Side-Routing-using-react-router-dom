# Client-Side Routing with React Router DOM & Tailwind CSS

A React application demonstrating client-side routing using the official `react-router-dom` library with Tailwind CSS styling.

## Project Structure

```
src/
├── App.jsx           # Main application component with routing logic
├── main.jsx          # React DOM entry point
├── index.css         # Tailwind CSS imports
└── pages/
    ├── Home.jsx      # Home page component
    ├── About.jsx     # About page component
    └── Contact.jsx   # Contact page component
```

## Features

- **React Router DOM**: Industry-standard routing library for React
- **Declarative Routes**: Routes defined using `<Routes>` and `<Route>` components
- **Link Navigation**: Client-side navigation without full page reloads
- **Tailwind CSS**: Styled with utility-first CSS framework
- **Vite**: Lightning-fast build tool and development server

## Installation

```bash
npm install
```

## Development

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` by default.

## Build

Create a production build:

```bash
npm run build
```

## How It Works

The routing is handled by React Router DOM:

1. **`BrowserRouter`** - Wraps the app to enable routing
2. **`Routes`** - Container for all route definitions
3. **`Route`** - Defines individual routes with path and element
4. **`Link`** - Navigation component for client-side routing
5. Browser history is automatically managed by React Router

## Available Routes

- `/` - Home Page
- `/about` - About Page
- `/contact` - Contact Page

## Technologies Used

- **React** 18.2.0 - UI library
- **React Router DOM** 6.20.0 - Client-side routing
- **Tailwind CSS** 3.0.0 - Utility-first CSS framework
- **Vite** 4.0.0 - Build tool and dev server
- **JavaScript ES Modules** - Modern JavaScript module system


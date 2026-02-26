# React API App

A small React application that fetches data from a public API (JSONPlaceholder) and displays it in a clean, responsive UI.

## Features

- Fetches user data from JSONPlaceholder API
- Clean, modern UI with Tailwind CSS styling
- Loading state with animated spinner
- Error handling with retry functionality
- Fully responsive grid layout (mobile, tablet, desktop)

## Project Structure

```
src/
├── components/
│   ├── UserCard.js      # Individual user card component
│   ├── LoadingSpinner.js # Loading state component
│   └── ErrorMessage.js   # Error display with retry button
├── App.js               # Main application component
├── App.css              # App-specific styles
├── index.js             # React entry point
└── index.css            # Global styles
```

## Getting Started

### Prerequisites

- Node.js (version 14 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm start
```

3. Open [http://localhost:3000](http://localhost:3000) to view the app in the browser.

## API

This app uses [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - a free fake REST API for testing and prototyping.

## Responsive Breakpoints

- Mobile: 1 column
- Tablet (md): 2 columns
- Desktop (lg): 3 columns

## Technologies

- React 18
- Tailwind CSS (via CDN)
- Fetch API for data fetching

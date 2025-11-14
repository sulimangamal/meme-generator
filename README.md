# Meme Generator

A fun and interactive meme generator web application built with React and Vite. Create custom memes by adding text to popular meme templates and share your creations!

## About

The Meme Generator allows users to:
- Browse a collection of popular meme templates
- Add custom text to the top and bottom of meme images
- Customize text styling and positioning
- Download or share their created memes
- Build hilarious content quickly and easily

This project showcases modern React development practices with a clean, intuitive user interface and smooth user experience.

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd meme-generator
```

2. Install dependencies:
```bash
npm install
```

### Running the Project

**Development Server:**
```bash
npm run dev
```
The app will be available at `http://localhost:5173`

**Build for Production:**
```bash
npm run build
```

**Preview Production Build:**
```bash
npm run preview
```

**Run Linter:**
```bash
npm run lint
```

## Project Structure

```
src/
├── Components/
│   ├── Header.jsx      - Navigation and app title
│   └── Main.jsx        - Meme generator interface
├── App.jsx             - Main app component
├── index.jsx           - Entry point
└── index.css           - Global styles
public/
└── images/             - Meme template images
```

## Technologies

- **React 19** - UI library
- **Vite** - Fast build tool and dev server
- **ESLint** - Code quality and linting

## Features

- Easy-to-use interface for meme creation
- Real-time text preview
- Responsive design
- Fast performance with Vite

## Contributing

Feel free to fork this project and submit pull requests with improvements!

## License

This project is open source and available under the MIT License.

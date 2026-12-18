# FutureTech Academy

A clean, modern, and responsive educational institute website for **FutureTech Academy**, built strictly with **HTML5** and **CSS3** (no JavaScript) as part of the Progressive Website Development Assignments.

## Features Implemented

### Assignment 1: Basic Website Structure
- Complete semantic HTML5 document structure (`<!DOCTYPE html>`, `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`) with browser tab title **FutureTech Academy**.
- **Academy Introduction (`#about`)**: Features the *Welcome to FutureTech Academy* heading, overview paragraphs explaining what students learn, and quick navigation links.
- **Why Choose Us? (`#why-us`)**: Semantic unordered list (`<ul>`) highlighting five key benefits of joining the academy.
- **Courses Offered (`#courses`)**: Semantic ordered list (`<ol>`) presenting six structured tracks (*Full Stack Development*, *Data Science*, *Python Programming*, *Java Development*, *UI/UX Design*, and *Artificial Intelligence*).
- Custom academy logo and hero banner images with descriptive `alt` text.

### Assignment 2: Navigation Bar & Hero Section
- **Sticky Responsive Navigation Bar**: Built with CSS Flexbox, displaying the FutureTech Academy logo, brand name, section links (`Home`, `About Us`, `Courses`, `Contact`), a styled `Login` button, hover underline transitions, and a pure-CSS mobile drawer menu.
- **Hero Section (`#home`)**: Features the *Build Your Future With Technology* headline, short academy overview, `Explore Courses` and `Join Now` call-to-action buttons with hover effects, key highlights, and a framed studio banner image.
- **External Stylesheet (`css/style.css`)**: Organized with CSS custom properties, fluid typography, smooth hover animations, a CSS-only `:target` student login modal, and responsive breakpoints for desktop, tablet, and mobile viewports.

## Project Structure

```text
FutureTech-Academy/
├── index.html          # Main HTML5 landing page
├── README.md           # Project documentation and setup guide
├── .gitignore          # Git ignore rules for OS and editor artifacts
├── css/
│   └── style.css       # External CSS3 stylesheet
└── images/
    ├── logo.png        # FutureTech Academy emblem logo
    └── banner.jpg      # Hero section studio banner image
```

## How to Open & Run Locally

### Option 1: Open Directly in a Browser
1. Clone or download this repository:
   ```bash
   git clone https://github.com/rutuja-kadam-io/FutureTech-Academy.git
   ```
2. Open the `FutureTech-Academy` folder.
3. Double-click `index.html` to launch it in any modern web browser (Chrome, Edge, Firefox, or Safari).

### Option 2: Run with a Local Development Server
Inside the `FutureTech-Academy` directory, run:
```bash
python3 -m http.server 8080
```
Then open `http://localhost:8080` in your browser (or use the **Live Server** extension in VS Code).

## Technologies Used
- **HTML5** — Semantic structure, accessible landmarks, and built-in form validation
- **CSS3** — Custom properties, Flexbox, CSS Grid, responsive media queries, transitions, and pure-CSS interactive controls

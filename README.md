Product Showcase Gallery
Overview

The Product Showcase Gallery is an interactive web application that displays products in a visually appealing gallery layout. It includes smooth animations, a light and dark mode toggle, and is built entirely with HTML, CSS, and JavaScript, without any external frameworks or libraries.

This project demonstrates modern front-end techniques, including responsive design, DOM manipulation, and CSS transitions.

Features

Product Gallery

Displays products in a clean, grid-based layout.

Each product card includes an image, title, and description.

Smooth hover animations to highlight products.

Light & Dark Mode Toggle

Users can switch between light and dark themes using a toggle button.

Transitions are smooth and animated for a professional feel.

The theme is applied dynamically using JavaScript and CSS variables.

Responsive Design

The gallery layout adjusts to all screen sizes (desktop, tablet, mobile).

Product cards and images scale appropriately without breaking the layout.

Smooth Animations

Hover effects on product cards, buttons, and theme toggle.

CSS transitions enhance user experience without JavaScript libraries.

Project Structure
product-gallery/
├── index.html      # Main HTML page
├── style.css       # CSS for styling and animations
└── script.js       # JavaScript for theme toggle and interactivity

HTML Structure

A <header> containing the website logo and a Light/Dark Mode toggle button.

A <main> section that contains the gallery grid, with each product in a <div class="product-card">.

Each product card contains:

<img> – product image

<h3> – product title

<p> – product description

A <footer> with optional site info or links.

CSS Styling

Uses CSS variables for light and dark themes.

:root contains default colors (light mode), while a .dark-mode class overrides variables.

Product cards styled with:

Box shadows

Rounded corners

Smooth hover animations

Buttons and toggle switches use transitions for visual polish.

Responsive grid using display: grid and grid-template-columns: repeat(auto-fit, minmax(...)).

JavaScript Interactivity

Theme Toggle

Select the toggle button using document.getElementById() or document.querySelector().

Add a click event listener to toggle the .dark-mode class on <body>:

const toggleBtn = document.getElementById('theme-toggle');
toggleBtn.addEventListener('click', () => {
    document.body.classList.toggle('dark-mode');
});


Optional Local Storage (Professional Enhancement)

Save the user’s theme preference to localStorage to persist across page reloads:

const theme = localStorage.getItem('theme');
if (theme) document.body.classList.add(theme);

toggleBtn.addEventListener('click', () => {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('theme', document.body.classList.contains('dark-mode') ? 'dark-mode' : '');
});

How to Use

Open index.html in any modern browser.

View the product gallery in either light or dark mode.

Hover over products to see smooth animations.

Click the theme toggle button to switch between light and dark themes.

Technologies Used

HTML5 – Structure and semantic layout.

CSS3 – Styling, responsive grid, animations, and transitions.

JavaScript – Theme toggling, DOM manipulation, and interactivity.

No external frameworks – Fully self-contained project.

Notes

The project is fully extendable: add more product cards, animations, or interactivity.

Best practices include CSS variables, semantic HTML, and modular JS.

Focused on performance and smooth UX without relying on heavy frameworks.

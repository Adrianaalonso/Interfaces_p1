# El camino de Papá Noel – Responsive Web Application

Christmas-themed single-page website built with **HTML, CSS and vanilla JavaScript** for the **User Interfaces** course at Universidad Carlos III de Madrid (autumn 2024, team project). Users can create an account, write letters to Santa and manage them from their profile, on desktop, tablet and mobile.

## Features

- **Responsive design** for desktop, tablet and mobile, with a hamburger menu on small screens
- **Sign up and log in** with full form validation (email format, password length and confirmation, duplicate accounts) and a session that survives page reloads, stored in `localStorage`
- **Letters to Santa**: a form that adapts to the number of children (name, age and favourite toy for each) and is only available to logged-in users
- **"My letters"**: list, delete and reorder your letters with **drag and drop**
- **Profile editing** (username, email, city and country) from a dropdown menu
- **Live countdown** to Christmas Day
- Modals, show-password toggle and clear-form buttons

## Project structure

| Path | Content |
| --- | --- |
| `index.html` | Page structure and sections |
| `styles/estilos.css` | Layout, styling and media queries |
| `script/script_1.js` | All interactive behaviour |
| `images/` | Images and icons |

## How to run

No build step: clone the repository and open `index.html` in a browser.

## Use of AI

Generative AI (ChatGPT) was used only to solve specific spacing issues in the mobile and tablet layouts, mainly in the header.

## Authors

Team project, Universidad Carlos III de Madrid. Contributor: Adriana Alonso Casado.

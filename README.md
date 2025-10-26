# Interactive Terminal Portfolio

This is a personal portfolio website designed to look and feel like a developer's terminal. It's built as a single HTML file with no build steps, using Tailwind CSS for styling and Three.js for a dynamic 3D ID card.

## Features

- Interactive Terminal: A realistic terminal interface where you can type commands.
- Typewriter Effect: Command outputs are typed out line-by-line.
- 3D Animated ID Card: A dynamic, portrait-style ID card built with Three.js that swings and "jumps" based on mouse movement.
- Clickable Commands: A nav bar with clickable buttons that run commands for you.
- Fully Responsive: The layout adjusts for desktop and mobile (the 3D card is hidden on mobile to save space).
- Single File: All HTML, CSS, and JavaScript (including the 3D logic) are in one index.html file.

## How to Customize

### Edit Personal Info (Top Bar)

Search for  
<!-- EDIT: Your Name and Title -->
(around line 77) to change the name in the window's title bar.

### Edit 3D ID Card

Photo:  
Search for  
img.src = 'https://i.postimg.cc
...'
(around line 223) and replace the URL with a direct link to your own photo.

Text:  
Look for the section  
// --- Draw Text (Portrait Layout) ---
(around line 170) to change the ctx.fillText lines for your name, title, and bio.

### Edit Terminal Commands

Search for  
// --- EDIT YOUR PORTFOLIO CONTENT HERE ---
(around line 407).

The commands object contains all the text for about, projects, skills, experience, education, and contact. You can edit the text and links in each run function.

## Deployment

This is a static website. You can deploy it on any static hosting service.

### Netlify
Drag and drop the index.html file into Netlify Drop.

### GitHub Pages
Push this repository to GitHub and enable GitHub Pages in the "Settings" tab.

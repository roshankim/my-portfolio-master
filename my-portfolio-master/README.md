# Professional Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript showcasing professional achievements, skills, and projects.

## Features

- 🎯 Single Page Application (SPA) design
- 📱 Fully responsive layout
- 💫 Smooth animations and transitions
- 📊 Interactive skill progress bars
- 🎓 Dynamic certification showcase
- 📬 Contact form integration
- 🌙 Mobile-friendly navigation

## Tech Stack

- HTML5
- CSS3 (Custom properties, Flexbox, Grid)
- JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts

## Project Structure

```
my-portfolio/
├── index.html          # Main entry point
├── cv.html            # CV template
├── whatsapp-confirm.html # WhatsApp login confirmation redirect
├── css/
│   ├── styles.css     # Main stylesheet
│   └── cv-styles.css  # CV specific styles
├── js/
│   └── scripts.js     # JavaScript functionality
├── images/
│   └── profile1.jpg   # Profile image
└── README.md          # Project documentation
```

## Setup & Installation

1. Clone the repository
```bash
git clone https://github.com/Ochola-Dan/my-portfolio.git
```

2. Navigate to project directory
```bash
cd my-portfolio
```

3. Open with live server or your preferred method
```bash
# Using VS Code Live Server
# Right click on index.html -> Open with Live Server
```

## Features Breakdown

### Navigation
- Responsive navbar with mobile hamburger menu
- Smooth scroll to sections
- Mobile-friendly navigation drawer

### Sections
1. **Hero**
   - Professional introduction
   - Call-to-action buttons
   - Background gradient animation

2. **About**
   - Professional summary
   - Personal information
   - Social media links

3. **Skills**
   - Interactive progress bars
   - Skill categorization
   - Hover animations
   - Auto-animation on scroll

4. **Certifications**
   - Grid layout
   - Hover effects
   - Organized by categories

5. **Projects**
   - Project cards with hover effects
   - Live demo & GitHub links
   - Project screenshots

6. **Contact**
   - Contact form
   - Social media links
   - Location information

## Customization

## WhatsApp Login Confirmation

This repo includes a simple standalone page that can be used as a post-login redirect
to open WhatsApp with a prefilled message containing the user's email/username.

- File: `whatsapp-confirm.html`
- Configure your number by setting `DEFAULT_WHATSAPP_NUMBER` inside the file (digits only, international format)
  - Or pass it at runtime: `whatsapp-confirm.html?phone=15551234567&email=user%40example.com&username=alice`

Example redirect URL:

`whatsapp-confirm.html?email=user%40example.com&username=alice`

### Colors
Main color scheme variables in `styles.css`:
```css
:root {
    --primary-color: #6c5ce7;
    --secondary-color: #3498db;
    --text-color: #2c3e50;
    --background-color: #f9f9f9;
}
```

### Content
Update the following files to customize content:
- `index.html` - Main content and structure
- `cv.html` - CV information
- `js/scripts.js` - Functionality and animations

## License

This project is licensed under the MIT License - see the LICENSE file for details

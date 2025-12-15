# Portfolio Website

A modern, minimalist portfolio website for Software Developers built with HTML, CSS, and JavaScript.

## Features

- **Modern Design**: Clean, minimalist design with lots of white space and subtle animations
- **Fully Responsive**: Works on all devices (desktop, tablet, mobile)
- **Smooth Animations**: Scroll-triggered animations and smooth scrolling navigation
- **Mobile-First**: Hamburger menu for mobile devices
- **Accessible**: Follows accessibility best practices (semantic HTML, ARIA labels, keyboard navigation)
- **Performance Optimized**: Lightweight with no heavy frameworks

## Sections

1. **Hero** - Introduction with profile image, name, title, and social links
2. **About** - Professional bio with stats (years experience, projects, clients)
3. **Skills** - Categorized technology skills with icons
4. **Projects** - Portfolio of work with images, descriptions, and links
5. **Experience** - Timeline of work history
6. **Contact** - Contact form and information

## File Structure

```
Portfolio/
├── index.html              # Main HTML file
├── css/
│   └── styles.css          # All styles
├── js/
│   └── main.js             # JavaScript functionality
├── assets/
│   └── images/
│       ├── profile.jpg     # Your profile photo
│       └── projects/       # Project screenshots
├── plans/
│   └── portfolio-plan.md   # Development plan
└── README.md
```

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/rahulshukla2075-prog/Portfolio.git
cd Portfolio
```

### 2. Add Your Content

Replace the placeholder content in `index.html`:

- **Personal Info**: Update your name, title, and bio
- **Profile Image**: Add `profile.jpg` to `assets/images/`
- **Project Images**: Add project screenshots to `assets/images/projects/`
- **Social Links**: Update GitHub, LinkedIn, Twitter, and email links
- **Skills**: Modify the skills section to reflect your expertise
- **Projects**: Update project cards with your actual projects
- **Experience**: Add your work history
- **Contact**: Update email, phone, and location

### 3. Configure Contact Form

The contact form uses [Formspree](https://formspree.io/) for submissions:

1. Create a free account at formspree.io
2. Create a new form
3. Replace `your-form-id` in the form action with your Formspree form ID

```html
<form action="https://formspree.io/f/YOUR-FORM-ID" method="POST">
```

### 4. Deploy

The site is configured to deploy automatically to GitHub Pages when you push to the `main` branch.

Your site will be available at: `https://rahulshukla2075-prog.github.io/Portfolio/`

## Customization

### Colors

Edit the CSS custom properties in `css/styles.css`:

```css
:root {
    --primary-color: #2563eb;    /* Main accent color */
    --primary-dark: #1d4ed8;     /* Darker shade for hover */
    --text-primary: #1f2937;     /* Main text color */
    --text-secondary: #6b7280;   /* Secondary text color */
    --background: #ffffff;        /* Background color */
    --background-alt: #f9fafb;    /* Alternate section background */
}
```

### Fonts

The site uses [Inter](https://fonts.google.com/specimen/Inter) font from Google Fonts. To change it, update the link in `index.html` and the `--font-family` variable in CSS.

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Technologies Used

- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

Created with assistance from Roo Code Assistant.

---

**Note**: Remember to replace all placeholder content with your actual information before deploying!

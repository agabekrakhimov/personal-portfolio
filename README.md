# Personal Portfolio - Ogabek Rakhimov

A modern, minimal, and fully interactive personal portfolio website showcasing my work as a Software Engineer and Business Intelligence Specialist.

## 🌟 Features

- **Modern & Minimal Design**: Clean, professional aesthetic with smooth animations
- **Fully Responsive**: Optimized for mobile, tablet, and desktop devices
- **Interactive Elements**:
  - Smooth scrolling navigation
  - Scroll-triggered animations using Intersection Observer API
  - Project filtering by technology/category
  - Animated skill progress bars
  - Form validation with user feedback
- **Accessibility**: ARIA labels, keyboard navigation support, and semantic HTML5
- **Performance Optimized**: Minimal dependencies, clean code structure

## 📋 Sections

1. **Hero** - Introduction with call-to-action buttons and social links
2. **About** - Personal background and contact information
3. **Projects** - Showcase of work with filtering capability
4. **Skills** - Interactive skill charts showing technical proficiencies
5. **Experience** - Work history, education, and certifications
6. **Blog** - Placeholder for future blog content
7. **Contact** - Functional contact form with validation

## 🚀 Quick Start

### Prerequisites

No build tools or dependencies required! This is a vanilla HTML/CSS/JavaScript website.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/agabekrakhimov/personal-portfolio.git
cd personal-portfolio
```

2. Open `index.html` in your browser:
```bash
# On macOS
open index.html

# On Linux
xdg-open index.html

# On Windows
start index.html
```

Or use a local development server (recommended):
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000` in your browser.

## 📁 Project Structure

```
personal-portfolio/
├── index.html          # Main HTML file
├── css/
│   └── style.css      # All styling and responsive design
├── js/
│   └── script.js      # Interactive features and functionality
└── README.md          # This file
```

## 🛠️ Technical Implementation

### Technologies Used

- **HTML5**: Semantic markup for better SEO and accessibility
- **CSS3**: 
  - CSS Grid and Flexbox for layouts
  - CSS Variables for theming
  - CSS Animations and Transitions
  - Mobile-first responsive design
- **JavaScript (Vanilla)**:
  - Intersection Observer API for scroll animations
  - Event delegation for performance
  - Form validation with regex
  - Dynamic filtering functionality

### Key Features Implementation

#### Smooth Scrolling
Implemented using native CSS `scroll-behavior: smooth` with JavaScript fallback for better control and offset handling.

#### Scroll Animations
Uses the Intersection Observer API to detect when elements enter the viewport and trigger fade-in animations.

#### Project Filtering
Dynamic filtering using data attributes and JavaScript event listeners. Projects are categorized by technology stack.

#### Skill Charts
Animated progress bars that animate when scrolled into view, showing proficiency levels in different technologies.

#### Form Validation
Real-time validation with:
- Email format validation using regex
- Minimum character requirements
- Visual feedback for errors
- Accessible error messages with ARIA attributes

## 🎨 Customization

### Colors

Edit CSS variables in `css/style.css`:

```css
:root {
    --primary-color: #0066ff;
    --secondary-color: #00d4ff;
    --text-color: #333333;
    --bg-color: #ffffff;
    /* ... more variables */
}
```

### Content

Update personal information, projects, skills, and experience directly in `index.html`.

### Adding Projects

Add new project cards in the projects section:

```html
<div class="project-card fade-in-up" data-category="java api mobile">
    <div class="project-icon"><!-- SVG icon --></div>
    <h3>Project Title</h3>
    <p>Project description...</p>
    <div class="project-tags">
        <span class="tag">Technology</span>
    </div>
</div>
```

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 📧 Contact

**Ogabek Rakhimov (Owen Rakhimov)**
- Email: orakhimov28@gmail.com
- Phone: (786) 812-5689
- LinkedIn: [linkedin.com/in/ogabekrakhimov](https://www.linkedin.com/in/ogabekrakhimov/)
- GitHub: [github.com/agabekrakhimov](https://github.com/agabekrakhimov)

---

Built with ❤️ by Ogabek Rakhimov
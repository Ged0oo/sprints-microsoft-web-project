<div style="text-align: center;">
  <img src="./static/logo.png" alt="Project Logo" width="1000">
</div>


# FreshBite - Food & Beverage Online Shop

A modern, responsive e-commerce website for food and beverage products built with HTML5, CSS3, and JavaScript.

## Project Overview

FreshBite is a complete online shopping platform designed for food and beverage businesses. The website features a clean, professional design with a focus on user experience and mobile responsiveness.

### Live Preview
The project is currently running and can be previewed at the development server.

## Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Pages Overview](#pages-overview)
- [Installation & Setup](#installation--setup)
- [Usage Guide](#usage-guide)
- [Responsive Design](#responsive-design)
- [Browser Support](#browser-support)
- [Deployment](#deployment)
- [Screenshots](#screenshots)
- [Contributing](#contributing)
- [License](#license)

## Features

### Core Functionality
- **Responsive Design**: Mobile-first approach with breakpoints for all devices
- **Interactive Navigation**: Sticky header with active page indicators and mobile hamburger menu
- **Product Showcase**: Grid-based product listings with hover effects
- **Contact Form**: HTML5 validation with required field checking and email format validation
- **Shopping Cart Simulation**: Add-to-cart functionality with visual feedback
- **Smooth Animations**: CSS transitions and scroll-based animations

### Business Features
- **Multi-page Architecture**: Home, Products, About Us, and Contact pages
- **SEO-Friendly Structure**: Semantic HTML5 elements and proper meta tags
- **Professional Branding**: Consistent color scheme and typography
- **Social Media Integration**: Footer links to social platforms
- **Business Information**: Contact details, hours, and location

## Technologies Used

- **HTML5**: Semantic markup and modern web standards
- **CSS3**: Flexbox, Grid, animations, and responsive design
- **JavaScript (ES6+)**: Interactive functionality and form validation
- **Font Awesome**: Icon library for UI elements
- **Google Fonts**: Inter font family for typography

## Project Structure

```
freshbite-shop/
│
├── index.html              # Homepage with hero section and featured products
├── products.html           # Complete product catalog with 12 items
├── about.html             # Company information, team, and values
├── contact.html           # Contact form and business information
├── style.css              # Main stylesheet with responsive design
├── script.js              # Interactive JavaScript functionality
├── README.md              # Project documentation
└── assets/                # Future directory for images and media
```

## Pages Overview

### Homepage (`index.html`)
**Purpose**: Welcome visitors and showcase featured products

**Sections**:
- **Hero Section**: Eye-catching banner with call-to-action
- **Featured Products**: Highlighted products with pricing and add-to-cart buttons
- **Features Section**: Key selling points (Fast Delivery, Fresh & Organic, Premium Quality)
- **Navigation & Footer**: Consistent across all pages

**Key Elements**:
- Responsive hero with gradient background
- Product grid with hover animations
- Call-to-action button linking to products page
- Feature cards with icons and descriptions

### Products Page (`products.html`)
**Purpose**: Display complete product catalog

**Product Categories**:
- **Food Items** (6 products):
  - Artisan Pizza ($24.99)
  - Gourmet Burger ($18.99)
  - Fresh Salmon ($28.99)
  - Artisan Bread ($8.99)
  - Premium Cheese ($15.99)
  - Organic Fruits ($12.99)

- **Beverages** (6 products):
  - Premium Coffee ($12.99)
  - Organic Wine ($34.99)
  - Craft Beer ($6.99)
  - Spring Water ($4.99)
  - Fresh Smoothie ($9.99)
  - Herbal Tea ($7.99)

**Features**:
- Grid layout responsive to screen size
- Product cards with descriptions and pricing
- Interactive add-to-cart buttons
- Consistent styling with hover effects

### ℹAbout Us Page (`about.html`)
**Purpose**: Build trust and showcase company values

**Sections**:
- **Company Story**: Mission and background
- **Values Section**: 4 core values with icons
- **Team Section**: Key team members with roles
- **Statistics**: Business metrics and achievements

**Content Highlights**:
- Founded in 2020 narrative
- Sustainability and quality focus
- 50+ partner farms
- 10,000+ happy customers
- 99% on-time delivery rate

### Contact Page (`contact.html`)
**Purpose**: Enable customer communication and support

**Features**:
- **Contact Form** with validation:
  - Full Name (required)
  - Email Address (required, format validated)
  - Phone Number (optional)
  - Subject dropdown (required)
  - Message textarea (required)
- **Business Information**:
  - Address: 123 Fresh Street, Food City, FC 12345
  - Phone: +1 (555) 123-4567
  - Email: info@freshbite.com
  - Business hours
- **FAQ Section**: Common questions and answers

## Installation & Setup

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local development server (optional)

### Quick Start
1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **Navigate** between pages using the navigation menu

### Development Setup
```bash
# If using a local server (optional)
# Python
python -m http.server 8000

# Node.js
npx serve .

# PHP
php -S localhost:8000
```

### File Dependencies
- **External CDNs**:
  - Google Fonts: `https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap`
  - Font Awesome: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css`

## Usage Guide

### Navigation
- **Desktop**: Use the top navigation bar
- **Mobile**: Tap the hamburger menu (☰) to access navigation
- **Active Pages**: Current page is highlighted in the navigation

### Product Interaction
1. Browse products on the Products page
2. Click "Add to Cart" on any product
3. Receive visual confirmation of the action
4. Button temporarily changes to "Added!" with green background

### Contact Form
1. Fill in required fields (marked with *)
2. Select appropriate subject from dropdown
3. Write detailed message
4. Click "Send Message" to submit
5. Form validates email format and required fields

### Responsive Behavior
- **Desktop** (>768px): Full layout with side-by-side sections
- **Tablet** (768px-480px): Stacked layout with adjusted spacing
- **Mobile** (<480px): Single column layout with touch-friendly elements

## 📱 Responsive Design

### Breakpoints
```css
/* Desktop First */
Default: 1200px+ (Large screens)

/* Tablet */
@media (max-width: 768px)

/* Mobile */
@media (max-width: 480px)
```

### Mobile Optimizations
- **Navigation**: Collapsible hamburger menu
- **Typography**: Adjusted font sizes for readability
- **Touch Targets**: Minimum 44px button sizes
- **Grid Layouts**: Single column on small screens
- **Images**: Scalable icons and responsive sizing

## Browser Support

### Fully Supported
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Features Used
- CSS Grid and Flexbox
- CSS Custom Properties
- ES6 JavaScript
- HTML5 Form Validation
- CSS Transitions and Animations

## Deployment

### Static Hosting Options

#### 1. Netlify (Recommended)
```bash
# Drag and drop method
1. Go to netlify.com
2. Drag project folder to deploy area
3. Get live URL instantly
```

#### 2. Vercel
```bash
# Command line deployment
npm i -g vercel
vercel --prod
```

#### 3. GitHub Pages
```bash
# Repository setup
1. Push code to GitHub repository
2. Go to Settings > Pages
3. Select source branch
4. Access via username.github.io/repository-name
```

#### 4. Heroku (As requested in requirements)
```bash
# Create Heroku app
heroku create freshbite-shop
git add .
git commit -m "Deploy FreshBite shop"
git push heroku main
```

### Deployment Checklist
- [ ] Test all pages and navigation
- [ ] Verify form functionality
- [ ] Check responsive design on multiple devices
- [ ] Validate HTML and CSS
- [ ] Optimize images (if added)
- [ ] Set up custom domain (optional)

## Screenshots & Features

### Desktop View
```
┌─────────────────────────────────────────────┐
│ [🍴 FreshBite] [Home] [Products] [About] [Contact] │
├─────────────────────────────────────────────┤
│                                             │
│  Fresh & Delicious Food      [🍔 Icon]      │
│  Delivered to Your Door                     │
│  [Shop Now Button]                          │
│                                             │
├─────────────────────────────────────────────┤
│        Featured Products                    │
│  [🍕 Pizza]  [☕ Coffee]  [🍷 Wine]         │
│   $24.99      $12.99      $34.99           │
├─────────────────────────────────────────────┤
│          Why Choose FreshBite?              │
│  [🚚 Fast]  [🌿 Organic]  [🏆 Quality]      │
└─────────────────────────────────────────────┘
```

### Mobile View
```
┌─────────────────────┐
│ 🍴 FreshBite    ☰   │
├─────────────────────┤
│  Fresh & Delicious  │
│  Food Delivered     │
│                     │
│     [🍔 Icon]       │
│                     │
│   [Shop Now]        │
├─────────────────────┤
│   Featured Products │
│                     │
│      [🍕 Pizza]     │
│       $24.99        │
│    [Add to Cart]    │
│                     │
│     [☕ Coffee]      │
│       $12.99        │
│    [Add to Cart]    │
└─────────────────────┘
```

### Product Grid Layout
```
Desktop (3 columns):
[Product 1] [Product 2] [Product 3]
[Product 4] [Product 5] [Product 6]

Tablet (2 columns):
[Product 1] [Product 2]
[Product 3] [Product 4]

Mobile (1 column):
[Product 1]
[Product 2]
[Product 3]
```

### Contact Form Layout
```
┌─────────────────────────────────┐
│ Send us a Message    Get in Touch │
│                                 │
│ Name: [____________]  📍 Address  │
│ Email: [___________]  📞 Phone    │
│ Phone: [___________]  ✉️ Email    │
│ Subject: [▼ dropdown] 🕒 Hours   │
│ Message: [_________]             │
│         [_________]             │
│ [Send Message Button]           │
└─────────────────────────────────┘
```

## Design System

### Color Palette
```css
/* Primary Colors */
--primary-green: #5cb85c
--dark-green: #2d5016
--light-green: #4cae4c

/* Neutral Colors */
--white: #ffffff
--light-gray: #f9f9f9
--medium-gray: #666666
--dark-gray: #333333

/* Accent Colors */
--success: #28a745
--background: #f8fff8
```

### Typography Scale
```css
/* Headings */
h1: 3rem (48px) - Hero titles
h2: 2.5rem (40px) - Section titles  
h3: 1.5rem (24px) - Card titles

/* Body Text */
p: 1rem (16px) - Regular text
small: 0.9rem (14px) - Captions

/* Mobile Adjustments */
h1: 2rem (32px)
h2: 1.8rem (28px)
```

### Spacing System
```css
/* Consistent spacing scale */
--xs: 0.25rem (4px)
--sm: 0.5rem (8px)
--md: 1rem (16px)
--lg: 1.5rem (24px)
--xl: 2rem (32px)
--xxl: 3rem (48px)
```

## Testing

### Manual Testing Checklist

#### Navigation
- [ ] All navigation links work correctly
- [ ] Active page highlighting functions
- [ ] Mobile menu toggles properly
- [ ] Menu closes on link click (mobile)

#### Responsive Design
- [ ] Layout adapts to different screen sizes
- [ ] Text remains readable on all devices
- [ ] Buttons are touch-friendly on mobile
- [ ] Images scale appropriately

#### Form Functionality
- [ ] Required field validation works
- [ ] Email format validation functions
- [ ] Form submission shows success message
- [ ] Form resets after submission

#### Interactive Elements
- [ ] Add to cart buttons provide feedback
- [ ] Hover effects work on desktop
- [ ] Smooth scrolling functions
- [ ] Animations trigger correctly

### Cross-Browser Testing
Test the website in:
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Chrome
- [ ] Mobile Safari

## Customization Guide

### Changing Colors
Edit the CSS variables in `style.css`:
```css
:root {
  --primary-color: #your-color;
  --secondary-color: #your-color;
}
```

### Adding Products
1. Open `products.html`
2. Copy an existing product card
3. Update the content:
   - Product icon class
   - Product name
   - Description
   - Price

### Modifying Content
- **Business Info**: Update contact details in all pages
- **Company Story**: Edit content in `about.html`
- **Social Links**: Update href attributes in footer sections

### Adding Pages
1. Create new HTML file
2. Copy header and footer from existing pages
3. Add navigation link in all pages
4. Update active class in navigation

## Troubleshooting

### Common Issues

#### Navigation Menu Not Working on Mobile
- **Solution**: Check that `script.js` is loaded correctly
- **Verify**: Console for JavaScript errors

#### Form Not Validating
- **Solution**: Ensure all required attributes are set
- **Check**: HTML5 validation attributes

#### Styles Not Applying
- **Solution**: Verify CSS file path is correct
- **Check**: Browser developer tools for 404 errors

#### Icons Not Showing
- **Solution**: Confirm Font Awesome CDN is loading
- **Alternative**: Download and host icons locally

### Performance Optimization
- Minimize external dependencies
- Optimize images before adding
- Consider lazy loading for large product catalogs
- Implement service worker for caching

## Future Enhancements

### Phase 1 - Basic E-commerce
- [ ] Shopping cart with persistent storage
- [ ] Product detail pages
- [ ] Search and filter functionality
- [ ] User authentication system

### Phase 2 - Advanced Features
- [ ] Payment processing integration
- [ ] Order tracking system
- [ ] Product reviews and ratings
- [ ] Wishlist functionality

### Phase 3 - Business Features
- [ ] Admin dashboard
- [ ] Inventory management
- [ ] Analytics and reporting
- [ ] Email notifications

### Phase 4 - Mobile App
- [ ] Progressive Web App (PWA)
- [ ] Push notifications
- [ ] Offline functionality
- [ ] App store deployment

## Contributing

### Development Setup
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### Coding Standards
- Use semantic HTML5 elements
- Follow BEM CSS methodology
- Write clean, commented JavaScript
- Ensure mobile-first responsive design
- Test across multiple browsers

### Bug Reports
When reporting bugs, please include:
- Browser and version
- Device type and screen size
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable

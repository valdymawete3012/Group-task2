# Department of Computing and Informatics - Website

An accessible, responsive, and user-friendly website for Bugema University's Department of Computing and Informatics.

## 🌟 Features Implemented

### ♿ Accessibility Features (WCAG 2.1 AA Compliance)

#### 1. **Skip Navigation Links**
- All pages include "Skip to main content" links for keyboard users
- Visible on focus when using Tab key
- Enables quick navigation past repetitive content

#### 2. **ARIA Labels and Roles**
- Semantic HTML with proper ARIA attributes
- `role="navigation"` for navigation menus
- `role="banner"` for headers
- `role="main"` for main content areas
- `role="region"` for sections with aria-labelledby
- `aria-current="page"` for active navigation items
- `aria-label` for interactive elements

#### 3. **Enhanced Image Alt Text**
- All images have descriptive alt text
- Logo alt text includes "Bugema University Official Logo"
- Profile photos include person's name and role
- Decorative icons marked with `aria-hidden="true"`

#### 4. **Focus Indicators**
- High-contrast focus outlines (2px solid #f39c12)
- Visible focus states for all interactive elements:
  - Navigation links
  - Buttons
  - Form inputs
  - Cards and service links
- Keyboard-friendly navigation

#### 5. **Color Contrast**
- WCAG AA compliant color scheme
- Normal text: 4.5:1 minimum contrast ratio
- Large text: 3:1 minimum contrast ratio
- Primary colors: #2c3e50, #3498db, #34495e

#### 6. **Screen Reader Compatibility**
- Semantic HTML structure
- Proper heading hierarchy (h1 → h2 → h3)
- Form labels associated with inputs
- Table captions for data tables
- Landmark regions for easy navigation

### ⚡ Performance Optimization

#### 1. **Fast Loading**
- Minimal CSS (no external frameworks)
- Optimized images (use appropriate formats)
- No unnecessary JavaScript
- Clean, efficient code

#### 2. **Responsive Design**
- Mobile-first approach
- Breakpoints at 768px and 480px
- Flexible grid layouts
- Touch-friendly interface

#### 3. **Print Styles**
- Print media queries on all pages
- Hidden navigation in print view
- Optimized layout for printing
- Page break controls

### 🛡️ Security

#### **HTTPS Requirement**
⚠️ **IMPORTANT**: When deploying this website:

1. **Always use HTTPS** (not HTTP) to protect user data
2. Obtain SSL/TLS certificate from trusted authority
3. Redirect all HTTP traffic to HTTPS
4. Enable HSTS (HTTP Strict Transport Security)

**Deployment Options:**
- GitHub Pages (free HTTPS included)
- Netlify (free HTTPS with Let's Encrypt)
- Vercel (free HTTPS included)
- Traditional hosting with SSL certificate

### 📄 Pages Included

1. **index.html** - Homepage with welcome message and quick links
2. **about Department.html** - Department information, mission, vision, programs
3. **staff.html** - Staff directory with lecturer and researcher profiles
4. **registration Form.html** - Student registration/admission form
5. **contact.html** - Contact information and inquiry form
6. **profile page.html** - Student profile page
7. **Timetable page.html** - Weekly class timetable
8. **List page.html** - Example lists page
9. **portal.html** ✨ NEW - Student portal with online services
10. **events.html** ✨ NEW - Events calendar and registration system

### 🎓 Student Portal Features

The new Student Portal (`portal.html`) includes:

- **Online Application Portal** - Apply for admission
- **Course Registration System** - Register for classes
- **Event Registration** - Sign up for department events
- **Downloadable Forms** - Access common forms (PDFs)
- **Student Resources** - Learning materials and support
- **Quick Links** - Timetables, profile, contact support

### 📅 Event Management

The new Events page (`events.html`) features:

- **Upcoming Events Calendar** - View all department events
- **Event Details** - Date, time, location, description
- **Online Registration** - Register for events via forms
- **Multiple Event Types**:
  - Tech Innovation Week
  - Guest Lecture Series
  - Research Symposium
  - Career Fair

### 📧 Contact & Communication

Enhanced contact features:

- **Email Addresses** - Department and staff emails clearly displayed
- **Phone Numbers** - Direct contact numbers
- **Office Locations** - Building and room numbers
- **Office Hours** - Operating hours listed
- **Inquiry Forms** - Contact forms on multiple pages
- **Department Directory** - Comprehensive staff listing

## 🚀 Getting Started

### Local Development

1. Clone or download all HTML files
2. Open `index.html` in a web browser
3. Navigate through the site using the menu

### Deployment

#### Option 1: GitHub Pages (Recommended)
```bash
# Push to GitHub repository
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main

# Enable GitHub Pages in repository settings
```

#### Option 2: Netlify
1. Drag and drop folder to Netlify
2. Automatic HTTPS enabled
3. Custom domain available

#### Option 3: Traditional Hosting
1. Upload files via FTP/SFTP
2. Configure SSL certificate
3. Set up HTTPS redirect

## 📁 File Structure

```
Group Task/
├── index.html                  # Homepage
├── about Department.html       # About page
├── staff.html                  # Staff directory
├── registration Form.html      # Admission form
├── contact.html                # Contact page
├── profile page.html           # Student profile
├── Timetable page.html         # Class timetable
├── List page.html              # Lists example
├── portal.html                 # Student portal (NEW)
├── events.html                 # Events page (NEW)
├── Logo.png.png                # University logo
├── photo1.jpeg                 # Staff photo
├── Davidphoto.jpeg             # Staff photo
├── Kwemoiphoto.jpeg            # Staff photo
└── README.md                   # This file
```

## ✅ Accessibility Checklist

- [x] Skip navigation links on all pages
- [x] ARIA labels and roles
- [x] Descriptive alt text for images
- [x] Focus indicators (keyboard navigation)
- [x] Color contrast compliance
- [x] Semantic HTML structure
- [x] Form labels
- [x] Heading hierarchy
- [x] Responsive design
- [x] Print stylesheets
- [x] Screen reader compatible

## 🎨 Color Scheme

- **Primary**: #2c3e50 (Dark Blue-Gray)
- **Secondary**: #3498db (Bright Blue)
- **Accent**: #34495e (Medium Blue-Gray)
- **Background**: #f8f9fa (Light Gray)
- **Text**: #2c3e50 (Dark), #555555 (Medium)
- **Focus**: #f39c12 (Orange - for accessibility)

## 📞 Support

For questions or accessibility issues:
- Email: science.tech@bugema.ac.ug
- Phone: +256 123 456 789

## 📝 License

© 2026 Department of Computing and Informatics, Bugema University. All rights reserved.

---

**Built with accessibility and inclusivity in mind** ♿💻

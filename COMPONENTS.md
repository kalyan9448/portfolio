# Portfolio Components Documentation

This document provides a comprehensive breakdown of all components in the portfolio codebase.

## 📁 Project Structure

```
/
├── Task1/           → Original portfolio (single-page)
│   ├── Portfolio.html
│   ├── Portfolio.css
│   ├── assets/      → Profile image
│   └── task2/       → Alternate variant
│
├── Day3/            → Enhanced portfolio + login
│   ├── index.html   → Main portfolio page
│   ├── style.css    → Enhanced styling
│   ├── style.js     → Interactive features
│   ├── login.html   → Glassmorphic login page
│   ├── login.css    → Login-specific styles (embedded in login.html)
│   └── assets/      → Images (profile, projects, backgrounds)
│
└── day4/            → Future iteration placeholders
```

---

## 🎨 UI Components

### 1. Hero Section
**Location**: Top of page (full viewport height)

**Files**: 
- `Task1/Portfolio.html` (lines 22-46)
- `Day3/index.html` (lines 22-43)

**Features**:
- Profile image with hover effects (transforms to circle on hover in Day3)
- Personal introduction text with highlighted name
- Animated gradient background (4-color gradient animation in Day3)
- Call-to-action button ("Explore My Projects")
- Responsive flex layout that stacks on mobile

**Styling**:
- Day3: Full viewport height with animated gradient
- Circular border on image that becomes round on hover
- Box shadow with glow effect
- Flexbox layout (horizontal on desktop, vertical on mobile)

---

### 2. Navigation Bar
**Location**: Fixed at top of page

**Files**:
- `Task1/Portfolio.html` (lines 49-57)
- `Day3/index.html` (lines 46-54)

**Features**:
- Fixed/sticky positioning
- Glass morphism effect with backdrop blur
- 5 navigation links: About, Skills, Projects, Education, Contact
- Neon glow hover effects (Day3)
- Sliding underline animation (Day3)
- Active link highlighting
- Mobile menu toggle functionality
- Semi-transparent dark background

**Interactive Elements**:
- `toggleMenu()` function for mobile responsiveness
- Active state management
- Auto-close on link click (Day3)

---

### 3. About Section
**Location**: First content section after hero

**Files**:
- `Task1/Portfolio.html` (lines 60-69)
- `Day3/index.html` (lines 57-66)

**Features**:
- Card-based layout
- Professional description
- Hover effects (scale and shadow enhancement in Day3)
- Centered content with max-width constraint
- Semi-transparent background with backdrop filter (Day3)

**Styling**:
- Background: rgba with low opacity (Day3) or white (Task1)
- Border radius: 12px
- Padding: 2rem
- Hover: scale(1.02) and enhanced shadow

---

### 4. Skills Section
**Location**: Second content section

**Files**:
- `Task1/Portfolio.html` (lines 72-81)
- `Day3/index.html` (lines 69-78)

**Features**:
- Responsive grid layout (auto-fit, minmax 250px)
- Card-based skill items with emoji icons
- Hover animations (translateY -8px)
- Box shadows

**Skills Displayed**:
- 💻 Java (Core, OOP, Eclipse)
- 🗄️ SQL (queries, procedures, triggers)
- 🌐 Web (HTML, CSS)
- 🧩 Problem Solving
- Thinking

**Styling**:
- Grid: `repeat(auto-fit, minmax(250px, 1fr))`
- Gap: 1.5rem
- White cards with shadow
- Hover: translateY(-8px) and enhanced shadow

---

### 5. Projects Section
**Location**: Third content section

**Files**:
- `Task1/Portfolio.html` (lines 84-98)
- `Day3/index.html` (lines 81-95)

**Features**:
- Grid layout (2-column on desktop)
- Project cards with images (Day3 has images, Task1 has them commented)
- Project titles with emoji icons
- Brief descriptions
- Hover effects with shadow enhancement

**Projects Showcased**:
1. **🚗 Car Rental System**
   - Image: car-rental image.jpeg
   - Description: Online booking platform with database integration
   
2. **🖼️ Image Forgery Detection**
   - Image: image forge.jpeg
   - Description: System to detect manipulated digital images

**Styling**:
- Grid: `repeat(auto-fit, minmax(320px, 1fr))`
- Images: 100% width, 200px height, object-fit: cover
- Border radius on images
- Card hover effects

---

### 6. Education Section
**Location**: Fourth content section

**Files**:
- `Task1/Portfolio.html` (lines 104-123)
- `Day3/index.html` (lines 118-137)

**Features**:
- Interactive accordion/expandable items
- Clickable education cards with `toggleDetails()` function
- Hover effects with color transitions
- Show/hide detailed information

**Education Entries**:
1. **B.Tech (IT) – BIET (2019–2025)**
   - CGPA: 6.33
   - Details: Core CS and IT concepts including Java, SQL, Web Technologies

2. **Intermediate (MPC) – Gouthami Jr. College (2017–2019)**
   - Percentage: 75%
   - Details: Mathematics, Physics, Chemistry foundation

3. **SSC – Z.P.H High School (2016–2017)**
   - CGPA: 7.8
   - Details: Foundational education with Science, Mathematics, Languages

**Styling**:
- Background: rgba with purple tint
- Cursor: pointer
- Details initially hidden (display: none)
- Hover: Background changes to orange tint, scale(1.02)

**JavaScript**:
```javascript
function toggleDetails(element) {
  const details = element.querySelector(".details");
  if (details.style.display === "block") {
    details.style.display = "none";
  } else {
    details.style.display = "block";
  }
}
```

---

### 7. Contact/Footer Section
**Location**: Bottom of page

**Files**:
- `Task1/Portfolio.html` (lines 128-132)
- `Day3/index.html` (lines 142-146)

**Features**:
- Dark background (#0f172a)
- Centered text layout
- Contact information with icons
- Styled hyperlinks

**Contact Information**:
- 📧 Email: kalyantej255@gmail.com (with mailto link)
- 📱 Phone: +91 9963979448
- 🔗 LinkedIn: linkedin.com/in/kalyanteja-54a474359

**Styling**:
- Background: #0f172a (dark blue)
- Color: white
- Links: #38bdf8 (cyan blue)
- Hover: underline

---

### 8. Logout Button
**Location**: Fixed at top-right corner

**Files**:
- `Task1/Portfolio.html` (line 134)
- `Day3/index.html` (line 148)

**Features**:
- Fixed positioning (top: 8px, right: 20px)
- Confirmation prompt on click
- Redirects to login.html
- High z-index (2000) to stay above other elements

**Styling**:
- Background: #e11d48 (red)
- Color: white
- Border radius: 6px
- Padding: 0.6rem 1.2rem
- Hover: darker red (#be123c), scale(1.05), glow shadow

**JavaScript**:
```javascript
document.querySelector(".logout-btn").addEventListener("click", function(event) {
  event.preventDefault();
  if (confirm("Are you sure you want to logout?")) {
    window.location.href = "login.html";
  }
});
```

---

### 9. Login Page
**Location**: `Day3/login.html`

**Features**:
- Full-page glassmorphic form
- Background image with blur overlay
- Avatar image display
- Username and password input fields
- Focus effects with glow
- Gradient submit button
- Client-side validation

**Form Fields**:
- Username input (text)
- Password input (password)
- Submit button

**Authentication**:
- Username: "teja"
- Password: "0000"
- Success: Redirects to index.html
- Failure: Alert message

**Styling**:
- Background: Full-screen image
- Container: Glass morphism effect
  - `background: rgba(255, 255, 255, 0.15)`
  - `backdrop-filter: blur(15px)`
  - `border: 1px solid rgba(255, 255, 255, 0.3)`
- Inputs: Semi-transparent white backgrounds
- Button: Gradient (cyan to blue)
- Avatar: 80px circular image with cyan border

**JavaScript**:
```javascript
function validateLogin(event) {
  event.preventDefault();
  let username = document.getElementById("username").value;
  let password = document.getElementById("password").value;

  if (username === "teja" && password === "0000") {
    window.location.href = "index.html"; 
  } else {
    alert("Invalid Username or Password!");
  }
}
```

---

## 🎭 CSS Component Patterns

### 1. Reset & Base Styles
```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: "Poppins", sans-serif;
  line-height: 1.6;
  background: #f4f4f9;
  color: #333;
}
```

### 2. Card Components
**Pattern used for**: Skills, Projects, About, Education

```css
.card {
  background: white;
  padding: 1.5rem;
  border-radius: 10px;
  box-shadow: 0 4px 10px rgba(206, 38, 38, 0.1);
  transition: transform 0.3s;
}

.card:hover {
  transform: translateY(-8px);
  box-shadow: 0 14px 10px rgba(167, 8, 8, 0.477);
}
```

### 3. Button Components
**Three button styles**:

**Primary (Explore/CTA)**:
```css
.btn {
  display: inline-block;
  padding: 0.8rem 1.5rem;
  background: #38bdf8;
  color: #0f172a;
  border-radius: 5px;
  font-weight: bold;
  transition: 0.3s;
}
.btn:hover {
  background: #0ea5e9;
  color: #fff;
}
```

**Logout (Alert)**:
```css
.logout-btn {
  position: fixed;
  background: #e11d48;
  color: white;
  padding: 0.6rem 1.2rem;
  border-radius: 6px;
  font-weight: bold;
  z-index: 2000;
}
.logout-btn:hover {
  background: #be123c;
  transform: scale(1.05);
  box-shadow: 0 0 12px rgba(225, 29, 72, 0.7);
}
```

### 4. Grid Layouts
**Skills Grid**:
```css
.skills-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 1.5rem;
}
```

**Projects Grid**:
```css
.projects-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
  gap: 2rem;
}
```

### 5. Glassmorphism Effects
**Used in**: Login page, Navbar

```css
background: rgba(255, 255, 255, 0.15);
backdrop-filter: blur(15px);
border: 1px solid rgba(255, 255, 255, 0.3);
box-shadow: 0 8px 25px rgba(114, 100, 100, 0.365);
```

### 6. Animations

**Gradient Animation (Hero Background)**:
```css
@keyframes gradientMove {
  0% { background-position: 0% 50%; }
  50% { background-position: 100% 50%; }
  100% { background-position: 0% 50%; }
}

header {
  background: linear-gradient(-45deg, #1e3a8a, #0ea5e9, #9333ea, #f59e0b);
  background-size: 400% 400%;
  animation: gradientMove 12s ease infinite;
}
```

**Sliding Underline (Navbar)**:
```css
.navbar ul li a::after {
  content: "";
  position: absolute;
  left: 50%;
  bottom: -5px;
  width: 0;
  height: 3px;
  background: #38bdf8;
  transition: width 0.4s ease, left 0.4s ease;
}

.navbar ul li a:hover::after {
  width: 100%;
  left: 0;
}
```

---

## ⚙️ JavaScript Components

### 1. Logout Handler
**File**: Inline in `Portfolio.html` and `index.html`

**Functionality**:
- Shows confirmation dialog
- Redirects to login page on confirmation
- Prevents default link behavior

```javascript
document.querySelector(".logout-btn").addEventListener("click", function(event) {
  event.preventDefault();
  if (confirm("Are you sure you want to logout?")) {
    window.location.href = "login.html";
  }
});
```

### 2. Mobile Menu Toggle
**File**: `Day3/style.js` (lines 31-34)

**Functionality**:
- Toggles mobile menu visibility
- Adds/removes "show" class to navbar

```javascript
function toggleMenu() {
  const nav = document.querySelector(".navbar ul");
  nav.classList.toggle("show");
}
```

### 3. Mobile Menu Auto-Close
**File**: `Day3/style.js` (lines 37-41)

**Functionality**:
- Closes menu when any link is clicked
- Improves mobile UX

```javascript
document.querySelectorAll(".navbar ul li a").forEach(link => {
  link.addEventListener("click", () => {
    document.querySelector(".navbar ul").classList.remove("show");
  });
});
```

### 4. Education Details Toggle
**File**: `Day3/style.js` (lines 10-17)

**Functionality**:
- Shows/hides detailed education information
- Click-to-expand accordion behavior

```javascript
function toggleDetails(element) {
  const details = element.querySelector(".details");
  if (details.style.display === "block") {
    details.style.display = "none";
  } else {
    details.style.display = "block";
  }
}
```

### 5. Login Validation
**File**: `Day3/login.html` (lines 119-132)

**Functionality**:
- Validates username and password
- Prevents form submission
- Shows alert on failure
- Redirects to portfolio on success

**Credentials**:
- Username: "teja"
- Password: "0000"

```javascript
function validateLogin(event) {
  event.preventDefault();
  let username = document.getElementById("username").value;
  let password = document.getElementById("password").value;

  if (username === "teja" && password === "0000") {
    window.location.href = "index.html"; 
  } else {
    alert("Invalid Username or Password!");
  }
}
```

### 6. Hero Background Rotation (Planned)
**File**: `Day3/style.js` (lines 1-8)

**Status**: Code present but not functional (missing hero element with id)

**Intended Functionality**:
- Rotate through multiple background images
- Changes every 3 seconds

```javascript
const hero = document.getElementById("hero");
const images = ["banner1.jpg", "banner2.jpg", "banner3.jpg"];
let i = 0;

setInterval(() => {
  hero.style.backgroundImage = `url(${images[i]})`;
  i = (i + 1) % images.length;
}, 3000);
```

### 7. Back-to-Top Button (Planned)
**File**: `Day3/style.js` (lines 19-29)

**Status**: Code present but button not in HTML

**Intended Functionality**:
- Show button after scrolling 200px
- Smooth scroll to top on click

```javascript
const backToTop = document.getElementById("backToTop");
window.addEventListener("scroll", () => {
  if (window.scrollY > 200) {
    backToTop.style.display = "block";
  } else {
    backToTop.style.display = "none";
  }
});
backToTop.addEventListener("click", () => {
  window.scrollTo({ top: 0, behavior: "smooth" });
});
```

---

## 🎯 Interactive Features Summary

| Feature | Status | Files |
|---------|--------|-------|
| Logout with confirmation | ✅ Active | Portfolio.html, index.html |
| Login authentication | ✅ Active | login.html |
| Education accordion toggle | ✅ Active | index.html, style.js |
| Mobile responsive menu | ✅ Active | index.html, style.js |
| Hover animations | ✅ Active | All CSS files |
| Smooth scroll anchors | ✅ Active | All HTML files |
| Hero background carousel | ⏳ Planned | style.js (not active) |
| Back-to-top button | ⏳ Planned | style.js (not in HTML) |

---

## 📱 Responsive Design

### Breakpoint
**Main breakpoint**: `768px`

### Mobile Adjustments

**Hero Section**:
```css
@media (max-width: 768px) {
  .hero-content {
    flex-direction: column;
    text-align: center;
  }
  .hero-text {
    margin-left: 0;
    margin-top: 1.5rem;
  }
}
```

**Automatic Grid Adjustments**:
- Skills and Projects grids automatically reflow using `auto-fit`
- Minimum column width ensures readability on small screens

**Mobile Menu**:
- Menu toggle button appears on mobile
- Navbar items stack vertically
- "show" class controls visibility

---

## 🎨 Color Scheme

### Primary Colors
```css
--blue-light: #38bdf8;
--blue-medium: #0ea5e9;
--blue-dark: #1e3a8a;
--dark: #0f172a;
--dark-gray: #222;
```

### Accent Colors
```css
--gold: #ffd700;
--red: #e11d48;
--red-dark: #be123c;
--purple: #9333ea;
--orange: #f59e0b;
```

### Background Colors
```css
--bg-light: #f4f4f9;
--bg-card: white;
--bg-semi: rgba(255, 255, 255, 0.05);
```

### Shadow Colors
```css
--shadow-light: rgba(0, 0, 0, 0.1);
--shadow-medium: rgba(0, 0, 0, 0.3);
--shadow-dark: rgba(0, 0, 0, 0.4);
```

---

## 📁 Assets Inventory

### Images
**Profile**:
- `KALYANteja.jpg` (used in Task1/assets and Day3/assets)

**Project Screenshots**:
- `car-rental image.jpeg` - Car Rental System project
- `image forge.jpeg` - Image Forgery Detection project

**Skill/Technology Logos**:
- `java logo.png`
- `SQL logo.png`
- `web logo.png`

**Login Page**:
- `ChatGPT Image Sep 3, 2025, 05_50_48 PM.png` - Background image
- `ChatGPT Image Sep 3, 2025, 05_54_15 PM.png` - Avatar image

**Future Use** (day4):
- `frist one.avif`

---

## 🏗️ Architecture Notes

### Folder Organization
- **Task1**: Original implementation, simpler styling
- **Day3**: Enhanced version with advanced features
- **day4**: Placeholder for future iterations

### Styling Approach
- **No CSS preprocessors**: Pure CSS3
- **No build tools**: Direct browser compatibility
- **Modern CSS**: Flexbox, Grid, custom properties (limited use)
- **Vendor prefixes**: Not included (assuming modern browsers)

### JavaScript Approach
- **Vanilla JavaScript**: No frameworks or libraries
- **ES6+ features**: Arrow functions, const/let, template literals
- **DOM manipulation**: Direct querySelector usage
- **No module system**: All inline or single file

### Browser Compatibility
- **Target**: Modern browsers (Chrome, Firefox, Safari, Edge)
- **Features used**:
  - CSS Grid
  - Flexbox
  - backdrop-filter (limited browser support)
  - CSS animations
  - ES6 JavaScript

---

## 🔧 Potential Improvements

### Features to Complete
1. Implement hero background carousel (connect to existing code)
2. Add back-to-top button (add HTML element)
3. Add form validation feedback
4. Implement dark mode toggle
5. Add project detail pages

### Performance Optimizations
1. Optimize image sizes (compress assets)
2. Add lazy loading for images
3. Minify CSS and JavaScript
4. Add service worker for offline capability

### Accessibility Improvements
1. Add ARIA labels
2. Improve keyboard navigation
3. Add focus indicators
4. Ensure color contrast ratios
5. Add alt text to all images

### Code Quality
1. Extract inline JavaScript to external files
2. Remove duplicate code between Task1 and Day3
3. Consolidate CSS (remove duplicate navbar styles)
4. Add comments for complex sections
5. Fix duplicate `validateLogin` function in login.html

---

## 📊 Component Complexity Matrix

| Component | HTML Lines | CSS Lines | JS Lines | Complexity |
|-----------|-----------|-----------|----------|------------|
| Hero Section | ~25 | ~100 | ~5 | Medium |
| Navbar | ~10 | ~120 | ~15 | Medium |
| About Section | ~10 | ~30 | 0 | Low |
| Skills Section | ~10 | ~20 | 0 | Low |
| Projects Section | ~15 | ~30 | 0 | Low |
| Education Section | ~20 | ~40 | ~10 | Medium |
| Footer | ~5 | ~15 | 0 | Low |
| Logout Button | ~2 | ~20 | ~7 | Low |
| Login Page | ~20 | ~100 | ~15 | Medium |

---

## 🎓 Learning Resources Used

Based on code patterns, the following web technologies are demonstrated:

### HTML5
- Semantic elements (header, nav, section, footer)
- Form elements and validation
- Accessibility attributes

### CSS3
- Flexbox layouts
- CSS Grid
- Animations and transitions
- Pseudo-elements (::before, ::after)
- Media queries
- Backdrop filters
- Transform and transition properties

### JavaScript (ES6+)
- Event listeners
- DOM manipulation
- Arrow functions
- Template literals
- Conditional logic
- Form validation

---

## 📝 Version History

### Task1 (Original)
- Basic portfolio structure
- Simple styling
- Core sections implemented
- Static content

### Task1/task2 (Variant)
- Alternative layout attempt
- Simplified structure
- Some features incomplete

### Day3 (Enhanced)
- Advanced animations
- Glassmorphism effects
- Login page added
- JavaScript interactivity
- Improved responsive design
- Enhanced visual effects

### day4 (Planned)
- Currently placeholder images only
- Future iteration planned

---

## 🚀 Quick Start Guide

### Running Task1 Portfolio
1. Open `Task1/Portfolio.html` in a browser
2. Navigate through sections using navbar
3. View education details by clicking cards

### Running Day3 Portfolio
1. Open `Day3/login.html` in a browser
2. Login with credentials (teja/0000)
3. Explore enhanced portfolio features
4. Test mobile menu (resize browser)
5. Click education cards for details

### Development Notes
- No build process required
- No npm dependencies needed
- Works directly in browser
- Edit files and refresh to see changes

---

**Last Updated**: December 2024  
**Maintained By**: Kalyan Teja  
**Repository Type**: Static Front-End Practice

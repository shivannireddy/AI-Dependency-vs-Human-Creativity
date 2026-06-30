# AI Dependency vs Human Creativity Platform - Integration Guide

## Overview
The platform is now fully integrated with all dashboards connected through a central landing page. Users can navigate between different roles and access their specific dashboards with consistent styling and navigation.

## Project Structure

```
📁 AI Dependency vs Human Creativity/
├── 📄 index.html                      # Landing page (entry point)
├── 📁 css/
│   └── 📄 styles.css                  # Global styles and components
├── 📁 js/                             # Shared JavaScript modules (empty)
├── 📁 student/
│   └── 📄 dashboard.html              # Student performance dashboard
├── 📁 faculty/
│   └── 📄 dashboard.html              # Faculty academic integrity dashboard
├── 📁 admin/
│   ├── 📄 assignment_manager.html     # Admin assignment management
│   ├── 📄 submissions_tracker.html    # Submissions and reflections tracking
│   ├── 📄 rubric_grading.html         # Interactive rubric grading system
│   └── 📄 analytics.html              # Analytics and data visualizations
└── 📁 assets/                         # Images and icons (empty)
```

## Landing Page (index.html)

### Features
- **Hero Section**: Welcome message with AI Dependency focus
- **Role Switcher**: Interactive buttons to switch between Student, Faculty, and Admin roles
- **Dynamic Content**: Role-specific cards and quick links
- **Features Grid**: Highlights platform capabilities (AI Detection, Analytics, Insights, Rubric Grading, Reporting, Security)
- **Footer**: Links and copyright information

### Role Switcher Functionality
Click the role buttons at the top to switch views:
- 👨‍🎓 **Student Portal**: Links to student dashboard with assignments and reflections
- 👨‍🏫 **Faculty Portal**: Links to academic integrity monitoring
- ⚙️ **Admin Portal**: Links to assignment manager, submissions tracker, rubric grading, and analytics

## Navigation System

### Global Navigation Bar
All dashboards now include a consistent top navigation bar with:
- **Logo/Branding**: Links back to index.html
- **Current Page**: Displays the current dashboard name
- **Back Link**: "← Back to Platform" link to return to index.html

### Navigation Flow
```
index.html (Landing)
├── student/dashboard.html
├── faculty/dashboard.html
└── admin/
    ├── assignment_manager.html
    ├── submissions_tracker.html
    ├── rubric_grading.html
    └── analytics.html
```

## CSS System (styles.css)

### Key Components Included
1. **Color System**: CSS custom properties for consistent theming
   - Primary: #2563eb (Blue)
   - Secondary: #10b981 (Green)
   - Accent: #ef4444 (Red)
   - Warning: #f59e0b (Orange)

2. **Navigation Components**
   - `.main-nav`: Sticky top navigation bar
   - `.nav-menu`: Horizontal menu with dropdowns
   - `.nav-brand`: Branding element

3. **Dashboard Components**
   - `.dashboard-grid`: Responsive grid layout
   - `.dashboard-card`: Card component with hover effects
   - `.btn` classes: Button variants

4. **Responsive Design**
   - Mobile breakpoint: 768px
   - Auto-adjusting grids
   - Touch-friendly touch targets

5. **Animations**
   - Fade-in effect for page elements
   - Smooth transitions on hover
   - Lift effect on cards

## How to Use

### For Users
1. Open `index.html` in a web browser
2. Click the role selector buttons to switch between Student, Faculty, or Admin views
3. Click on any dashboard card or link to navigate to that page
4. Use the "← Back to Platform" link in the top navigation to return to the landing page

### For Developers
- **Styling**: Edit `css/styles.css` to modify global styles
- **Adding Pages**: Create new HTML files and link them in `index.html`
- **Shared Scripts**: Add JavaScript utilities to `js/` folder (currently empty)
- **Assets**: Add images and icons to `assets/` folder

## Features by Role

### Student Dashboard
- View performance metrics (Creativity, Satisfaction, Critical Thinking)
- Track assignments and their AI usage policies
- Submit reflections
- Monitor personal progress

### Faculty Dashboard
- Monitor academic integrity
- Track AI usage flags
- Review student submissions
- Analyze learning reflections
- Grade assignments

### Admin Dashboard
- **Assignment Manager**: Create, edit, and manage assignments
- **Submissions Tracker**: Monitor all submissions and AI detection
- **Rubric Grading**: Grade using detailed criteria with sliders
- **Analytics**: Visualize data with charts and reports

## Technical Details

### Libraries & Technologies
- **HTML5**: Semantic markup
- **CSS3**: Grid, Flexbox, Custom Properties, Gradients
- **JavaScript**: Vanilla JS for interactivity
- **Google Fonts**: Roboto font family

### Browser Compatibility
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

### Configuration System
Each dashboard includes:
- `defaultConfig` object with customizable text and colors
- `onConfigChange(config)` function for dynamic updates
- Element SDK integration ready for theming

## Next Steps

### Potential Enhancements
1. **Backend Integration**
   - Connect to actual database for student/faculty data
   - Implement real AI detection algorithms
   - Add user authentication

2. **Additional Features**
   - Real-time notifications
   - Email exports for reports
   - Advanced filtering and search
   - Bulk operations for admin

3. **Accessibility**
   - ARIA labels already in place
   - Keyboard navigation support
   - Screen reader testing

4. **Performance**
   - Lazy loading for charts
   - Service worker for offline support
   - Image optimization

## Testing the Platform

### Quick Test Path
1. Open `index.html`
2. Click "Student" button → View student dashboard
3. Click "Faculty" button → View faculty dashboard
4. Click "Admin" button → Click "Assignment Manager" → View admin dashboard
5. Click "← Back to Platform" → Return to landing page

### Common Issues & Solutions
- **Links not working**: Ensure all files are in the correct directories
- **Styles not applying**: Verify `styles.css` is in the `css/` folder
- **Navigation bar missing**: Check that `<link rel="stylesheet" href="../css/styles.css" />` is in the HTML `<head>`

---

**Platform Status**: ✅ Integration Complete
- All 7 dashboards connected
- Global navigation system implemented
- Consistent styling across all pages
- Ready for deployment or backend integration

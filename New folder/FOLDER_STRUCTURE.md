# Project Folder Structure

This document describes the organization of the MD. AL-AMIN PATOARI Portfolio Website.

```
portfolio-website/
│
├── index.html                  # Homepage (Main entry point)
├── README.md                   # Project documentation
├── FOLDER_STRUCTURE.md         # This file - folder structure documentation
│
├── css/                        # Stylesheets folder
│   └── style.css              # Main stylesheet with all styles
│
├── js/                         # JavaScript files folder
│   └── script.js              # Main JavaScript file with all functionality
│
├── images/                     # Images and media files folder
│   ├── logo.png               # Website logo (used in navigation)
│   └── profile.png            # Profile picture (used in hero section)
│
└── pages/                      # HTML pages folder (except homepage)
    ├── about.html             # About page - detailed information
    ├── skills.html            # Skills page - technical and professional skills
    ├── projects.html          # Projects page - portfolio showcase
    └── contact.html           # Contact page - contact form and information
```

## Folder Descriptions

### Root Directory
- **index.html**: The main homepage with hero section, quick info, education timeline, and skills overview
- **README.md**: Project documentation and setup instructions
- **FOLDER_STRUCTURE.md**: This file documenting the project structure

### css/
Contains all CSS stylesheets for the website.
- **style.css**: Main stylesheet containing all styles for navigation, pages, animations, and responsive design

### js/
Contains all JavaScript files for the website.
- **script.js**: Main JavaScript file with navigation functionality, animations, form handling, and interactive features

### images/
Contains all image assets used throughout the website.
- **logo.png**: Website logo displayed in the navigation bar
- **profile.png**: Profile picture displayed in the hero section

### pages/
Contains all HTML pages except the homepage.
- **about.html**: Detailed about page with education, skills, and journey information
- **skills.html**: Comprehensive skills page with progress bars, training details, and expertise
- **projects.html**: Portfolio projects showcase with descriptions and technologies
- **contact.html**: Contact page with form, contact information, and social media links

## File Path References

### From Root (index.html)
```html
<!-- CSS -->
<link rel="stylesheet" href="css/style.css">

<!-- JavaScript -->
<script src="js/script.js"></script>

<!-- Images -->
<img src="images/logo.png">
<img src="images/profile.png">

<!-- Pages -->
<a href="pages/about.html">About</a>
<a href="pages/skills.html">Skills</a>
<a href="pages/projects.html">Projects</a>
<a href="pages/contact.html">Contact</a>
```

### From Pages Folder (pages/*.html)
```html
<!-- CSS -->
<link rel="stylesheet" href="../css/style.css">

<!-- JavaScript -->
<script src="../js/script.js"></script>

<!-- Images -->
<img src="../images/logo.png">
<img src="../images/profile.png">

<!-- Navigation -->
<a href="../index.html">Home</a>
<a href="about.html">About</a>
<a href="skills.html">Skills</a>
<a href="projects.html">Projects</a>
<a href="contact.html">Contact</a>
```

## Technologies Used

- **HTML5**: Structure and content
- **CSS3**: Styling, animations, and responsive design
- **JavaScript (ES6+)**: Interactivity and dynamic features
- **Font Awesome 6.4.0**: Icons throughout the website

## Design Features

- Black and gold color scheme (#ffd700)
- Fully responsive design
- Smooth animations and transitions
- Interactive elements with hover effects
- Mobile-friendly navigation with hamburger menu
- Print-friendly styles for CV download

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

---

**Created by**: MD. AL-AMIN PATOARI  
**Last Updated**: February 2026  
**Version**: 1.0

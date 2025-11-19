# GPS Watermark Pro 📍

A modern, redesigned GPS watermark batch processor with contemporary UI/UX, dark mode support, and smooth animations.

## ✨ Features

### Modern Design
- **Dark Mode Support** - Toggle between light and dark themes with persistent preferences
- **Contemporary UI** - Card-based layout with glassmorphism effects and gradients
- **Smooth Animations** - Beautiful transitions and micro-interactions
- **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- **Gradient Accents** - Modern color gradients throughout the interface
- **Animated Progress** - Engaging progress indicators with shimmer effects

### Core Functionality
- **Batch Processing** - Process multiple images simultaneously with GPS data from Excel
- **Custom Overlays** - Add map overlays to images
- **Flexible Output** - Multiple size options (1280×960, 1920×1080, 1920×1440, or original)
- **Export Options** - Download as ZIP or PowerPoint presentation
- **Customizable Naming** - Multiple file naming patterns including date-based naming
- **No Installation Required** - Runs entirely in your browser - no server needed
- **100% Client-Side** - All processing happens locally, your data never leaves your computer

## 🚀 Live Demo

**Try it now:** [https://rajmahavir.github.io/Test1/](https://rajmahavir.github.io/Test1/)

No installation required - runs entirely in your browser!

## 🎨 Modern UI/UX Features

- **Dark Mode Toggle** - Persistent theme switching with smooth transitions
- **Animated Gradients** - Dynamic background gradients that shift and pulse
- **Card-Based Layout** - Clean, organized sections with hover effects
- **Drag & Drop** - Intuitive file upload with visual feedback
- **Progress Visualization** - Animated progress bars with percentage display
- **Image Previews** - Visual previews of uploaded images and overlays
- **Responsive Grid** - Adapts to any screen size
- **Smooth Transitions** - Every interaction feels polished and responsive

## 📋 How to Use

### 1. Prepare Your Files

**Excel File Requirements:**
- Should contain columns: `Date` and `Time`
- Date values should be in Excel date format
- Time values should be in Excel time format
- One row per image to be processed

**Images:**
- Any standard image format (JPG, PNG, etc.)
- Multiple images can be uploaded at once

**Map Overlay:**
- A semi-transparent map image to overlay on photos
- Should match your desired output dimensions

### 2. Upload Files

1. **Step 1**: Upload your Excel file with GPS data
2. **Step 2**: Upload all images to process
3. **Step 3**: Upload the map overlay image

### 3. Configure Settings

- **Output Size**: Choose from preset sizes or keep original dimensions
- **Crop Mode**:
  - **Cover**: Fills the entire frame, crops excess (no bars)
  - **Contain**: Fits entire image, adds bars if needed
- **Image Quality**: 1-100 (higher = better quality, larger file)
- **File Naming**: Choose from preset patterns or create custom prefix
- **Location Data**: Customize location text, address, and coordinates

### 4. Process & Download

Click "Process Images" and wait for completion. Then:
- **Download ZIP**: All processed images in a compressed file
- **Download PowerPoint**: Images formatted as presentation slides

## 🌐 Browser Compatibility

This application requires a modern browser with support for:
- HTML5 Canvas API
- File API and FileReader
- ES6+ JavaScript
- CSS Grid and Flexbox

### Recommended Browsers:
- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## 🔒 Privacy & Security

- **100% Client-Side**: All processing happens in your browser
- **No Data Upload**: Your files never leave your computer
- **No Tracking**: No analytics or tracking scripts
- **No Server**: Everything runs locally in your browser

## 🛠️ Technical Details

### Dependencies (Loaded from CDN)
- **xlsx.js** (v0.18.5) - Excel file parsing
- **jszip.js** (v3.10.1) - ZIP file generation
- **pptxgenjs** (v3.12.0) - PowerPoint generation

### Design System
- **CSS Variables** - For easy theme customization
- **Modern Gradients** - Purple, pink, and blue gradient accents
- **Smooth Animations** - 60fps animations throughout
- **Responsive Breakpoints** - Mobile-first design approach

## 🎯 Design Philosophy

This redesign focuses on:
1. **Modern Aesthetics** - Contemporary color palette and typography
2. **User Experience** - Intuitive interactions with visual feedback
3. **Performance** - Smooth animations without sacrificing speed
4. **Accessibility** - Clear contrast ratios and readable fonts
5. **Responsiveness** - Works beautifully on all devices

## 📱 Responsive Design

- **Desktop** (1200px+): Full three-column layout
- **Tablet** (768px-1199px): Flexible grid adapts to screen size
- **Mobile** (<768px): Single-column stacked layout

## 🚀 Deployment

### GitHub Pages (Recommended)
This repository is automatically deployed to GitHub Pages.
Simply visit: https://rajmahavir.github.io/Test1/

### Other Hosting Options
Upload `index.html` to any static hosting service:
- Netlify
- Vercel
- Any static hosting provider

### Local Use
Simply open the HTML file directly in your browser - no server required!

## 🎨 Customization

### Changing Colors
Edit the CSS variables in the `:root` selector:
```css
:root {
    --primary: #6366f1;
    --secondary: #ec4899;
    --success: #10b981;
    /* ... more variables */
}
```

### Changing Dark Mode Colors
Edit the `[data-theme="dark"]` selector:
```css
[data-theme="dark"] {
    --bg-primary: #0f172a;
    --text-primary: #f1f5f9;
    /* ... more variables */
}
```

### Adjusting Animations
Modify the animation keyframes and transition properties in the CSS.

## 📄 License

This project is open source. Feel free to use, modify, and distribute.

## 🙏 Credits

Built with:
- Vanilla JavaScript
- Modern CSS (Grid, Flexbox, Variables, Animations)
- HTML5 Canvas API
- SheetJS Community Edition
- JSZip
- PptxGenJS

---

**Version**: 2.0 (Modern Redesign)
**Last Updated**: November 2025

Made with ❤️ using modern web technologies

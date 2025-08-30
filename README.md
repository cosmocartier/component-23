# Clayboan Scroll Animation

A modern, interactive scroll-triggered animation component that creates engaging visual experiences with smooth scroll animations. Built with GSAP, Lenis, and Vite for optimal performance and developer experience.

## 🎯 Overview

This component features a portfolio/showcase layout with advanced scroll animations including:
- **Character-by-character text animations** that reveal as you scroll
- **Image morphing effects** using CSS clip-path animations
- **Smooth scrolling** with Lenis for buttery performance
- **Responsive design** that works on all devices
- **Professional portfolio layout** with hero, work items, and outro sections

## ✨ Features

### Visual Effects
- **Text Reveal Animation**: Each work item title animates character by character with staggered timing
- **Image Morphing**: Images transform from diagonal cut shapes to full rectangles and back
- **Smooth Transitions**: All animations use GSAP's scrub feature for scroll-responsive animations
- **Performance Optimized**: Uses `will-change` properties and efficient animation techniques

### Technical Features
- **Modern Build System**: Vite for fast development and optimized builds
- **Smooth Scrolling**: Lenis integration for 60fps scrolling
- **Advanced Animations**: GSAP with ScrollTrigger and SplitText plugins
- **Responsive Design**: Mobile-first approach with adaptive typography
- **Clean Typography**: Inter Tight font for modern, professional appearance

## 🛠️ Tech Stack

- **GSAP 3.13.0** - Advanced animation library
- **Lenis 1.3.8** - Smooth scrolling library
- **Vite 7.1.1** - Modern build tool and dev server
- **Inter Tight Font** - Google Fonts integration

## 📁 Project Structure

```
component-23/
├── index.html          # Main HTML file
├── styles.css          # CSS styles and animations
├── script.js           # JavaScript with GSAP animations
├── package.json        # Dependencies and scripts
├── package-lock.json   # Locked dependency versions
└── public/             # Static assets
    ├── work_01.jpg     # Portfolio image 1
    ├── work_02.jpg     # Portfolio image 2
    ├── work_03.jpg     # Portfolio image 3
    ├── work_04.jpg     # Portfolio image 4
    └── work_05.jpg     # Portfolio image 5
```

## 🚀 Installation & Setup

### Prerequisites
- **Node.js** (version 16 or higher)
- **npm** (comes with Node.js)

### Local Development

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd component-23
   
   # Or simply navigate to the project directory
   cd component-23
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   - The development server will start at `http://localhost:5173`
   - Open this URL in your browser to see the component in action

### Build for Production

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Preview production build**
   ```bash
   npm run preview
   ```

## 🌐 Server Deployment

### Option 1: Static Hosting (Recommended)

This component is perfect for static hosting services like:

#### **Netlify**
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on git push

#### **Vercel**
1. Connect your repository to Vercel
2. Framework preset: Vite
3. Deploy automatically on git push

#### **GitHub Pages**
1. Add to `package.json`:
   ```json
   {
     "scripts": {
       "deploy": "npm run build && gh-pages -d dist"
     }
   }
   ```
2. Install gh-pages: `npm install --save-dev gh-pages`
3. Run: `npm run deploy`

### Option 2: Traditional Web Server

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload to server**
   - Upload the entire `dist` folder to your web server
   - Ensure your server is configured to serve static files

3. **Server configuration examples**

   **Apache (.htaccess)**
   ```apache
   RewriteEngine On
   RewriteBase /
   RewriteRule ^index\.html$ - [L]
   RewriteCond %{REQUEST_FILENAME} !-f
   RewriteCond %{REQUEST_FILENAME} !-d
   RewriteRule . /index.html [L]
   ```

   **Nginx**
   ```nginx
   location / {
       try_files $uri $uri/ /index.html;
   }
   ```

### Option 3: Docker Deployment

1. **Create Dockerfile**
   ```dockerfile
   FROM node:18-alpine as build
   WORKDIR /app
   COPY package*.json ./
   RUN npm ci
   COPY . .
   RUN npm run build

   FROM nginx:alpine
   COPY --from=build /app/dist /usr/share/nginx/html
   EXPOSE 80
   CMD ["nginx", "-g", "daemon off;"]
   ```

2. **Build and run**
   ```bash
   docker build -t clayboan-scroll .
   docker run -p 80:80 clayboan-scroll
   ```

## 📱 Responsive Design

The component is fully responsive and includes:
- **Mobile-first approach** with adaptive breakpoints
- **Flexible typography** that scales appropriately
- **Optimized images** that maintain aspect ratios
- **Touch-friendly interactions** for mobile devices

### Breakpoints
- **Desktop**: Full-size animations and typography
- **Mobile** (≤1000px): Reduced font sizes and optimized layouts

## 🎨 Customization

### Changing Content
- **Images**: Replace files in `public/` directory
- **Text**: Update content in `index.html`
- **Colors**: Modify CSS variables in `styles.css`

### Animation Adjustments
- **Timing**: Adjust scroll trigger offsets in `script.js`
- **Effects**: Modify GSAP animations and easing functions
- **Performance**: Fine-tune `will-change` properties

### Styling
- **Typography**: Change font family in CSS
- **Layout**: Modify section heights and positioning
- **Colors**: Update background and text colors

## 🔧 Development Scripts

```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build
```

## 📦 Dependencies

### Production Dependencies
- **gsap**: Advanced animation library
- **lenis**: Smooth scrolling library
- **vite**: Build tool and dev server

### Development Dependencies
- All dependencies are production-ready

## 🌟 Performance Features

- **Lazy loading**: Images load as needed
- **Optimized animations**: Efficient GSAP usage
- **Smooth scrolling**: 60fps performance with Lenis
- **Minimal bundle size**: Optimized with Vite
- **Modern CSS**: Uses efficient properties and techniques

## 🐛 Troubleshooting

### Common Issues

**Animations not working**
- Ensure GSAP plugins are properly registered
- Check browser console for JavaScript errors
- Verify all dependencies are installed

**Images not loading**
- Check file paths in `public/` directory
- Ensure server is configured to serve static files
- Verify image file permissions

**Scroll not smooth**
- Ensure Lenis is properly initialized
- Check for conflicting CSS scroll behaviors
- Verify GSAP ticker integration

### Browser Support
- **Modern browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **Mobile browsers**: iOS Safari, Chrome Mobile
- **Fallbacks**: Graceful degradation for older browsers

## 📄 License

This project is licensed under the ISC License.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Check the troubleshooting section above
- Review GSAP and Lenis documentation
- Open an issue in the repository

---

**Built with ❤️ using modern web technologies**

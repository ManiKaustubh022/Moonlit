# 🌙 MoonQuotes - For The Moon I Adore

A romantic, interactive web experience that generates beautiful moon-themed love quotes with stunning visuals and smooth animations.

![MoonQuotes Preview](https://img.shields.io/badge/version-1.0-purple?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)

## ✨ Features

- **Beautiful Intro Screen** - Animated moon with elegant fade-in transition
- **Dynamic Star Field** - Three layers of moving, twinkling stars
- **Interactive 3D Moon** - Clickable moon with hover effects and parallax movement
- **AI-Powered Quotes** - Generates unique romantic quotes using Google's Gemini AI
- **80+ Pre-loaded Quotes** - Fallback collection of handcrafted romantic moon quotes
- **Copy to Clipboard** - One-click copying of your favorite quotes
- **Fully Responsive** - Beautiful on desktop, tablet, and mobile devices
- **Keyboard Shortcuts** - Press spacebar to generate new quotes
- **Smooth Animations** - Floating moon, glowing effects, and ripple interactions

## 🚀 Quick Start

### Option 1: Direct Use
1. Download the `moonquotes.html` file
2. Open it in any modern web browser
3. That's it! No installation or setup required

### Option 2: Host It
```bash
# Clone or download the file
# Then serve it with any static file server

# Using Python
python -m http.server 8000

# Using Node.js (http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

Visit `http://localhost:8000/moonquotes.html` in your browser

## 🎮 How to Use

1. **Wait for the intro** - Enjoy the beautiful loading animation (3 seconds)
2. **Click the moon** or press the "Generate Quote" button to get a romantic quote
3. **Press spacebar** for quick quote generation
4. **Click "Copy"** to copy the quote to your clipboard
5. **Move your mouse** to see the moon follow with parallax effect

## 🎨 Customization

### Change Colors
Edit the CSS variables in the `<style>` section:
```css
:root {
  --bg1: #0a0e27;        /* Dark blue background */
  --bg2: #1a1530;        /* Mid purple background */
  --bg3: #2d1b4e;        /* Deep purple background */
  --accent-a: #b8a4ff;   /* Lavender accent */
  --accent-b: #ffc4e8;   /* Pink accent */
  --accent-c: #87ceeb;   /* Sky blue accent */
}
```

### Add Your Own Quotes
Find the `MOON_QUOTES` array in the JavaScript section and add your quotes:
```javascript
const MOON_QUOTES = [
  "Your custom romantic quote here...",
  // ... more quotes
];
```

### Change Button Text
Update these lines in the HTML:
```html
<button class="btn btn-primary" id="generateBtn">✨ Your Text Here</button>
<button class="btn btn-secondary" id="copyBtn">💫 Your Text Here</button>
```

### Customize Loading Text
Change the intro screen text:
```html
<div class="intro-text">
  Your Main Title
  <span>your subtitle text</span>
</div>
```

## 🔧 Technical Details

### Technologies Used
- **HTML5** - Structure
- **CSS3** - Styling with animations and gradients
- **Vanilla JavaScript** - Interactivity and API calls
- **Google Fonts** - Playfair Display & Poppins
- **Gemini AI API** - Dynamic quote generation (optional)

### Browser Compatibility
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

### Performance
- **Lightweight** - Single HTML file (~35KB)
- **Fast Loading** - No external dependencies except fonts
- **Smooth Animations** - GPU-accelerated CSS animations
- **Optimized** - Efficient star rendering and event handling

## 🤖 AI Integration

The project uses Google's Gemini AI API to generate unique quotes. It automatically:
1. Tests multiple API endpoints on load
2. Falls back to pre-loaded quotes if API is unavailable
3. Uses various themes and moods for variety
4. Ensures unique quotes with rotation system

### Using Your Own API Key
Replace the API key in the JavaScript section:
```javascript
const API_KEY = 'your-api-key-here';
```

Get your free API key at: [Google AI Studio](https://makersuite.google.com/app/apikey)

## 📱 Responsive Design

The app automatically adapts to different screen sizes:
- **Desktop** - Full experience with large moon and spacious layout
- **Tablet** - Medium-sized elements with touch-friendly buttons
- **Mobile** - Compact design with stacked buttons and optimized text

## 🎯 Features Breakdown

### Visual Effects
- ✨ Parallax mouse tracking
- 🌟 Three-layer star field animation
- 💫 Moon glow and float animations
- 🎆 Sparkle orbit around the moon
- 🌊 Click ripple effect
- ✨ Shimmer overlay on quote display

### Interactive Elements
- 🖱️ Click moon to generate
- ⌨️ Spacebar keyboard shortcut
- 📋 Copy to clipboard
- 📱 Touch-friendly on mobile

## 💡 Use Cases

- 💝 Romantic gift for your partner
- 💑 Anniversary or special occasion
- 💌 Daily love notes
- 🎁 Personalized greeting card
- 📱 Mobile wallpaper inspiration
- 💕 Social media content

## 🐛 Troubleshooting

**Quotes not generating?**
- Check your internet connection
- Verify API key is valid
- App will automatically use pre-loaded quotes as fallback

**Animations laggy?**
- Close other browser tabs
- Update your browser to the latest version
- Disable browser extensions temporarily

**Copy button not working?**
- Allow clipboard permissions in browser settings
- Try the fallback copy method (automatically triggered)

## 📄 License

MIT License - feel free to use, modify, and share!

## 🙏 Acknowledgments

- Inspired by the beauty of moonlit nights
- Created with love for that special someone
- Fonts by Google Fonts
- AI quotes powered by Google Gemini

## 💖 Contributing

Feel free to:
- Add more romantic quotes
- Improve animations
- Enhance mobile experience
- Share your customizations

---

**Made with 🌙 and ✨ for the moon I adore**

*"The moon holds all my secrets, but you hold my heart."*"# Moonlit" 
"# Moonlit" 

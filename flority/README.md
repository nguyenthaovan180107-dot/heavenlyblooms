# 🌸 Flority - Interactive Flower Arrangement Builder

An interactive web app where users can create custom flower arrangements, download them as images, and share with a community gallery.

## ✨ Features

- 🎨 **Drag & Drop Canvas** - Easy flower placement with Fabric.js
- 🌸 **Flower Library** - Categorized flowers (Orchids, Tropical, Lilies, Greenery, etc.)
- 🎯 **Real-time Editing** - Adjust size, rotation, opacity on the fly
- 📥 **Layer Management** - Bring forward/send back
- 📥 **Download as PNG** - High-quality image export
- 📤 **Community Gallery** - Submit and view arrangements
- 📱 **Responsive Design** - Works on desktop and tablet

## 🚀 Quick Start

### Option 1: Test Locally (Fastest)
1. Download `index.html` and `wall.html`
2. Double-click `index.html` to open in browser
3. Start creating flowers!

### Option 2: Deploy to Netlify
1. Push files to GitHub
2. Connect repo to Netlify
3. Site deploys automatically
4. Share your live URL

See `SETUP_GUIDE.md` for detailed instructions.

## 📁 File Structure

```
flority-app/
├── index.html          # Main editor app
├── wall.html           # Community gallery
├── SETUP_GUIDE.md      # Full setup instructions
├── ARCHITECTURE.md     # Technical details
├── README.md           # This file
└── (optional)
    ├── images/
    │   └── flowers/    # Custom flower images
    ├── functions/
    │   └── submit.js   # Netlify serverless function
    └── netlify.toml    # Netlify config
```

## 🎮 How to Use

### Creating an Arrangement

1. **Add Flowers**
   - Click a flower in the left panel, OR
   - Drag a flower onto the canvas

2. **Edit Flowers**
   - Click any flower on canvas to select
   - Use the Properties panel on the right:
     - Size: 20% - 300%
     - Rotation: 0° - 360°
     - Opacity: 0% - 100%
     - Flip: Horizontal or Vertical

3. **Organize**
   - Use "Forward" / "Back" to layer flowers
   - Delete unwanted flowers
   - Clear all to start over

4. **Download**
   - Click "Download" to save as PNG
   - Use in social media or print

5. **Submit to Wall**
   - Click "Submit"
   - Follow the 3-step process
   - Your arrangement appears on Wall of Flowers

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (Vanilla)
- **Canvas**: Fabric.js 5.3.0
- **Export**: html2canvas 1.4.1
- **Hosting**: Netlify
- **Database**: (Optional) Supabase

## 🎨 Customization

### Change Flowers
Edit the `flowers` array in `index.html`:
```javascript
const flowers = [
    { id: 1, name: 'Red Rose', category: 'orchids', emoji: '🌹' },
    // Add/modify flowers here
];
```

### Change Colors
Find CSS variables and update hex codes:
```css
#3b82f6  → Primary blue
#f0f0f0  → Light gray
#333     → Dark text
```

### Add Custom Flower Images
1. Create `images/flowers/` folder
2. Add PNG/SVG files
3. Update flower objects to reference image paths:
```javascript
{ id: 1, name: 'Rose', image: './images/flowers/rose.svg' }
```

## 🔄 Data Flow

```
User Interaction
    ↓
Fabric.js Updates Canvas
    ↓
Properties Panel Updates
    ↓
Download as PNG / Submit
    ↓
(Optional) Save to Database
```

## 💾 Saving Arrangements

### Currently
- **Download** - Save as PNG file to computer
- **Wall** - Sample data (hardcoded)

### Optional Setup
To make submissions permanent:
1. Set up Supabase database
2. Create Netlify Functions
3. Update submit handler
4. Submissions save to database

See `SETUP_GUIDE.md` Phase 3 for details.

## 📈 Performance

- Canvas renders in real-time
- Smooth drag & drop with Fabric.js
- PNG export takes ~2-3 seconds
- Optimized for 600x800px canvas

## 🌐 Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ⚠️ Mobile browsers (touch support basic)

## 🔐 Privacy & Security

- All processing happens in browser
- No server access to drawings until submission
- Optional database submission
- No account required

## 📝 License

Free to use, modify, and deploy.

## 🤝 Contributing

Want to add features? Ideas:
- [ ] Undo/Redo stack improvements
- [ ] Save drafts to localStorage
- [ ] Multiple vase/background options
- [ ] Share by link with embedded arrangement
- [ ] Comments on submissions
- [ ] User accounts
- [ ] Mobile app version

## 📚 Documentation

- **Setup & Deployment**: `SETUP_GUIDE.md`
- **Technical Architecture**: `ARCHITECTURE.md`
- **Fabric.js Docs**: http://fabricjs.com/
- **Netlify Docs**: https://docs.netlify.com/

## 🆘 Troubleshooting

### Flowers won't drag
- Check browser console for errors
- Refresh page
- Try different browser

### Download creates blank image
- Ensure flowers are visible on canvas
- Check canvas size
- Try again

### Submission form doesn't work
- No database configured (works locally without it)
- Set up Supabase/database to enable submissions
- See `SETUP_GUIDE.md` Phase 3

### Wall shows no submissions
- Sample data is hardcoded
- Set up real database to see live submissions
- See `SETUP_GUIDE.md` Phase 3

## 🎯 Next Steps

1. ✅ Download files
2. ✅ Test locally
3. ✅ Deploy to Netlify
4. ✅ (Optional) Set up database
5. ✅ Share and gather feedback
6. ✅ Add custom features

---

**Made with 💚 for flower lovers everywhere 🌸**

Questions? Check the guides or visit http://fabricjs.com/

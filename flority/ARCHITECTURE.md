# Flority App - Architecture & Setup Guide

## 🎯 Project Overview

**Flority** is an interactive web app where users can:
1. Build custom flower arrangements by dragging flowers onto a canvas
2. Edit flowers (size, rotation, opacity, flip)
3. Submit arrangements to a community gallery ("Wall of Flowers")
4. Download their creations as PNG
5. Share on social media

---

## 🏗️ Architecture

### Frontend Stack
- **HTML5** - Structure
- **CSS3** - Styling & Layout
- **JavaScript (ES6+)** - Interactivity
- **Fabric.js** - Canvas manipulation (drag/drop, transform)
- **html2canvas** - Screenshot for downloads

### Backend Stack
- **Netlify Functions** - Serverless backend
- **Supabase** - Database & storage for submissions

### Hosting
- **Netlify** - Frontend + Functions
- **Supabase** - Database

---

## 📁 File Structure

```
flority-app/
├── index.html           # Main app page
├── styles.css           # All styling
├── script.js            # Main app logic
├── wall.html            # Wall of flowers gallery
├── wall-script.js       # Wall gallery logic
├── netlify.toml         # Netlify config
├── functions/
│   ├── submit-arrangement.js   # Serverless function
│   └── get-arrangements.js     # Fetch arrangements
├── assets/
│   ├── flowers/         # Your flower illustrations
│   │   ├── rose.png
│   │   ├── orchid.png
│   │   └── ...
│   ├── vase.png         # Default vase image
│   └── icons/           # UI icons
└── README.md
```

---

## 🌸 Key Features

### 1. Canvas Editor
- **Drag-and-drop flowers** onto canvas
- **Select flowers** to edit properties
- **Real-time editing**: Size, Rotation, Opacity, Flip
- **Layer order**: Forward/Back buttons
- **Undo/Clear** functionality
- **Wall preview** - vase image background

### 2. Flower Library
- **Categorized flowers**: Orchids, Tropical, Lilies, Greenery, Other, Stems
- **Visual flower picker** - click or drag to add
- **Each flower** has: name, image, default size

### 3. Submission System
- **User info** (Name, optional note)
- **Download as PNG** before or after submission
- **Wall of Flowers** gallery showing all submissions
- **Real-time updates** when new arrangements submitted

### 4. Share & Download
- **Download PNG** - with transparent background
- **Share on WhatsApp** - link + image
- **Save to device** - for mobile users

---

## 🔧 Tech Details

### Fabric.js for Canvas
- Object manipulation (drag, resize, rotate)
- Property updates in real-time
- Layer ordering
- Export as image

### Supabase for Database
- Table: `arrangements` with columns:
  ```
  id (UUID)
  name (text)
  note (text, nullable)
  image_url (text) - URL of submitted PNG
  created_at (timestamp)
  ```

### Netlify Functions
- **POST /submit-arrangement** - Save arrangement to DB
- **GET /get-arrangements** - Fetch all submissions
- Handle CORS for frontend requests

---

## 📊 Data Flow

```
User builds arrangement
    ↓
Edits flowers (size, rotation, etc)
    ↓
Clicks "Download as PNG"
    ↓
Enters name + optional note
    ↓
Clicks "Submit to Wall"
    ↓
Netlify Function processes submission
    ↓
Saves to Supabase database
    ↓
Image displayed on Wall of Flowers
```

---

## 🚀 Deployment Steps

### Phase 1: Setup
1. Create GitHub repo
2. Create Netlify account
3. Create Supabase account
4. Connect repo to Netlify

### Phase 2: Database
1. Create `arrangements` table in Supabase
2. Set up public access (for reads)
3. Create service role key for writes

### Phase 3: Backend
1. Create Netlify Functions directory
2. Implement submission endpoint
3. Test locally with `netlify dev`

### Phase 4: Frontend
1. Create HTML/CSS/JS
2. Configure Fabric.js
3. Add flower library
4. Implement canvas logic
5. Add download/share functionality

### Phase 5: Deployment
1. Push to GitHub
2. Netlify auto-deploys
3. Configure environment variables
4. Test live submission

---

## 🎨 Customization Points

### Colors & Branding
- Update CSS variables in styles.css
- Change favicon, logo, title

### Flowers
- Add PNG files to assets/flowers/
- Update flower library in script.js
- Define categories, sizes, defaults

### Vase Image
- Replace assets/vase.png with your own
- Can have multiple backgrounds

---

## 🔐 Security Considerations

- Supabase RLS (Row Level Security) for database
- Validate input on backend
- Rate limiting on submissions
- Image storage with size limits
- CORS configuration for Netlify

---

## 📈 Future Enhancements

- [ ] User accounts & saved arrangements
- [ ] Share arrangements with unique URLs
- [ ] Like/heart submissions
- [ ] Comments on submissions
- [ ] Multiple vases/backgrounds
- [ ] Advanced brush tools
- [ ] Tutorials/guides
- [ ] Mobile app (React Native)

---

## 🐛 Common Issues & Solutions

### Images not loading?
- Check asset paths are relative
- Verify images exist in correct folder
- Check CORS settings

### Submission not working?
- Verify Netlify Functions deployed
- Check Supabase connection string
- Look at browser console for errors
- Verify database table permissions

### Canvas issues?
- Ensure Fabric.js library loads
- Check browser console for errors
- Test with different flowers

---

## 📚 Learning Resources

- Fabric.js Docs: http://fabricjs.com/
- Supabase Docs: https://supabase.com/docs
- Netlify Functions: https://www.netlify.com/products/functions/
- html2canvas: https://html2canvas.hertzen.com/

---

## 💬 Questions?

Refer back to this architecture guide when building. Each section has what you need to know!

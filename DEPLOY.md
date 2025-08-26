# 🚀 Deploy Luna AI Tracking Website

## Your Firebase Project: `lunaai-authentication`

### 🌐 Website URL After Deployment:
```
https://lunaai-authentication.web.app
```

## 📋 Quick Deployment Steps:

### 1. Install Firebase CLI
```bash
npm install -g firebase-tools
```

### 2. Login to Firebase
```bash
firebase login
```

### 3. Initialize Firebase Hosting
```bash
cd web_tracking
firebase init hosting
```

**Select these options:**
- Use existing project: `lunaai-authentication`
- Public directory: `.` (current directory)
- Configure as single-page app: `No`
- Set up automatic builds: `No`

### 4. Deploy to Firebase
```bash
firebase deploy
```

### 5. Your Website is Live! 🎉
Visit: `https://lunaai-authentication.web.app`

## 🔧 Manual Setup (Alternative):

### Option 1: Local Testing
```bash
cd web_tracking
python -m http.server 8000
```
Then visit: `http://localhost:8000`

### Option 2: GitHub Pages
1. Create a GitHub repository
2. Upload the `web_tracking` folder
3. Enable GitHub Pages in repository settings
4. Your URL will be: `https://yourusername.github.io/repositoryname`

## 📱 How It Works:

1. **Android App**: Automatically sends location to Firebase every 5-10 seconds
2. **Web Interface**: Reads location data from Firebase in real-time
3. **Live Updates**: Website automatically updates when device location changes

## 🔍 Testing:

1. Open the website: `https://lunaai-authentication.web.app`
2. Open your Luna AI app → Location Fragment
3. Grant location permission
4. Watch the website update in real-time!

## 🛠️ Troubleshooting:

- **Website not loading**: Check Firebase Hosting deployment
- **No location updates**: Verify Firebase Realtime Database rules
- **Permission errors**: Check location permissions in Android app

---
**Your tracking system is now ready!** 🌙

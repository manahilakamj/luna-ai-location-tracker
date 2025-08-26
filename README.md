# 🌙 Luna AI - Real-Time Location Tracking

A real-time location tracking web interface for the Luna AI companion app. This website displays the current location of your Luna AI device on an interactive Google Map with live updates from Firebase.

## 🚀 Features

- **Real-time Location Tracking**: Live updates from your Luna AI device
- **Interactive Google Maps**: Visual location display with custom markers
- **Firebase Integration**: Secure real-time data synchronization
- **Responsive Design**: Works on desktop, tablet, and mobile devices
- **Location Sharing**: Easy sharing of current location
- **Status Monitoring**: Real-time connection status

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Maps**: Google Maps JavaScript API
- **Database**: Firebase Realtime Database
- **Hosting**: Netlify (recommended) or Firebase Hosting

## 📱 Prerequisites

- Luna AI Android app with location tracking enabled
- Firebase project with Realtime Database
- Google Maps API key

## 🔧 Environment Variables

The following environment variables need to be set in Netlify:

- `FIREBASE_API_KEY`: Your Firebase API key
- `FIREBASE_AUTH_DOMAIN`: Your Firebase auth domain
- `FIREBASE_DATABASE_URL`: Your Firebase database URL
- `FIREBASE_PROJECT_ID`: Your Firebase project ID
- `FIREBASE_STORAGE_BUCKET`: Your Firebase storage bucket
- `FIREBASE_MESSAGING_SENDER_ID`: Your Firebase messaging sender ID
- `FIREBASE_APP_ID`: Your Firebase app ID
- `GOOGLE_MAPS_API_KEY`: Your Google Maps API key

## 🚀 Deployment

### Deploy to Netlify

1. **Fork/Clone this repository**
2. **Connect to Netlify**
3. **Set environment variables** in Netlify dashboard
4. **Deploy automatically**

### Deploy to Firebase Hosting

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

## 📊 Database Structure

```
luna_locations/
  └── current_location/
      ├── latitude: number
      ├── longitude: number
      ├── timestamp: string
      └── deviceName: string
```

## 🔒 Security

- Firebase security rules configured for public read/write (for testing)
- Environment variables protected from exposure
- API keys secured in Vercel environment

## 🌐 Live Demo

Visit the deployed website to see real-time location tracking in action!

## 📝 License

This project is part of the Luna AI companion app ecosystem.

## 🤝 Contributing

This is a private project for Luna AI. For issues or questions, please contact the development team.

---

**Built with ❤️ for Luna AI**

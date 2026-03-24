# Firebase Setup Instructions for Sarpras SKM App

## Prerequisites
- A Google account
- Basic knowledge of Firebase console

## Step 1: Create a Firebase Project

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project" or "Add project"
3. Enter your project name (e.g., "sarpras-skm")
4. Choose whether to enable Google Analytics (optional)
5. Click "Create project"

## Step 2: Enable Authentication

1. In your Firebase project, go to "Authentication" in the left sidebar
2. Click on the "Sign-in method" tab
3. Enable the following sign-in providers:
   - **Email/Password**: Click enable
   - **Google**: Click enable, enter your project name and support email

## Step 3: Set up Firestore Database

1. Go to "Firestore Database" in the left sidebar
2. Click "Create database"
3. Choose "Start in test mode" (you can change security rules later)
4. Select a location for your database (choose the closest to your users)
5. Click "Done"

## Step 4: Get Your Firebase Configuration

1. Go to "Project settings" (gear icon in the left sidebar)
2. Scroll down to "Your apps" section
3. Click on the "Web" icon (`</>`) to add a web app
4. Enter an app nickname (e.g., "Sarpras SKM Web App")
5. **Important**: Check "Also set up Firebase Hosting" if you plan to deploy online
6. Click "Register app"
7. Copy the Firebase configuration object - you'll need this next

## Step 5: Update the App Configuration

1. Open `sarpras-skm.html` in a text editor
2. Find the Firebase configuration section (around line 15-25)
3. Replace the placeholder values with your actual Firebase config:

```javascript
const firebaseConfig = {
    apiKey: "your-api-key-here",
    authDomain: "your-project-id.firebaseapp.com",
    projectId: "your-project-id",
    storageBucket: "your-project-id.appspot.com",
    messagingSenderId: "your-messaging-sender-id",
    appId: "your-app-id"
};
```

## Step 6: Set up Security Rules (Optional but Recommended)

For production use, update your Firestore security rules:

1. Go to "Firestore Database" > "Rules"
2. Replace the default rules with:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can only access their own data
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

## Step 7: Test the Integration

1. Open `sarpras-skm.html` in your browser
2. Try logging in with email/password or Google
3. Add some test data and verify it syncs to the cloud
4. Test offline functionality by going offline and making changes

## Features Included

### ✅ Real-time Synchronization
- All data changes sync automatically across devices
- Real-time updates when data changes on other devices

### ✅ Offline Support
- App works completely offline using localStorage
- Automatically syncs when connection is restored

### ✅ Firebase Authentication
- Email/password login
- Google Sign-In integration
- Secure user-specific data storage

### ✅ Automatic Backup
- All inventory, categories, and history data backed up to cloud
- Data persists across devices and sessions

### ✅ Network Status Monitoring
- Visual indicators for online/offline status
- Automatic sync when coming back online

## Troubleshooting

### App shows "Firebase not loaded" or "using offline mode"
- Check that your Firebase config is correctly updated
- Ensure you're not blocking Firebase domains in your network
- Try refreshing the page

### Authentication not working
- Verify your sign-in methods are enabled in Firebase Console
- Check that your domain is authorized (if using custom domain)

### Data not syncing
- Check Firestore security rules
- Ensure user is authenticated
- Check browser console for error messages

### Offline mode not working
- Clear browser cache and try again
- Check that localStorage is not disabled

## Security Notes

- The app uses user-specific data storage (`/users/{userId}/`)
- Each user can only access their own data
- Consider implementing additional security rules for production
- Never commit Firebase config with real credentials to version control

## Support

If you encounter issues:
1. Check the browser console for error messages
2. Verify your Firebase configuration
3. Ensure all required APIs are enabled
4. Test with a fresh Firebase project if needed

## Deployment (Optional)

To deploy online using Firebase Hosting:

1. Install Firebase CLI: `npm install -g firebase-tools`
2. Login: `firebase login`
3. Initialize hosting: `firebase init` (select Hosting)
4. Deploy: `firebase deploy`

Your app will be available at `https://your-project-id.web.app`
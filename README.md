# Ink & Insight - Modern Article Writing Platform

A full-stack article writing platform built with React 19, Tailwind CSS, and Firebase.

## Features

- **Google Authentication**: Secure login for readers, authors, and admins.
- **Real-time Articles**: Live updates using Firestore `onSnapshot`.
- **Admin Dashboard**: Analytics, user management, and article CRUD.
- **Markdown Support**: Write articles using Markdown syntax.
- **Responsive Design**: Fully mobile-friendly UI.
- **Auto-Seeding**: Automatically populates with sample data on first run.

## Tech Stack

- **Frontend**: React 19, Vite, Tailwind CSS, Framer Motion, Lucide React, Recharts.
- **Backend**: Firebase (Authentication, Firestore, Security Rules).
- **Language**: TypeScript.

## Getting Started Locally

1. **Clone the repository**:
   ```bash
   git clone <your-repo-url>
   cd ink-and-insight
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Set up Firebase**:
   - Create a project at [Firebase Console](https://console.firebase.google.com/).
   - Enable **Authentication** (Google Provider).
   - Enable **Cloud Firestore**.
   - Create a file named `src/lib/firebase-config.ts` and add your config:
     ```ts
     export const firebaseConfig = {
       apiKey: "YOUR_API_KEY",
       authDomain: "YOUR_AUTH_DOMAIN",
       projectId: "YOUR_PROJECT_ID",
       storageBucket: "YOUR_STORAGE_BUCKET",
       messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
       appId: "YOUR_APP_ID"
     };
     ```

4. **Run the development server**:
   ```bash
   npm run dev
   ```

5. **Deploy Security Rules**:
   Copy the contents of `firestore.rules` to the "Rules" tab in your Firebase Firestore console.

## Admin Access

To become an admin:
1. Sign in to the app once.
2. Go to your Firebase Console -> Firestore -> `users` collection.
3. Find your user document and change the `role` field to `"admin"`.

## License

MIT

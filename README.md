# deepsky-1

# DeeplySky Music Academy

DeeplySky Music Academy is a state-of-the-art, immersive web application designed to harmonize music education and technology. Built with a sleek, futuristic, glassmorphic UI, it supports both physical campus learning at Kayonza and a virtual classroom experience powered by interactive features.

## ✨ Features

- **Vibrant Futuristic Aesthetics**: A gorgeous dark-mode theme featuring HSL-curated color gradients, glassmorphism, subtle micro-animations, and dynamic visual bars.
- **Bilingual Interface**: Seamless translation toggle between **English (EN)** and **Kinyarwanda (RW)** across the entire application.
- **Interactive Music Visualizer**: Dynamic visualizer canvas backdrop and audio overlay elements to keep students engaged.
- **Dynamic Course Enrollment**: Integrates courses and tuition details on-the-fly, allowing prospective students to apply for any active course faculty.
- **Dual-Storage Backend**:
  - **IndexedDB**: Fully-functional local storage fallback for offline/local testing.
  - **Firebase Firestore/Auth**: Real-time cloud sync for production deployments.
- **Role-Based Portals**:
  - **Student Portal**: Manage enrollment, check tuition payments, view eligible lessons, play audio practice files, download resource books, and take AI-evaluated examinations.
  - **Admin Panel**: Complete admin interface (authenticated via Firebase or localized credentials) to manage active courses, upload syllabus files, register new students, and update enrollment status.

## 🛠️ Technology Stack

- **Frontend**: Semantic HTML5, Vanilla CSS3 (Custom Properties, Grid, Flexbox, Animations), Vanilla JavaScript (ES6+ Modules/Classes).
- **Backend/Storage**: Firebase Auth & Firestore, IndexedDB (via local DB provider wrapper).
- **Interactions**: HTML5 Audio API, Canvas API for animated background starfield/wave visualizers.

## 🚀 Getting Started

1. **Clone the repository**:
   ```bash
   git clone https://github.com/mushinzimanareuben/deepsky-1.git
   cd deepsky-1
   ```

2. **Configuration**:
   Open [js/firebase-config.js](file:///c:/deeplysky/js/firebase-config.js) and supply your Firebase project configuration:
   ```javascript
   const firebaseConfig = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_AUTH_DOMAIN",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_STORAGE_BUCKET",
     messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```
   *Note: If no configurations are specified, the app gracefully falls back to IndexedDB for fully functional local-only storage.*

3. **Run Locally**:
   You can serve the directory using any local web server. For example, using Python:
   ```bash
   python -m http.server 8080
   ```
   Then open `http://localhost:8080` in your web browser.

# deepskyacademy1
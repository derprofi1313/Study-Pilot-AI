# StudyPilot AI

**StudyPilot AI** is an intelligent, AI-powered learning coach designed to help high school students analyze their knowledge gaps, generate adaptive study plans, and visualize their progress. This project is a fully functional web application built from the ground up.

## ✨ Core Features

-   **Authentication**: Secure user registration and login using Firebase Authentication.
-   **User Profiles**: Users can manage their name, grade, and the subjects they are studying.
-   **Learning Analysis**: A simple form allows students to input a subject, a specific topic, their confidence level (1-5), and their last grade.
-   **AI-Generated Study Plans**: A Firebase Cloud Function is triggered on a new analysis, which calls the Google Gemini AI to generate a personalized, 30-minute study plan tailored to the student's needs.
-   **Interactive Plan Execution**: The daily study plan is displayed on the dashboard, where students can check off steps as they complete them.
-   **Progress Tracking**: A dedicated progress page visualizes the student's completed study plans per subject with progress bars and a history of topics studied.

## 🛠️ Tech Stack

-   **Frontend**: React (with Vite), Tailwind CSS
-   **Backend**: Firebase (Authentication, Firestore, Cloud Functions)
-   **AI**: Google Gemini Pro
-   **Hosting**: Firebase Hosting

## 🚀 Getting Started

To run this project locally, follow these steps:

### 1. Clone the repository

```bash
git clone <repository-url>
cd studypilot-ai
```

### 2. Install Dependencies

Install the dependencies for both the frontend application and the backend Cloud Functions.

```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd functions
npm install
cd ..
```

### 3. Configure Environment Variables

This project requires API keys for both Firebase (frontend) and the Google AI (backend).

**For the Frontend:**

1.  Create a Firebase project at [firebase.google.com](https://firebase.google.com/).
2.  In your Firebase project settings, find your web app's configuration credentials.
3.  Copy the `.env.example` file to a new file named `.env.local`:
    ```bash
    cp .env.example .env.local
    ```
4.  Open `.env.local` and replace the placeholder values with your actual Firebase credentials.

**For the Backend (Firebase Function):**

1.  Obtain an API key for the Gemini API from [Google AI Studio](https://ai.google.dev/).
2.  You need to set this key as an environment variable for your Firebase Function. This is done securely when you deploy the function. **Do not hardcode the key in `functions/index.js`**.
3.  Set the environment variable using the Firebase CLI:
    ```bash
    firebase functions:config:set gemini.api_key="YOUR_GEMINI_API_KEY"
    ```
    The `functions/index.js` file is already configured to read this key.

### 4. Run the Development Server

Start the local Vite development server to view the application.

```bash
npm run dev
```

The application should now be running on `http://localhost:5173`.

### 5. Deploy to Firebase

To deploy the application and the Cloud Functions to Firebase, use the Firebase CLI:

```bash
firebase deploy
```

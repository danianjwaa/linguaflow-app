# LinguaFlow — English learning web app

## Run locally
Open `index.html` in a modern browser. An internet connection is needed for the Google Fonts import; the app itself runs without a backend.

## Included
- Responsive English-language dashboard
- Beginner, Intermediate, and Advanced lesson paths
- Lesson notes and completion tracking
- Mixed-level multiple-choice quiz with instant feedback and scoring
- Local progress dashboard
- Demo sign-in/create-profile interface

## Important before public launch
The sign-in in this starter project is a **local demo only**. It is not secure authentication: it stores profile and progress in the current browser's localStorage, has no password verification, and does not sync across devices. Do not collect real passwords or personal information with this demo.

For a real public multi-user app:
1. Create a project with Supabase (or Firebase).
2. Add real email/password authentication and a database table for user progress.
3. Replace the demo auth/localStorage logic in `index.html` with the provider's client SDK and secure row-level access rules.
4. Deploy the static site to Vercel or Netlify. Import this folder/repository and use the default static build settings (no build command; publish the project root).
5. Test sign-up, sign-in, progress persistence, and mobile layouts before sharing the URL.

## Deploy quickly (front-end demo)
- Vercel: https://vercel.com/ — create a project and import the repository containing `index.html`.
- Netlify: https://www.netlify.com/ — drag the project folder into Netlify Drop, or connect a Git repository.

The deployed demo URL will be public. Because authentication is only a local demo, users on different devices will not have separate secure accounts until a backend is connected.

# FindIt — Lost Something? Let's Find It.

**Release:** Phase 1 – Local Demo Edition (Website + Android PWA + Android APK)  
**Architecture:** Zero-build HTML5 + CSS3 + ES6 Modules + Native Android WebViewAssetLoader Wrapper

## What's Included
- **Responsive Website & Android PWA** — Desktop top navigation & footer automatically adapt into a mobile-first bottom app bar and standalone PWA on Android.
- **Native Android APK Build via GitHub Actions** — Automatically packages the web app into `android/app/src/main/assets/www/` and builds a downloadable `.apk`.
- **100% Offline Local Demo (IndexedDB)** — Stores reports, compressed item photographs, demo user profiles, claims, saved listings, and status timelines directly on your device.
- **Phase 2 Supabase Ready** — Includes `SupabaseAdapter` interface in `db.js`, `.env.example`, and complete SQL tables + Row Level Security policies in `supabase-schema.sql`.

## Deploying on GitHub Pages
1. Open repository **Settings → Pages**.
2. Under **Build and deployment → Source**, select **Deploy from a branch**.
3. Choose branch `main` and folder `/ (root)`, then tap **Save**.
4. Open `https://<your-username>.github.io/FindIt/`.

## Building the Android APK
1. Open the **Actions** tab in your GitHub repository.
2. Wait for **Build FindIt Android APK** to complete with a green checkmark.
3. Open the run, scroll to **Artifacts**, and download **FindIt-Android-APK**.

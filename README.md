# Fun With Study — Starter App

A mobile-first, installable PWA starter for the Fun With Study concept.

## Run locally
You need Python 3 installed. From this folder run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

You can also use VS Code Live Server or deploy the folder to a static web host with HTTPS.

## Included in this starter
- Responsive mobile/desktop layout
- Home feed with local demo posts and likes
- Study timer with 15/25/45/60-minute presets
- To-do list for the current browser session
- Group discovery/create preview
- Chat screen placeholder
- Profile screen and app-share action
- English/Bangla/Banglish UI language toggle (initial interface labels)
- PWA manifest and basic service worker

## Important limitations
This is a working frontend prototype, not yet a live global social network.
Posts, tasks and groups currently live only in page memory and are not synchronized between devices.
Online accounts, real friend requests, group membership, media uploads, real-time messaging, push reminders, AI, quizzes, rankings, and moderation require backend services and configuration.

## Production backend plan
Use Supabase:
1. Create a Supabase project.
2. Configure Auth providers and email verification.
3. Create PostgreSQL tables for profiles, posts, comments, reactions, friendships, groups, group_members, conversations, messages, tasks, study_sessions, quizzes, quiz_attempts, reports, and notifications.
4. Enable Row Level Security on every user-data table.
5. Create storage buckets for avatars, post-media, group-media, and learning-resources with access policies.
6. Add server-side functions for AI calls, moderation, notification delivery, and share/referral handling.
7. Configure Supabase URL and anon key in environment variables for the production frontend. Never put service-role keys or AI secrets in browser code.
8. Add realtime subscriptions for messages and group activity.
9. Test authorization, upload limits, abuse reporting, account deletion, and cross-device synchronization.

## Android packaging
This PWA can be wrapped using Capacitor after the production web app is ready. Configure Android permissions for notifications, camera, microphone, and file selection only when those features are implemented and needed.

## Before public launch
- Add a real privacy policy and terms.
- Add age-appropriate safety protections and moderation.
- Add rate limits and upload quotas.
- Test on real Android devices and multiple browsers.
- Configure HTTPS, backups, monitoring, and error reporting.


## Build an Android APK using only an Android phone

This project includes a GitHub Actions workflow to build a debug APK in the cloud. You do not need Android Studio on your phone.

1. Create/sign in to a GitHub account in Chrome.
2. Create a new **private** repository named `fun-with-study`.
3. Upload the extracted project files and folders to the repository. Make sure `.github/workflows/build-apk.yml`, `package.json`, and `capacitor.config.json` are included.
4. Open the repository's **Actions** tab.
5. If GitHub asks, enable Actions for the repository.
6. Select **Build Fun With Study APK** → **Run workflow** → **Run workflow**.
7. Wait for the workflow to finish with a green check.
8. Open the completed workflow run, find **Artifacts**, and download `fun-with-study-debug-apk`.
9. Extract the downloaded artifact ZIP. It contains `app-debug.apk`.
10. Tap the APK to install. Android may ask you to allow Chrome or Files to install unknown apps. Only allow this for the APK you built from your own repository, then turn the permission off again afterward.

The first build may take several minutes. This is a debug/test APK, not a Play Store release.

If the workflow fails, open the failed run and share a screenshot of the red error section. Do not share passwords, access tokens, or secret keys.

Note: The APK wraps the current frontend prototype. It does not magically add online accounts, live chat, cloud-synced groups, media uploads, AI, or quizzes. Those features still need backend implementation and testing.

# ScrollMate

## Build the APK (GitHub, no Android Studio)
1. Create an empty GitHub repo.
2. In this folder: `git init`, `git add .`, `git commit -m v1`, `git branch -M main`, `git remote add origin <url>`, `git push -u origin main`
3. Repo > Actions > APK > latest run > download the **ScrollMate** artifact, unzip, install `app-debug.apk`.

Or open the folder in Android Studio and use Build > Build APK.

## Use
Open ScrollMate > Enable service > Show overlay > open a Mihon chapter > ▶.
⠿ drags, ▾ expands, ✕ closes.

## Troubleshooting
- Greyed-out service: App info > ⋮ > Allow restricted settings.
- Mihon menu opens instead of scrolling: raise swipe distance.
- "Open Mihon first": forks use other package names; turn off "Only in Mihon".
- Service stops by itself: exempt ScrollMate from battery optimisation.

## Notes
- Android gestures move in steps, so very slow speeds are not perfectly smooth.
- Very high speeds are capped by the minimum 100 ms swipe.
- A touch during a swipe pauses; touches between swipes may not. No auto-resume.

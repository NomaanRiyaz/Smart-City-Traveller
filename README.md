# Smart City Traveller

Short description
-----------------
Smart City Traveller is an Android application project (Gradle-based). This repository contains the Android app source and Gradle build files.

Prerequisites
-------------
- Java JDK 11 or later
- Android Studio (recommended) with matching Android SDKs
- Git (to clone/push) — on Windows, install Git for Windows: https://git-scm.com/download/win
- (Optional) GitHub CLI (`gh`) for creating repos from the terminal: https://cli.github.com/

Run locally (Android Studio)
---------------------------
1. Open Android Studio -> File -> Open -> select the project root folder.
2. Let Android Studio sync Gradle and download required SDKs.
3. Select a device or emulator and click Run (the green ▶ button) to install and run the app.

Build from command line
-----------------------
Windows (PowerShell or CMD):

1. Open terminal in the project root.
2. Build debug APK:

   `./gradlew.bat assembleDebug` (or `gradlew.bat assembleDebug` in PowerShell/CMD)

3. The generated APK will be in `app/build/outputs/apk/debug/`.

Run tests
---------
- Unit tests: `./gradlew.bat test`
- Instrumented tests (on device/emulator): `./gradlew.bat connectedAndroidTest`

How to push this project to GitHub
---------------------------------
If you want me to push this repository to your GitHub, follow these steps (or provide the repository URL and confirm and I can run them for you once `git` is available):

1. Install Git and configure your name/email:
   - `git config --global user.name "Your Name"`
   - `git config --global user.email "you@example.com"`

2. Initialize (if not already):
   - `git init`
   - `git add .`
   - `git commit -m "Initial commit"`

3. Create a repository on GitHub:
   - Using GitHub web UI: create a new repo (public or private) and copy the remote URL.
   - Or using GitHub CLI: `gh repo create <repo-name> --public --source=. --remote=origin --push`

4. Add remote and push (if created via web UI):
   - `git remote add origin https://github.com/<your-username>/<repo-name>.git`
   - `git branch -M main`
   - `git push -u origin main`

Notes and next steps
--------------------
- I detected that `git` is not available in the environment I can access, so I couldn't push the project myself.
- If you want, I can run the git commands for you after you install Git and either:
  - provide me the remote repository URL and confirm you want me to push, or
  - authorize using `gh auth login` and I can create and push the repo for you.

Contributing
------------
Contributions are welcome. Add feature branches and open pull requests. Consider adding a `CONTRIBUTING.md` and `LICENSE` if needed.

---
*Created by GitHub Copilot*
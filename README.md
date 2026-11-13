# Graaho International Growth OS — v2.0

A single-user, Android-first, offline-capable personal business-development workspace focused on US-market prospecting for Graaho Technologies.

## Included modules
- Dashboard: target accounts, pipeline, won revenue, due tasks, recent activity and quick actions.
- Accounts & Leads: company profile, firmographics, contact, service fit, source, status, next action and transparent rule-based lead score.
- Sales Pipeline: New → Contacted → Discovery → Qualified → Proposal → Negotiation → Won/Lost; deal value, probability, close date and next step.
- Tasks & Follow-ups: due dates, priority, overdue state and completion.
- Outreach Studio: email / LinkedIn draft helper, copy-to-clipboard, manually logged activities and suggested touch cadence.
- Account Research Desk: research worksheet, evidence URLs, buying triggers, pain hypotheses and structured external-AI prompts.
- Meetings & Notes: discovery notes, attendees, requirements, objections and next steps.
- Proposals: status, estimated value, due date and proposal structure.
- Services Catalogue: prospecting-level service descriptions; verify exact scope internally.
- Reports: pipeline snapshot, activity quality and CEO weekly update.
- Data & Settings: JSON backup/restore, CSV exports, workspace settings and reset.

## Important limitations
- Data is stored in browser/app local storage on this device. It is not synced to a server or shared with Graaho systems.
- No automatic company web research, AI generation, email/LinkedIn sending, CRM sync, cloud backup or guaranteed background reminders.
- Outreach drafts and AI prompts are templates. Paste them into an AI assistant or email client you are authorized to use.
- Lead score is a heuristic for prioritization, not a conversion prediction.
- Demo records are not included; begin with verified data.
- Keep confidential company/client information out unless you have explicit authorization.

## GitHub Pages hosting
1. Create a new GitHub repository. Upload all files/folders from this project (including hidden `.github` folder).
2. Push to `main`.
3. Open repository **Settings → Pages**. Set source to **GitHub Actions**.
4. The workflow `.github/workflows/Pages.yml` deploys the `www/` folder. Your public site will appear at `https://YOUR-USERNAME.github.io/REPOSITORY/`.
5. The app works offline after first successful load, using its service worker. Browser local data remains on the device.

## Build Android APK with GitHub Actions
Workflow file: `.github/workflows/Android.yml`. If your repo already has differently named workflow files (e.g. `android-apk.yml`), delete them so only `Android.yml` and `Pages.yml` remain.
1. Push the project to GitHub with Actions enabled.
2. Open **Actions → Build Android APK → Run workflow** (or push a change to `www/`).
3. Wait for the workflow to complete.
4. Open the successful workflow run, scroll to **Artifacts**, download `graaho-growth-os-debug-apk`, unzip it, and install the APK on your Android phone. Allow installation from your browser/files app if Android asks.
5. The included workflow creates a **debug APK** for personal testing. For Play Store or broad distribution, configure a secure release signing key and a release build. Never commit keystores or passwords.

## Local Android build (optional)
Requires Node.js 22, JDK 21 and Android Studio / Android SDK:
```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```
APK output: `android/app/build/outputs/apk/debug/app-debug.apk`

## Data backup
Go to **Data & Settings → Download full JSON backup** regularly. Import the JSON on the same or another device to restore. Export accounts and KPI CSV for spreadsheets.

## Versioning / update note
For a future release, preserve the same Android `appId` (`com.naimur.graahogrowthos`) and signing key. Changing either may prevent installing an update over the previous app.

## Sources used for workflow design
- HubSpot prospecting process: https://blog.hubspot.com/sales/prospecting-process
- HubSpot prospecting strategy: https://blog.hubspot.com/sales/prospecting-strategy
- FTC CAN-SPAM guidance: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- GitHub Pages Actions publishing: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
- Capacitor getting started: https://capacitorjs.com/docs/getting-started

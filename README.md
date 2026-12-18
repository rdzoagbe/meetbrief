# MeetBrief

Personal PWA for client discovery meetings: live notes, question checklist, client recap and internal project brief.

App: https://rdzoagbe.github.io/meetbrief/

This repo holds the app code only. Meeting notes are stored in the private repo `meetbrief-data`, never here.

## Install on the phone
1. Open https://rdzoagbe.github.io/meetbrief/ in Chrome on the Samsung.
2. Chrome menu > "Add to Home screen" / "Install app".
3. Allow the microphone when asked.

## One-time setup in the app (Settings)
1. **Claude API key**: console.anthropic.com > API keys > Create key. Set a monthly spend limit there.
2. **GitHub token** (username and repo are already filled in):
   - GitHub > profile picture > Settings > Developer settings > Personal access tokens > Fine-grained tokens > Generate new token.
   - Repository access: **Only select repositories** > `meetbrief-data`.
   - Permissions > Repository permissions > **Contents: Read and write**. Nothing else.
   - Copy the token (starts with `github_pat_`), paste it in the app, tap "Save and test connection".
   The app refuses to save to a public repo.

## In a meeting
1. New client meeting > pick the template > edit the questions > Start.
2. Read the consent sentence to the client, tick "The client agreed".
3. Start listening. Tick questions as you go. Keep the screen on.
4. Create recap and brief. Read it, then Share the client recap. The meeting is saved to `meetbrief-data`.

## Privacy
- No audio file is ever created. Speech is turned into text live by Chrome's speech service.
- Text is sent to the Claude API only when you tap "Create recap and brief".
- Meetings are kept in the phone's browser storage and in the private `meetbrief-data` repo.
- Delete a client's meeting when the project is finished and you no longer need it.
- Lost phone: revoke the GitHub token and the Claude API key.

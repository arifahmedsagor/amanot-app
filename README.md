# Amanot: phone backup app (UI design)

**Amanot** (আমানত, "something kept safe in trust") is a mobile app design for backing up a phone's photos, videos, documents and audio to Google Drive, and restoring them later.

> **Status:** UI/UX design prototype. These are designed screens built as static HTML. The working app is not built yet.

## Screens

| Sign in | Home | Scan & Select | Backup Progress |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/sign-in.png" width="200"> | <img src="screenshots/main.png" width="200"> | <img src="screenshots/scan-select.png" width="200"> | <img src="screenshots/backup-progress.png" width="200"> |

| Backup Setup | Restore | Clean | Settings |
|:---:|:---:|:---:|:---:|
| <img src="screenshots/backup-setup.png" width="200"> | <img src="screenshots/restore.png" width="200"> | <img src="screenshots/clean.png" width="200"> | <img src="screenshots/settings.png" width="200"> |

## What the app does
- **Sign in** with Google, so backups go to the user's own Google Drive.
- **Scan & Select**: choose whole categories (photos, videos, documents, audio) or pick files one by one.
- **Backup Setup**: name the backup and choose how files are organised.
- **Backup Progress**: files are zipped, encrypted and uploaded. The backup keeps running in the background and resumes if it is interrupted.
- **Restore**: bring a backup back onto the phone.
- **Clean**: free up space by compressing files and finding duplicates.

## Design
- Screen size: 390 × 844 (modern phone)
- Font: [Outfit](https://fonts.google.com/specimen/Outfit)
- Main colour: `#2F6BFF` on a light `#F4F6FB` background, with soft pastel cards

## Files
- `screens/`: each screen as a standalone HTML page. Open one in a browser to view it.
- `screenshots/`: PNG images of every screen.

## Designer
**Arif Ahmed Sagor**, UI/UX designer · [arifahmedsagor.web.app](https://arifahmedsagor.web.app)

Feedback and ideas are welcome. Open an issue.

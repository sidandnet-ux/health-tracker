
# MyLife Tracker

A private, offline-first wellness PWA.

## Features
- Password-protected encrypted health journal
- AES-256-GCM encryption
- PBKDF2 password key derivation
- Daily food and nutrition tracking
- Mood and health journal
- Weight, sleep and exercise tracking
- Encrypted backup and restore
- Offline support

## Deploy using GitHub Pages

1. Upload all project files to the root of your repository.
2. Open Settings > Pages.
3. Select Deploy from a branch.
4. Select main and /(root).
5. Save and wait for deployment.

## Security

- Passwords are not stored.
- Health records are encrypted before storage.
- Encryption keys are kept in memory only while unlocked.
- Backups are encrypted and require the original password.

Use a strong unique password. If it is lost, the vault cannot be recovered without a working backup and its password.

## Important

This is a client-side application. GitHub Pages does not provide
server-side authentication or cloud synchronization.
Use a trusted device and keep encrypted backups.

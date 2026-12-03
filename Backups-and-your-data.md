# Backups and your data

## Where your log lives

Everything is stored in your browser's **IndexedDB** on this device. Nothing is sent to GitHub, which only hosts the app's files, or anywhere else. There's no account and no sync.

That means:

- your log doesn't appear on another phone or browser by itself,
- **clearing site data or browsing history for the site deletes your log**,
- on some phones, removing the home-screen app also removes its data.

The colour theme and the language are saved on the device too, but they are not part of backups, so set them again on a new device.

The status in the header reads **Saved on this device** after each save. **Settings → Your data** shows how many sessions, custom workouts and body entries are stored, and whether the browser agreed to keep the app's storage.

## Exporting a backup

**Settings → Data & Backups → Export app data (.json)** saves one file with your sessions, body weight, custom workouts, schedules, schedule progress, drafts and preferences. Keep it somewhere safe, such as a cloud drive or email to yourself.

Once you've logged three sessions, Today reminds you to back up after 30 days, or after 14 if the browser hasn't promised to keep your data. An in-progress workout never blocks an export.

## Restoring or moving to a new device

1. On the new device, open the app and go to **Settings → Data & Backups**. On a brand-new profile, the welcome's plan screen has a **Restore a backup** link that takes you there.
2. Under **Restore a backup**, choose the file or paste its contents.
3. Pick an **Import mode**:
   - **Merge with existing data** combines records by ID. Incoming records replace matching ones, and everything else is kept.
   - **Replace all local app data** deletes local records that aren't in the backup.
4. Tap **Review and import backup**.

With **Replace**, the first press doesn't import anything. It says how much is on this device now and changes the button to **Replace all data**. Press it again to go ahead. Changing the import mode cancels it.

The whole file is checked before anything is saved. If it's invalid, nothing changes. Backups from every version of the app (v1 to v4) can be imported, and no network connection is needed.

## If saving fails

If the save status shows an error, keep the tab open and use **Export unsaved backup** before reloading. You can restore that file afterwards.

## Privacy

The app has no analytics, tracking or ads, and your training data never leaves the device. Besides the app's own files from GitHub Pages, the only outside request is for the Instrument Sans font from Google Fonts. Exercise video links open YouTube only when you tap one.

For the file format itself, see [[Backup format]].
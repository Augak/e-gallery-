# E-Gallery

E-Gallery is a lightweight event-album organizer for one browser and one device. Create named albums for occasions, add photos, write captions, and export an album archive to share or store elsewhere.

## What works

- Create and switch between named event albums.
- Add multiple local image files to the selected album.
- Add and edit captions; remove photos or delete an album.
- Search filenames and captions within the selected album.
- Export an individual album as a portable JSON archive.
- Import a previously exported archive.
- Store albums and images in IndexedDB on the current browser.

## Run locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000 in a modern browser.

## Vercel deployment

This is a static browser application. Import the repository into Vercel, choose the **Other** framework preset, leave the build command empty, and use the repository root as the output directory. It needs no environment variables or server functions.

## Important sharing model

Export creates a file that can be transferred manually. It does not upload photos, create a public link, synchronize devices or provide real-time collaboration. Anyone receiving an exported archive can access the photos inside it. Share archives only with intended recipients.

## Storage and privacy

All working data stays in the browser's IndexedDB storage. There is no login, analytics, tracking or remote upload. Browser storage may be cleared or evicted; keep exported backups. The app is not a substitute for a permanent photo backup.

## Manual test checklist

1. Create two differently named albums and switch between them.
2. Add images to each album and confirm they remain separated.
3. Edit a caption and search for it.
4. Export one album, delete it, and import the archive.
5. Confirm the restored album contains the expected images and captions.
6. Delete one photo and one album; reload and verify the changes.

## Maintainer

Kastine Augak

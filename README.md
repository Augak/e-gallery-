<p align="center">
  <img src="assets/readme-banner.svg" alt="Decorative E-Gallery event-album banner" width="100%">
</p>

<h1 align="center">E-Gallery</h1>

<p align="center">A small, private-by-default place to sort event photos into albums on one browser and device.</p>

<p align="center">
  <img alt="Vanilla JavaScript" src="https://img.shields.io/badge/JavaScript-browser-F7DF1E?logo=javascript&logoColor=222222">
  <img alt="IndexedDB" src="https://img.shields.io/badge/Storage-IndexedDB-7257A8">
  <img alt="Static app" src="https://img.shields.io/badge/Deploy-static-477A5B">
</p>

## Made for small collections

Create a named album for an occasion, add local photos, and keep captions with them. E-Gallery is plain HTML, CSS, and JavaScript; it stores working data in the current browser's IndexedDB and needs no account or server.

### What works today

- Create, select, and delete named event albums, with an optional event date.
- Add multiple image files from your device to the selected album.
- Edit captions, search filenames and captions, and remove individual photos.
- Export an album as a JSON archive and import an archive later.
- Keep separate albums in the current browser's IndexedDB.

## Run locally

From the repository folder, start any static file server. For example:

```sh
python3 -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000) in a modern browser. There is no package install, build step, environment file, or server-side function.

## Storage and sharing: read this first

- Albums and image data are stored in the current browser on the current device. They do not sync to another browser or device.
- Export creates a file for you to transfer; it does not create a hosted link or upload photos automatically.
- Anyone you give an exported archive to can access the photos inside it. Share it only with people you intend to.
- Browser storage can be cleared or evicted. Export backups you want to keep; this app is not a permanent photo-backup service.
- There is no login, analytics, tracking, or remote photo upload in this app.

## Manual smoke test

1. Create two albums with different names and switch between them.
2. Add images to both and check that each album shows only its own photos.
3. Edit a caption and search for it.
4. Export an album, remove it, then import the archive and check its photos and captions.
5. Delete one photo and one album; reload to check that the remaining changes persist.

## Deployment

This is a static browser app. To deploy on Vercel, import the repository, select the **Other** framework preset, leave the build command empty, and set the repository root as the output directory.

## Maintainer

Kastine Augak

No license file is included in the repository; no additional reuse license is implied here.

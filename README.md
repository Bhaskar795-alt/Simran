# 🎀 Happy Birthday Simran: Birthday Website

Pure HTML, CSS and JavaScript. No build step, no paid APIs.

```
simran-birthday/
├── index.html
├── css/style.css
├── js/script.js      ← settings are at the top
├── photos/           ← put Simran's photos here
└── music/            ← optional mp3 here
```

## 1. Test on your computer
Double-click `index.html`. That's it.

## 2. Add photos (permanent)
1. Copy photos into `photos/` (e.g. `1.jpg`, `2.jpg`). Keep each under ~500 KB for fast loading.
2. Open `js/script.js` and edit `CONFIG.photos`:
   ```js
   photos: [
     { src: "photos/1.jpg" },
     { src: "photos/2.jpg" }
   ]
   ```
The "Add Photos" button on the page is only a preview on that one device. Use the steps above so everyone sees the photos.

## 3. Music
By default a Happy Birthday tune plays (starts only after a tap). For your own song, put the file in `music/` and set `musicFile: "music/birthday.mp3"` in `js/script.js`.

## 4. Deploy free on GitHub Pages
1. Create a GitHub account and click **New repository** (name it e.g. `simran-birthday`, set Public).
2. Click **uploading an existing file**, drag in everything from this folder (keep the folders), then **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select **main** and **/(root)**, then **Save**.
4. After 1 to 2 minutes your link is ready:
   `https://YOUR-USERNAME.github.io/simran-birthday/`
5. Send the link to Simran on WhatsApp on 27 December 🎂

## Change the message
Letter and gift texts are in `index.html`. Birthday date is `month` and `day` at the top of `js/script.js`.

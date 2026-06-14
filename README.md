# Prabhat English Secondary School — Website

## Folder Structure
```
prabhat-school/
├── index.html              ← Main website (do not edit)
├── css/
│   └── style.css           ← All design styles (do not edit)
├── js/
│   ├── notices.js          ← ✏️ EDIT to update notices & ticker
│   ├── staff.js            ← ✏️ EDIT to update staff directory
│   ├── gallery.js          ← ✏️ EDIT to add/remove gallery photos
│   └── main.js             ← Site logic (do not edit)
├── images/
│   ├── logo.png            ← School logo
│   ├── staff/              ← ✏️ Upload staff photos here
│   └── gallery/            ← ✏️ Upload gallery photos here
└── downloads/
    └── admission-form.pdf  ← ✏️ Replace with real admission PDF
```

---

## How to Update Notices / Ticker
1. Open `js/notices.js` in any text editor (Notepad is fine)
2. Edit the text inside the quotes
3. Save the file
4. Upload to GitHub → site updates automatically

---

## How to Add a Staff Photo
1. Name the photo file exactly as listed in `js/staff.js` (e.g. `principal.jpg`)
2. Upload it to the `images/staff/` folder on GitHub
3. The site will show the real photo automatically

---

## How to Add Gallery Photos
1. Upload the photo to `images/gallery/` folder on GitHub
2. Open `js/gallery.js` and add a new entry:
   ```js
   {
     photo: "images/gallery/your-photo-name.jpg",
     caption: "Your Caption Here",
     tall: false
   },
   ```
3. Save and the gallery updates automatically

---

## How to Update the Admission PDF
1. Export your form as PDF, name it exactly: `admission-form.pdf`
2. Upload it to the `downloads/` folder on GitHub (replace the old file)
3. Done — the download button will serve the new file

---

## Deploying on Netlify (first time)
1. Go to github.com → Create a free account
2. Create a new repository called `prabhat-school`
3. Upload all files (drag and drop the entire folder)
4. Go to netlify.com → New site from Git → Connect GitHub → Select repo
5. Click Deploy — your site is live!

## Updating the Site After First Deploy
1. Go to your GitHub repository
2. Navigate to the file you want to change
3. Click the ✏️ pencil icon → edit → commit changes
4. Netlify redeploys automatically within 30 seconds

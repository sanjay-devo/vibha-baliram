# Wedding photo gallery

One folder per category:

| Folder | Shows on the website as |
| --- | --- |
| `haldi-mati-mangal/` | Haldi & Mati Mangal |
| `pritibhoj/` | Pritibhoj |
| `tilak/` | Tilak |
| `wedding/` | Wedding |
| `vidaai/` | Vidaai |

How to add photos:
1. Upload the photos (JPG/WEBP, ideally under 500 KB each) into the right folder, e.g. `gallery/wedding/1.jpg`.
2. In `index.html`, find `galleryCategories` in `CONFIG` and list the file names, e.g.
   `{ id: "wedding", ..., photos: ["1.jpg", "2.jpg", { file: "3.jpg", caption: "Pheras" }] }`
3. The first photo becomes the category cover. Empty categories show "Photos coming soon" cards.

# carmelarkin.com

Carmel's personal website.

## How to edit

### Add photos
1. Put your photos in the `img/` folder
2. Name them to match the placeholders (e.g., `placeholder-mt-hamilton.jpg`)
3. Or update the `src="..."` in `index.html` to match your filenames

### Add map pins
Edit `pins.js`:
- **Visited places:** Add to the `visitedPins` array
- **Favorite places:** Add to `favoritePins` (includes a memory, and an optional `photo: "img/your-photo.jpg"`)
- **Want to visit:** Add to `wantToVisitPins`

Each pin needs: `{ name: "Place Name", lat: 37.0, lng: -122.0 }`

### Add YouTube videos
In `index.html`, find the `video-slot` divs and replace with:
```html
<div class="video-slot">
  <iframe src="https://www.youtube.com/embed/VIDEO_ID" allowfullscreen></iframe>
</div>
```

### Update fun facts
Search for `<!-- TODO: Carmel to fill in -->` in `index.html` and replace the text.

## How to redeploy
```bash
cd ~/Documents/carmelarkin.com
netlify deploy --prod
```
Or just push to git if connected to Netlify via GitHub.

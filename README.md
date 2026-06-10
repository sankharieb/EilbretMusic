# Artist Website README

This is a static artist website built with plain HTML, CSS, and JavaScript. There is no backend required right now.

## 1. How to open the website locally

1. Open the project folder: `C:\Users\michb\Documents\ElibretMusic`
2. Double-click `index.html`

You can also open `index.html` in any web browser by dragging the file into the browser window.

## 2. Which files to edit

- `index.html`
  Main content file. Update text, links, embeds, section content, and HTML TODO comments.
- `styles.css`
  Visual styling, colors, spacing, responsive layout, and animations.
- `script.js`
  Mobile menu behavior, scroll reveal animations, and the placeholder form behavior.

## 3. Where to replace images

Current image areas are placeholders inside `index.html`.

- Hero image placeholder:
  Search for `Artist Background Image Placeholder`
- Gallery placeholders:
  Search for `Photo Placeholder`

Recommended workflow:

1. Create an `images` folder inside `C:\Users\michb\Documents\ElibretMusic`
2. Add image files there, for example:
   - `images/hero.jpg`
   - `images/gallery-01.jpg`
   - `images/gallery-02.jpg`
3. Replace placeholder blocks in `index.html` with real `<img>` tags

Example:

```html
<img src="images/hero.jpg" alt="Artist performing live">
```

If you want the current placeholder blocks to keep their styling, you can place the `<img>` inside the same card container and adjust CSS as needed.

## 4. How to update Spotify/YouTube embeds

### Spotify

1. Go to Spotify
2. Open the artist, album, single, or playlist
3. Use Spotify's Share or Embed option to copy the embed code
4. In `index.html`, search for `Spotify Embed Placeholder`
5. Replace that placeholder `<div>` with Spotify's `<iframe>` embed code

### Apple Music

1. Get the Apple Music embed code or link for the artist/release
2. In `index.html`, search for `Apple Music Embed Placeholder`
3. Replace that placeholder with the embed or link block

### YouTube video

1. Open the YouTube video you want to feature
2. Click Share, then Embed
3. Copy the `<iframe>` embed code
4. In `index.html`, search for `Featured Video Placeholder`
5. Replace that placeholder block with the YouTube embed

Example YouTube embed:

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Featured music video"
  frameborder="0"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  referrerpolicy="strict-origin-when-cross-origin"
  allowfullscreen
></iframe>
```

## 5. How to prepare the site for deployment

Before deployment:

1. Replace all placeholder text, images, links, and embeds in `index.html`
2. Replace the placeholder booking email with the real booking contact
3. Replace `#` social links with real profile URLs
4. Add real gallery images and confirm the file paths are correct
5. Test the site on desktop and mobile screen sizes
6. Confirm the contact form behavior you want

Because this is a static site, it can be deployed easily to services like:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages

Basic deployment checklist:

1. Make sure `index.html`, `styles.css`, `script.js`, and any image folders are in the project root
2. Upload the project files to your hosting provider
3. Set `index.html` as the main entry page if needed
4. Test all links, embeds, and images after deployment

## Quick content checklist

Search for these TODO items in `index.html`:

- Artist name
- Hero tagline
- Artist bio
- Music links
- YouTube video link
- Tour dates
- Gallery images
- Press quotes
- Booking email
- Social media links

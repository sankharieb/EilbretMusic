# Prelaunch Plan

Current status: approximately **80% complete**

Goal: move the Eilbret website from its current prelaunch state to a public launch-ready state without guesswork.

Immediate progress completed during this review:

- Browser-friendlier PNG favicon outputs were generated
- PNG social sharing image files were generated and wired into the site metadata
- Domain references remain aligned to `EilbretMusic.com`

This plan is organized into four groups:

- A. Artist Assets Required
- B. Technical Tasks Remaining
- C. Deployment Tasks
- D. Post-Launch Tasks

Each item includes:

- Estimated effort
- Blocking or non-blocking
- Recommended order

## A. Artist Assets Required

These items require direct artist or team input before the public launch can be considered complete.

### A1. Final booking email

- Description: Confirm the real public booking/contact email that should replace `booking@eilbretmusic.com`
- Estimated effort: 5 to 15 minutes once provided
- Blocking: **Blocking**
- Recommended order: **1**
- Why it matters: The contact form fallback already works, but it currently points to a temporary placeholder

### A2. Final hero portrait

- Description: Provide the approved professional portrait for the hero section
- Estimated effort: 15 to 30 minutes to swap in once approved image is received
- Blocking: **Blocking**
- Recommended order: **2**
- Why it matters: The hero image is one of the most visible parts of the site and is still a placeholder

### A3. Final gallery images

- Description: Provide approved gallery photos with usage approval and any needed credits
- Estimated effort: 30 to 60 minutes to place and test
- Blocking: **Blocking**
- Recommended order: **3**
- Why it matters: The gallery is currently all placeholder tiles

### A4. Final streaming links

- Description: Provide Spotify, Apple Music, and YouTube Music destination links or embeds
- Estimated effort: 20 to 45 minutes to place and test
- Blocking: **Blocking**
- Recommended order: **4**
- Why it matters: Music discovery is a core purpose of the site

### A5. Featured video link

- Description: Provide the approved featured YouTube or Vimeo video
- Estimated effort: 10 to 20 minutes to embed and test
- Blocking: **Blocking**
- Recommended order: **5**
- Why it matters: The video section is public-facing and currently in a coming-soon state

### A6. Press quotes or press decision

- Description: Provide approved quotes, publication names, and links, or confirm that the section should be hidden at launch
- Estimated effort: 15 to 30 minutes
- Blocking: **Blocking**
- Recommended order: **6**
- Why it matters: The section should not go live with generic placeholder editorial text if no real press exists

### A7. Social share artwork approval

- Description: Provide or approve final social preview artwork based on the portrait and brand direction
- Estimated effort: 30 to 90 minutes depending on asset prep
- Blocking: **Blocking**
- Recommended order: **7**
- Why it matters: The current Open Graph and social images are branded placeholders only

### A8. Tour section decision

- Description: Confirm whether the current "No Dates Announced" message should remain, or whether the section should be simplified further
- Estimated effort: 5 to 10 minutes
- Blocking: **Non-blocking**
- Recommended order: **8**
- Why it matters: This is mostly a presentation choice, not a hard technical blocker

## B. Technical Tasks Remaining

These are the remaining implementation or QA tasks that can be completed once the required inputs are available.

### B1. Replace temporary booking email in the contact form and contact copy

- Description: Update the `mailto` fallback recipient and the visible contact text with the final booking email
- Estimated effort: 10 minutes
- Blocking: **Blocking**
- Recommended order: **9**

### B2. Replace hero placeholder with final portrait and alt text

- Description: Insert final hero image and make sure alt text accurately describes it
- Estimated effort: 20 minutes
- Blocking: **Blocking**
- Recommended order: **10**

### B3. Replace music coming-soon cards with real links or embeds

- Description: Update Spotify, Apple Music, and YouTube Music cards with final URLs or embedded players
- Estimated effort: 30 to 45 minutes
- Blocking: **Blocking**
- Recommended order: **11**

### B4. Replace featured video placeholder

- Description: Insert the official featured video embed and test mobile behavior
- Estimated effort: 15 to 25 minutes
- Blocking: **Blocking**
- Recommended order: **12**

### B5. Replace gallery placeholders with real images

- Description: Insert approved images, confirm sizing, and check mobile layout
- Estimated effort: 30 to 60 minutes
- Blocking: **Blocking**
- Recommended order: **13**

### B6. Replace or hide press section

- Description: Add real press quotes or remove/hide the section from the launch version
- Estimated effort: 15 to 30 minutes
- Blocking: **Blocking**
- Recommended order: **14**

### B7. Replace placeholder social preview assets with production-ready PNG or JPG versions

- Description: Replace the current PNG placeholder social assets with final approved branded artwork
- Estimated effort: 15 to 30 minutes once final artwork is approved
- Blocking: **Blocking**
- Recommended order: **15**
- Progress note: PNG placeholder versions now exist and are already wired into the site

### B8. Add browser-friendly favicon outputs if desired

- Description: Add `.png` and `.ico` favicon files for wider compatibility
- Estimated effort: 10 to 20 minutes for any remaining `.ico` addition
- Blocking: **Recommended but non-blocking**
- Recommended order: **16**
- Progress note: PNG favicon files and PNG Apple touch icon have already been added

### B9. Validate schema markup

- Description: Test the JSON-LD in Google Rich Results Test and adjust if needed
- Estimated effort: 15 to 25 minutes
- Blocking: **Recommended but non-blocking**
- Recommended order: **17**

### B10. Run mobile QA

- Description: Test the site on at least one iPhone-sized viewport and one Android-sized viewport
- Estimated effort: 20 to 30 minutes
- Blocking: **Blocking**
- Recommended order: **18**

### B11. Run cross-browser QA

- Description: Check Chrome, Safari, Firefox, and Edge for layout or compatibility issues
- Estimated effort: 30 to 45 minutes
- Blocking: **Blocking**
- Recommended order: **19**

### B12. Optimize final image files

- Description: Compress and resize hero, gallery, and sharing images before deployment
- Estimated effort: 20 to 45 minutes
- Blocking: **Blocking**
- Recommended order: **20**

### B13. Confirm production metadata asset references

- Description: Confirm Open Graph, Twitter image, canonical, sitemap, robots, and manifest references all align to `EilbretMusic.com`
- Estimated effort: Completed
- Blocking: **Non-blocking**
- Recommended order: **Completed**
- Progress note: Completed in the current codebase review

## C. Deployment Tasks

These tasks prepare the live release and should happen only after the required content and technical work is complete.

### C1. Confirm domain access

- Description: Confirm that `EilbretMusic.com` is accessible at the registrar and DNS can be updated
- Estimated effort: 10 to 20 minutes
- Blocking: **Blocking**
- Recommended order: **21**

### C2. Confirm hosting platform

- Description: Confirm Netlify or Vercel will be used and that account access is ready
- Estimated effort: 10 to 20 minutes
- Blocking: **Blocking**
- Recommended order: **22**

### C3. Deploy to a temporary preview URL

- Description: Upload the site and review the hosted preview version before connecting the real domain
- Estimated effort: 15 to 30 minutes
- Blocking: **Blocking**
- Recommended order: **23**

### C4. Verify metadata and assets on preview

- Description: Confirm that favicon, manifest, `robots.txt`, `sitemap.xml`, and metadata are all available on the hosted preview
- Estimated effort: 15 to 25 minutes
- Blocking: **Blocking**
- Recommended order: **24**

### C5. Connect the custom domain

- Description: Point `EilbretMusic.com` and optionally `www.EilbretMusic.com` to the host
- Estimated effort: 20 to 45 minutes plus DNS propagation time
- Blocking: **Blocking**
- Recommended order: **25**

### C6. Confirm HTTPS and canonical behavior

- Description: Verify SSL, domain redirects, and canonical consistency once the domain is live
- Estimated effort: 10 to 20 minutes
- Blocking: **Blocking**
- Recommended order: **26**

### C7. Final launch QA on production

- Description: Test the live domain on desktop and mobile, including links, embeds, metadata, and contact flow
- Estimated effort: 20 to 40 minutes
- Blocking: **Blocking**
- Recommended order: **27**

## D. Post-Launch Tasks

These are useful improvements after the site is live, but they should not delay launch.

### D1. Add analytics

- Description: Add privacy-aware analytics or reporting
- Estimated effort: 20 to 45 minutes
- Blocking: **Non-blocking**
- Recommended order: **After launch**

### D2. Expand schema

- Description: Add richer structured data once releases, videos, and press coverage exist
- Estimated effort: 20 to 40 minutes
- Blocking: **Non-blocking**
- Recommended order: **After launch**

### D3. Improve contact workflow

- Description: Replace the `mailto` fallback with a real hosted form provider
- Estimated effort: 30 to 60 minutes
- Blocking: **Non-blocking after launch, blocking only if the team wants a full contact form before launch**
- Recommended order: **Soon after launch**

### D4. Add mailing list integration

- Description: Add newsletter signup if the artist wants audience capture
- Estimated effort: 30 to 60 minutes
- Blocking: **Non-blocking**
- Recommended order: **After launch**

### D5. Add gallery enhancement

- Description: Add better gallery interactions such as lightbox behavior once final photography is stable
- Estimated effort: 45 to 90 minutes
- Blocking: **Non-blocking**
- Recommended order: **After launch**

### D6. Create additional pages

- Description: Add an EPK, releases page, or dedicated press page if the project expands
- Estimated effort: 1 to 4 hours depending on scope
- Blocking: **Non-blocking**
- Recommended order: **After launch**

## Recommended Execution Sequence

Use this order to move efficiently from 80% to launch-ready:

1. Get the artist inputs: booking email, portrait, gallery, streaming links, featured video, press decision, social artwork approval
2. Apply all blocking content updates in the site
3. Replace temporary media and placeholder sections
4. Generate production-ready image assets
5. Run schema, mobile, and browser QA
6. Deploy to preview
7. Connect domain and confirm HTTPS
8. Run final production QA
9. Launch

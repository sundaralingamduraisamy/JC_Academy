# JC Technical Academy website

Official website for **JC Technical Academy**, Erode, Tamil Nadu: *Learn skills. Build your future.*

An immersive, single-page 3D site built with plain HTML, CSS, JavaScript and [three.js](https://threejs.org/) (r149, loaded from a CDN). It has no build step.

## Sections
- 3D hero: a JC monogram with a graduation cap and orbiting course tiles
- Course tracks, each with its own 3D scene:
  - Civil & BIM: AutoCAD, Revit Architecture & Structure, SketchUp & Rendering, BIM & Quantity Surveying
  - Data & AI: Data Science, AI & Machine Learning, Generative AI
  - Design & Media: UI/UX Design, UI/UX with AI, Graphic Design & Video Editing with AI
- Why JC: four 3D scenes (gears, laptop, drafting compass, stairs to a trophy)
- Journey: a 3D spiral path with five milestones
- FAQ, contact, privacy and terms
- **Free demo booking** with a day and time picker
- Enquiry form

## Contact details used
- Email: jctechnicalacademy@gmail.com
- Phone / WhatsApp: +91 63809 05480
- Location: Erode, Tamil Nadu

## Run locally
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy on Netlify
1. In Netlify: **Add new site → Import an existing project → GitHub**, then pick this repo.
2. Leave the build command empty and set the publish directory to `.` (`netlify.toml` already does this).
3. Deploy.

### Demo booking and enquiry notifications
Both forms are Netlify Forms (`demo-booking` and `enquiry`). Netlify detects them automatically on deploy.
1. Netlify: **Site configuration → Forms → Enable form detection**, then redeploy once.
2. **Forms → Form notifications → Add notification → Email notification**, send to `jctechnicalacademy@gmail.com`, and do this for each form.
3. After submitting, visitors also get a **Send on WhatsApp** button that messages +91 63809 05480 with the booking details.

For automatic SMS or WhatsApp alerts, add a Netlify Function that calls a messaging provider (for example MSG91 or Interakt). In India, SMS also needs DLT registration.

## Files
```
index.html        whole site (HTML, CSS, JS)
assets/logo.webp  academy logo
assets/icon.png   favicon
netlify.toml      Netlify settings and caching headers
```

## Before going live
- Confirm the syllabus and tools listed for the new courses
- Confirm the demo time slots (`SLOTS` in index.html)
- Have the privacy policy and terms reviewed

# RoadWatch — redesigned student project

## Files
- `index.html` — website structure and content
- `style.css` — responsive design, colours, layout and image styling
- `script.js` — report form, search, filters, dashboard counters and browser storage

## Run it
1. Extract the ZIP folder.
2. Open the folder in VS Code.
3. Open `index.html` with Live Server (or double-click it in a browser).
4. Use **Report a road issue** to add a report. It will appear in Explore Reports.

## Functionality included
- Responsive navigation for desktop and mobile
- Report form with required-field checks
- Optional image upload (up to 2 MB)
- Search by issue, area or description
- Filter reports by Reported / In progress / Resolved
- Live dashboard counts
- Reports saved in the current browser using localStorage

## Important project limitation
This is a front-end demo. Reports are stored only in the browser/device where they are submitted. Different users will not see each other's reports. A real multi-user project needs a backend and database (for example Firebase or Supabase), user authentication, and an admin workflow to update report statuses.

## Images and logo
The RoadWatch mark is an inline SVG in the HTML, so no separate logo file is required. The sample road photos use remote Unsplash image URLs and need an internet connection. For final college submission, replace these with your own properly licensed/local images if required.

# Notts Drainage Survey

Drainage CCTV survey tool for Notts Contractors Ltd, laid out like a WinCan report.

- Log each section (upstream and downstream node, direction, pipe details).
- Code observations to MSCC5, with clock positions, %, joint, continuous defects and MPEG time.
- Structural and service scores and grades are worked out automatically (SRM peak-score method), and every grade can be overridden.
- Add photos, or load the CCTV video and grab frames straight onto observations.
- Convert crawler `.mpg` / `.avi` video to MP4 in the browser.
- Download the report as a **PDF** or an editable **Word (.docx)** file: cover, contents, project information, scoring summary, section profile, one sheet per section and picture pages.

It's one web page with no server and no database. Surveys are kept in the browser on each device. Use **Save survey file** / **Open survey file** to move a survey between devices or keep a backup.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `manifest.webmanifest` + `icons/` | Lets tablets and phones install it as an app ("Add to Home Screen") |
| `sw.js` | Offline helper: the app still opens on site with no signal |
| `netlify.toml` | Netlify settings (no build step) |

## Put it on GitHub

1. On github.com, click **New repository**, name it `notts-drainage-survey`, choose **Private**, and click **Create repository**.
2. Click **uploading an existing file**.
3. Drag in everything from this folder, including the `icons` folder, then click **Commit changes**.

## Put it on Netlify

1. On app.netlify.com, click **Add new site → Import an existing project → GitHub**, and pick `notts-drainage-survey`.
2. Leave the build command empty and the publish directory as `.`, then click **Deploy**.
3. Optional: under **Site configuration → Change site name**, set something like `notts-drainage-survey`, so the address is `https://notts-drainage-survey.netlify.app`.

Every time you commit a change to GitHub, Netlify updates the site within a minute.

(Quick alternative with no GitHub: drag this folder onto app.netlify.com/drop.)

## Install on a tablet or phone

Open the Netlify address in Chrome (Android) or Safari (iPad/iPhone):
- **Android / Chrome:** menu ⋮ → **Install app** (or **Add to Home screen**).
- **iPad / iPhone:** Share → **Add to Home Screen**.

## Good to know

- **Data stays on the device.** Nothing is uploaded anywhere. Clearing the browser's site data deletes unsaved surveys, so use **Save survey file** at the end of each job.
- **Video conversion** downloads the converter (about 31 MB, from jsDelivr) the first time it's used, so it needs signal once. Large files take roughly as long as the clip itself. Keep the tab open while it runs.
- **Grades** follow the SRM peak-score method. Check them against your judgement and override where needed.
- **Updating:** edit `index.html` and commit. If you change the icons or manifest, also change `VERSION` at the top of `sw.js`.

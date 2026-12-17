# RoadWise Kenya — static website

This folder contains the complete, ready-to-serve website. No build,
installation, Node.js, npm, Vite, server-side application, API keys or database
is required. All JavaScript, styles, learning content, images, icons and the
handbook are included locally. The JavaScript is already bundled for browsers.

## GitHub Pages

1. Create a GitHub repository.
2. Extract the ZIP and upload all its contents directly into the repository
   root, including the `assets/` folder and `.nojekyll` file.
3. In the repository, open **Settings → Pages**.
4. Under Build and deployment choose **Deploy from a branch**, then select
   your main branch and **/(root)**. Save.
5. Open the Pages URL once published.

No GitHub Actions build workflow is required. Relative asset paths and
hash-based navigation also work when the site is deployed under a repository
subpath.

## Other static hosting

Upload this folder's contents to any static HTTPS host. For a platform that
asks for a build command, leave it blank and select the extracted folder as
the publish directory. For local testing, if Python is installed, run
`python -m http.server 8000` in the extracted folder and open
`http://localhost:8000/`. This is optional and does not build anything.
Do not open the HTML via a file:// URL: browsers may block JavaScript modules
and offline service workers there.

## Learner data and sound

Learning, assessment, revision, sign games, streaks and progress remain
browser-local. The profile is optional; the browser stores learner progress
and preferences in localStorage. Data is not synchronized between devices,
browsers, or different website origins. Download a JSON backup from Profile
before moving to a new host or clearing site data, and import it on the new
host if needed.

Sound feedback is synthesized on the device through Web Audio after user
interaction. A speaker button and Profile sound setting allow muting; the
choice is saved in the browser. Mock exams do not reveal answer correctness
through sound before results.

The site supports offline study after the service worker has finished
caching its files. Service workers require HTTPS or localhost.

## Content

18 units, 36 lessons, 83 traffic-sign entries and 191 unique questions.
The supplied handbook and road-sign chart are bundled. RoadWise is an
independent study aid, not an official NTSA product or a replacement for
a driving instructor. Practice thresholds are not official exam requirements.

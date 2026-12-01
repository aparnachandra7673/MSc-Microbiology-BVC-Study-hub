# MSc Microbiology Study Hub

A free, open-access static study portal designed for GitHub Pages.

## Files
- `index.html` — website, semester navigation, search, quiz centre and faculty catalogue editor.
- `resources.json` — public learning-resource catalogue loaded by the website.

## Add study resources
1. Open the Faculty desk in the website.
2. Add or edit entries. For each resource, use a public URL (for example, a Google Drive share link set to **Anyone with the link — Viewer**).
3. Select **Export resources.json**.
4. Replace the repository's `resources.json` with the downloaded file and commit the change.
5. GitHub Pages will republish the updated catalogue.

The editor runs in the browser. It does not write directly to GitHub and it is not a secure admin login. Only people with repository write permission can publish changes. Do not put confidential student information or restricted materials in this public repository.

## Publish on GitHub Pages (GitHub Free)
1. Sign in to GitHub and create a **public** repository named `msc-microbiology-study-hub`.
2. Upload `index.html` and `resources.json` to the repository root (the top-level folder).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for deployment, then open the website URL shown in the Pages section. It will normally be:
   `https://YOUR-USERNAME.github.io/msc-microbiology-study-hub/`

## Notes
- GitHub Pages is public hosting. Anything in the published site/repository should be treated as public.
- Keep large PDFs and presentations in a public Google Drive folder or another stable public file host; add their share URLs to `resources.json`.
- This is a starter academic resource catalogue. Confirm semester paper names against the current approved university/college syllabus before adding official labels.
- The sample quiz is for demonstration and can be extended in `index.html` in the `quizzes` array.

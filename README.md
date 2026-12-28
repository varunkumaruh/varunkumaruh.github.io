# Varunkumar U H | VLSI Portfolio

A responsive static GitHub Pages site, with no backend, packages, builds or passwords needed.

## Publish the website (one time)

1. Sign in to GitHub as `varunkumaruh`.
2. Create a **public** repository named exactly `varunkumaruh.github.io`. If it already exists, open it instead and review its contents before replacing anything.
3. Extract the downloaded ZIP and open the extracted folder.
4. In the repository, choose **Add file → Upload files**.
5. Drag the four extracted files directly into the repository (not the ZIP itself and not the enclosing folder): `index.html`, `profile.webp`, `resume.pdf`, and `README.md`.
6. Commit the files to `main`.
7. Under **Settings → Pages**, select **Deploy from a branch**, branch **main**, folder **/ (root)**, and save.
8. Wait for GitHub Pages deployment, then open https://varunkumaruh.github.io.

## Add or change projects (no website code required)

Just create a public, non-fork repository under the same account and set a descriptive repository name and description. Add relevant GitHub topics like `physical-design`, `sta`, `verilog`, `fpga`, `cmos` or `pcb`. The website uses this information to categorize the repository and link to it automatically. Add topic `portfolio-featured` to highlight a new repository. Add topic `portfolio-hide` to keep any repository out of the portfolio. The portfolio repository itself and profile README repository are automatically excluded.

Updates appear after the visitor's one-hour local cache expires or on a fresh browser. GitHub's unauthenticated API can occasionally rate-limit requests; the website then displays its saved or cached project information instead. No token is required or exposed. Existing curated project titles and categories are retained for the nine launch projects; descriptions can update from GitHub.

## Update my resume or photo

Upload a replacement `resume.pdf` or `profile.webp` with the same exact filename to the repository root. GitHub Pages will redeploy. The resume in this package is a public-safe version based on the supplied resume (phone number excluded).

## Change other profile content

Edit `index.html` directly in GitHub using the pencil icon. The site is self-contained; no build step. For major changes, keep a backup before editing.

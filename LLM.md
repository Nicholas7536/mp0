# LLM Request & Response Log

## User Query
"For node applications how to fix css not showing up on github actions build but it works locally"

---

## LLM Response

### Core Solution
To fix missing CSS in a GitHub Actions build for a Node application, you must **resolve case-sensitivity mismatches** or **correct the asset public paths** for production. 

While local development environments (Windows/macOS) are case-insensitive, GitHub Actions runners (Linux) strictly enforce file path casing.

### Common Causes & Fixes

#### 1. Case-Sensitive File Paths
*   **Problem:** The code imports `Styles.css` but the physical file on disk is named `styles.css`. 
*   **Symptoms:** App renders perfectly on local machines but breaks on GitHub's Linux runner environment.
*   **Fix:** Match uppercase and lowercase characters exactly between the code import statement and the file system name.

#### 2. Incorrect Base URL / Public Path
*   **Problem:** Absolute paths (e.g., `/static/style.css`) break if hosting the app on a subfolder, such as GitHub Pages (`username.github.io/repo/`).
*   **Fix:** Change your paths to relative (`./static/style.css`) or configure the `homepage`/`base` URL parameter in your specific bundler settings.

#### 3. Missing CI Build Step
*   **Problem:** The automation workflow file only executes `npm install` and completely skips the asset compilation phase.
*   **Fix:** Add `npm run build` directly to your GitHub Actions `.yml` workflow file right before the deployment step.

#### 4. Git-Ignored Build Folders
*   **Problem:** Built production assets (`dist/`, `build/`) reside inside `.gitignore`, and the CI runner is never told to compile them fresh on the server.
*   **Fix:** Keep the production folders git-ignored, but explicitly trigger the build step script inside the GitHub Actions YAML runner configuration to generate assets dynamically.

---

### Follow-Up Checklist
To narrow down the root cause further, inspect the following project configuration files:
*   The deployment pipeline script: `.github/workflows/*.yml`
*   The framework bundler file: `vite.config.js`, `next.config.js`, or `webpack.config.js`

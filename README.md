# Aybat Interactive — GitHub Pages v1.7

Static, multipage website. No build step, backend, npm, or server runtime required.

## Publish

1. Create a public GitHub repository. For an account/organization site use the exact name `<owner>.github.io`; for a project site use e.g. `aybat-interactive`.
2. Extract the ZIP directly into the repository root. Keep `index.html`, `.nojekyll`, `assets/`, `src/`, `games/`, `studio/`, and `contact/` at the top level. Do not upload the ZIP itself or enclose its contents in a second folder.
3. Commit/push to `main`. In Settings > Pages > Build and deployment select Deploy from a branch, `main`, `/(root)`, then Save. Enable HTTPS if offered.
4. Check the deployment in Actions and open the Pages URL. Typical URLs: `https://<owner>.github.io/` or `https://<owner>.github.io/aybat-interactive/`.

## Notes

- Relative paths support both root and repository-subdirectory hosting. `.nojekyll` disables Jekyll processing.
- The eight pages permit indexing; change the robots meta tags back to `noindex, nofollow` if publishing a private-preview-intended public staging site. GitHub Pages publication is public by default; robots directives are not access control.
- All three assets remain In Development / To be announced; no fake store links. Contact page still has placeholder text.
- Canonical URLs, sitemap and absolute social sharing images require the final site URL and have not been added. No custom domain assumed.
- Concept artwork is not actual Unity screenshots. Original poster/logo verification and licensed font integration are still outstanding.

## Validation

Compared with v1.7 staging ZIP: HTML changes limited to robots metadata; CSS, JavaScript and media are byte-identical. Local HTTP checked root and `/aybat-interactive/`: 8 pages, 267 local references (including fragments and CSS references), 37 unique HTTP 200 resources each. JavaScript syntax check passed. Native Chromium navigation blocked by the environment administrator policy, not marked as passed. Live GitHub deployment not performed.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

# Dhruv Pandil — academic website

A static responsive website for GitHub Pages. No frameworks, external fonts, accounts, server, analytics, or build commands are required.

## Preview
Open `index.html` in your browser. `cv.html` opens the preliminary academic CV and has a Print / Save as PDF button.

## Publish for free
1. Sign in at https://github.com/ and create a public repository named `YOUR-USERNAME.github.io` (replace YOUR-USERNAME with your exact GitHub username). For example, `dhruvpandil.github.io` only if your username is `dhruvpandil`.
2. Use **Add file > Upload files** and upload the extracted files, not the ZIP or its enclosing directory. `index.html` must be at the repository root. If your upload does not include `.nojekyll`, the site should still work as a basic static site; alternatively create that empty file in the repository.
3. Commit files to `main`. Go to **Settings > Pages**, select **Deploy from a branch**, choose `main` and `/(root)`, then Save.
4. Once the deployment succeeds, GitHub Pages shows the live site URL. See https://docs.github.com/en/pages/quickstart for official instructions.

## Review before publishing
- Verify all profile information, institutional affiliation, supervisor and fellowship.
- In `index.html`, update the scholarly work section with confirmed author order, journal name, year, volume, pages, status and DOI links. Research entries are not represented as published articles.
- Replace the pending Google Scholar, ORCID and ResearchGate spans with anchors linking to your actual profiles; add a public professional email link in the contact section if desired.
- Add a professional photograph if desired; the current spectral graphic is an original decorative SVG, not a portrait. You can put a photo file next to `index.html` and replace the hero-art contents with an image element with alt text.
- Complete `cv.html` with verified degree dates, earlier education, teaching, awards, publications, conferences and professional details. To use your official PDF instead, add it to the repository and update both CV links in index.html.
- Update the description and optional canonical URL / Open Graph URL after deployment. Do not add a domain until you control it.
- All files in a public GitHub repository can be visible, including any CV or contact details you upload. Do not upload private documents or unpublished manuscript files unless you intend to make them public.

## Files
- `index.html`: website, styles and JavaScript (self-contained except for the favicon and CV link).
- `cv.html`: print-ready preliminary CV.
- `favicon.svg`: initials icon.
- `.nojekyll`: optional marker for static hosting.
- `README.md`: instructions.

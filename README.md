# Smart Travel & Money Transfer

Website source files for GitHub Pages.

## Project structure

- `index.html` — homepage
- `css/style.css` — styling and responsive layouts
- `js/script.js` — navigation, interactions and WhatsApp enquiry form
- `assets/` — company logo and Managing Director photograph

## Preview locally

Keep the folder structure unchanged and open `index.html` in a browser. For a more accurate local preview, use a local development server such as the VS Code Live Server extension.

## Publish with GitHub Pages

1. Extract this ZIP file on your computer.
2. Create or open a GitHub repository.
3. Open the repository and choose **Add file → Upload files**.
4. Open the extracted `smart-travel-github-ready` folder on your computer and upload its **contents**: `index.html`, `README.md`, and the `css`, `js`, and `assets` folders. Do not upload the ZIP itself.
5. Commit the uploaded files to the `main` branch.
6. In the repository, open **Settings → Pages**.
7. Under **Build and deployment**, choose **Deploy from a branch**.
8. Select branch `main` and folder `/ (root)`, then save.
9. Wait for GitHub Pages to publish. The website URL will appear in the Pages settings.

Important: `index.html` must be in the repository root, not inside another nested project folder. Keep the names and folder paths unchanged because the HTML loads `css/style.css` and `js/script.js` using relative paths.

## WhatsApp enquiries

The form prepares an enquiry message for WhatsApp number **+351 920 050 017**. The customer must press Send in WhatsApp to submit it.

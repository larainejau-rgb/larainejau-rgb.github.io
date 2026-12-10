# Personal academic site: updating and publishing

Plain HTML and CSS, with no build step. Everything you edit is in `index.html`, and each section is marked with a comment such as `<!-- PUBLICATIONS -->`.

## Common updates
- **New CV:** replace `files/Qiu_CV.pdf`, keeping the same file name so links don't break. Then change the date on the Contact section's CV button and "Last updated …" in the footer.
- **New publication:** copy a neighboring `<li>` in the right list, edit it, and update the count in that list's button (for example, `Published (3)`).
- **News:** copy an `<li>` in the News list. Keep 3–4 items and delete the oldest.
- **Status change** (for example, under review to published): move the entry to the right list, and update its status line in the Projects section.

## Publish on GitHub Pages
1. Create a public repository named `<your-username>.github.io`.
2. Upload the contents of this folder, so that `index.html` sits at the top level.
3. Go to Settings → Pages → Build and deployment → Deploy from a branch → `main` / root.
4. The site goes live at `https://<your-username>.github.io` within a minute or two.

## Publish on Netlify instead
Drag this folder onto https://app.netlify.com/drop.

## Preview locally
```
python3 -m http.server 8000
```
Run this inside this folder, then open http://localhost:8000.

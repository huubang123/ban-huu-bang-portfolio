# Ban Huu Bang Portfolio

Static one-page Data Engineer portfolio for Ban Huu Bang.

## Files

- `index.html`: portfolio content and sections
- `styles.css`: responsive visual design
- `script.js`: mobile navigation behavior
- `assets/data-platform-hero.png`: hero image
- `assets/BanHuuBang_CV.pdf`: downloadable CV
- `vercel.json`: Vercel static-site config

## Local Preview

From this folder:

```powershell
python -m http.server 5173
```

Open:

```text
http://localhost:5173
```

## Put Online With Vercel

Best path:

1. Create a new GitHub repository, for example `ban-huu-bang-portfolio`.
2. Upload/push the contents of this folder so `index.html` is at the repository root.
3. Open Vercel and import that GitHub repository.
4. Use:
   - Framework Preset: `Other`
   - Build Command: empty
   - Output Directory: `.`
5. Deploy.

## Put Online With GitHub Pages

1. Push the contents of this folder to a GitHub repository.
2. Go to `Settings` > `Pages`.
3. Set `Source` to `Deploy from a branch`.
4. Choose `main` and `/root`.
5. Save and wait for GitHub to publish the site URL.

If this folder stays inside a larger repository, GitHub Pages root deployment will not work cleanly. The simplest deployment is to put the portfolio files at the root of their own repository.

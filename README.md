# Manoj AM — Portfolio Website

A responsive personal portfolio for Manoj AM, an aspiring Electrical Engineer. Built with React and Vite.

## Run locally

1. Install [Node.js](https://nodejs.org/) (LTS version).
2. Open this folder in VS Code or a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open the local URL shown in the terminal (usually `http://localhost:5173`).

## Build

```bash
npm run build
```

Vite creates the production website in the `dist` folder.

## Deploy using GitHub and Vercel

1. Create a new repository on GitHub, for example `manoj-am-portfolio`.
2. Upload all files and folders from this project to the repository. Keep `package.json`, `index.html`, `src/`, and `public/` at the repository root.
3. Sign in to [Vercel](https://vercel.com/) using GitHub.
4. Choose **Add New → Project**, then import your `manoj-am-portfolio` repository.
5. Vercel should detect Vite automatically. Use:
   - Framework Preset: **Vite**
   - Build Command: `npm run build`
   - Output Directory: `dist`
6. Click **Deploy**. Vercel will provide your live website URL.

## Personal details to update

- Your photo is stored at `public/manoj-photo.png`. Replace it with another image using the same filename if you want to change it.
- Update project descriptions in `src/App.jsx` as you add exact components, results, and project photos.
- Add exact event and course certificate names in the Learning section when available.
- The email, GitHub and LinkedIn links are defined near the top of `src/App.jsx`.

## Notes

The site does not claim specific course names, event awards, project results, or technical skills that have not been provided. The layout is responsive for desktop and mobile screens.

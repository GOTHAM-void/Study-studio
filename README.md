# Study Studio — Universal Adaptive Exam Prep

A zero-backend, browser-only study studio for any subject (Chemistry, Physics, Mathematics, Biology, etc.) built in a clean Gemini-style workspace.

## Features
- **Universal File & Note Input**: Paste raw notes, upload **PDF** (`pdf.js`), **PowerPoint (`.pptx`)** (`JSZip`), **Images** (in-browser `Tesseract.js` OCR + `Ctrl+V` clipboard paste), or `.txt` / `.md` files.
- **Adaptive Infinite Quiz**: Adaptive Round and Endless Quick-Fire (`∞`) modes that weight weak topics and auto-level difficulty (`Lv.1 → Lv.2 → Lv.3`).
- **Weakness & Results Analyzer**: Topic-by-topic accuracy bars, missed-question shortcuts, and automatic local history in the left sidebar.
- **Trick Flashcards**: 3D flip cards with Weak-Only and Review Pile filters plus auto-synthesized memory tricks.

## Push to GitHub & Deploy Publicly (GitHub Pages)

1. Unzip this folder and open a terminal inside it.
2. Create a new **public** repository on GitHub named `study-studio` (leave it empty—no README/gitignore).
3. Run these commands (replace `<YOUR_USERNAME>` with your GitHub username):

```bash
git init
git add .
git commit -m "Initial commit: Study Studio"
git branch -M main
git remote add origin https://github.com/<YOUR_USERNAME>/study-studio.git
git push -u origin main
```

4. On GitHub, open **Settings → Pages → Build and deployment → Source** and choose **GitHub Actions**.
5. Within ~30 seconds, your live site will be deployed at:
   `https://<YOUR_USERNAME>.github.io/study-studio/`

*(You can also import the same GitHub repository into **Vercel** or **Netlify** with zero extra setup—`vercel.json` and `netlify.toml` are already included.)*

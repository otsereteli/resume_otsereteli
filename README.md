# Otar Tsereteli — Resume

Personal resume site, live at **https://otsereteli.github.io/resume_otsereteli/**

## Regenerate the PDF

After editing `index.html`, rebuild `assets/resume.pdf`:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu \
  --no-pdf-header-footer --print-to-pdf=assets/resume.pdf "file://$(pwd)/index.html"
```

© Otar Tsereteli

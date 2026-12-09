# Sheldon Kipchirchir — Portfolio

A responsive personal portfolio for my work in ICT support and Python/Django development, my Cyber Shujaa cybersecurity certificate, and my growing focus on security.

## Portfolio sections

- Introduction, background and grouped technical skills
- Project summaries, including outcomes and a clear note where source code is private
- [Technical writeup: Hardening a Django deployment](writeups/django-deployment-hardening.html)
- Certification and education
- Downloadable CV PDF, with the editable source in [`cv.html`](cv.html)
- Email, LinkedIn, GitHub and cybersecurity learning-profile placeholders

## Run locally

The site is static HTML, CSS and JavaScript. Serve the repository root using any static web server; for example:

```bash
python3 -m http.server 8000
```

Open <http://localhost:8000>. The CV is available at [`assets/sheldon-kipchirchir-cv.pdf`](assets/sheldon-kipchirchir-cv.pdf).

## GitHub Pages deployment

The included [GitHub Actions workflow](.github/workflows/pages.yml) publishes the static portfolio on every push to `main` and on manual workflow dispatch.

1. In the public GitHub repository, open **Settings → Pages** and choose **GitHub Actions** as the build and deployment source.
2. Push changes to `main`, or run **Deploy portfolio to GitHub Pages** from the **Actions** tab.
3. GitHub Pages publishes this project at <https://moti-jr.github.io/portfolio/> and serves it over HTTPS after the deployment finishes.

GitHub Pages is a static host; it does not run this repository's PHP contact-form files.

## Personal details to update

The CV is an initial draft based only on the information already documented in this portfolio. Update [`cv.html`](cv.html) and regenerate the PDF when adding verified education, employment dates or other role details. Add direct Hack The Box, TryHackMe and LetsDefend profile links when available.

## Contact

- Email: [kipchimoti@gmail.com](mailto:kipchimoti@gmail.com)
- LinkedIn: [Kipchirchir Sheldon](https://www.linkedin.com/in/kipchirchir-sheldon-bb3052237/)
- GitHub: [Moti-jr](https://github.com/Moti-jr)

# Nathan Baker: faculty website (Quarto)

A free, low-maintenance academic site built with [Quarto](https://quarto.org) and hosted on GitHub Pages.
It has no R or Python code to run, so it builds fast and rarely breaks.

## Files

| File | What it is |
|---|---|
| `index.qmd` | Home page: bio, links, News list |
| `research.qmd` | Research themes, methods, funding |
| `publications.qmd` | Papers, chapters, selected presentations |
| `lab.qmd` | "Join the Lab" for prospective students |
| `industry.qmd` | Consulting services and experience |
| `teaching.qmd` | Courses |
| `cv.qmd` | CV download plus summary |
| `_quarto.yml` | Site title, navigation, theme |
| `custom.scss`, `styles.css` | Colors, fonts, layout |
| `images/profile.png` | Placeholder headshot: replace with yours |
| `files/` | Put `Baker_CV.pdf` here |

Search the project for **TODO** (highlighted yellow on the site) to find everything that still needs your input.

## One-time setup (about 30 minutes)

1. **Make a GitHub account** at github.com (free).
2. **Create a new public repository** named `YOUR-USERNAME.github.io`.
3. **Upload this folder's contents** to the repository (on the repo page: Add file, then Upload files; drag everything in, including the hidden `.github` folder). Commit to the `main` branch.
4. **Wait for the first build.** Open the repo's **Actions** tab; the "Publish site" workflow runs automatically (about 1–2 minutes) and creates a `gh-pages` branch.
5. **Turn on Pages.** Go to Settings, then Pages. Under "Build and deployment," choose **Deploy from a branch**, branch `gh-pages`, folder `/ (root)`. Save.
6. Your site goes live at `https://YOUR-USERNAME.github.io` within a few minutes.
7. In `_quarto.yml`, uncomment `site-url` and put your real address there.

If the Actions tab shows a permissions error, go to Settings, then Actions, then General, then Workflow permissions, and choose **Read and write permissions**.

## Day-to-day upkeep

You only edit text files, and every save to `main` republishes the site automatically.

- **New paper:** copy a line in `publications.qmd` into the right year.
- **News item:** add a line at the top of the News list in `index.qmd`.
- **New student or project:** edit `lab.qmd` or `research.qmd`.
- You can edit directly on github.com (click a file, then the pencil icon), with no software needed.

Optional: install Quarto and run `quarto preview` to see changes on your own computer before publishing.

## Before you publish: checklist

- [ ] Replace `images/profile.png` with your headshot (square, at least 600 px).
- [ ] Save a **public version of your CV** as `files/Baker_CV.pdf`. Remove your personal phone number and home city.
- [ ] Add Google Scholar and ORCID links (`index.qmd`, `publications.qmd`).
- [ ] Name your lab and finish the TODOs in `lab.qmd`, especially the application link, deadline, and funding.
- [ ] Confirm you're comfortable naming each consulting client in `industry.qmd` (NDAs).
- [ ] Decide whether to list manuscripts under review (see `publications.qmd`).
- [ ] Check that the 2026 News items are accurate.

## Optional: custom domain

Buy a domain (about $12/year), then follow GitHub's guide for custom domains on Pages. Not required.

## CV corrections already made on the site

I fixed spelling and name errors in the publication list; please fix them in your CV too:

- "Baker, M." changed to "Baker, N." in the two Van Fossen et al. gig driver papers
- "Cotton, S." changed to "Cotten, S." (matches the Agrawal et al. entry)
- "Chernyskenko" changed to "Chernyshenko"
- "Arble., E." changed to "Arble, E."

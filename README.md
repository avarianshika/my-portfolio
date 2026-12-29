<<<<<<< HEAD
# Avari Anshika — Personal Portfolio

A responsive, single-page personal portfolio for Avari Anshika, a second-year B.Tech Computer Science and Engineering student at Mahatma Gandhi Institute of Technology. It introduces her academic background, current programming skills, first project in progress, and professional social profiles.

## Features

- Premium-inspired layout with a restrained gradient accent and CSS-built decorative artwork
- Responsive navigation with a mobile menu
- Dark and light themes with a theme toggle; the selected theme is saved in the visitor's browser
- Hero introduction, about, education, technical skills, project, learning journey, and contact sections
- Interactive project card hover treatment
- Smooth anchor navigation and subtle section-reveal effects
- Keyboard focus indicators and reduced-motion support
- No photos, external fonts, external images, third-party libraries, backend, or build process

## Technologies used

- HTML5
- CSS3 (custom properties, grid, flexbox, responsive media queries, transitions)
- Vanilla JavaScript (theme toggle, mobile menu, reveal observer, footer year)

## Project file structure

```text
avari-anshika-portfolio/
├── index.html
└── README.md
```

## Run locally

1. Download or clone this project.
2. Open `index.html` directly in a modern web browser.
3. No installation, server, package manager, or internet connection is required.

## Customise the website

All website code is in `index.html`.

1. **Personal details:** Search for the hero and About sections to edit the name, introduction, degree, year, and college.
2. **Skills:** Edit the chip elements in the Technical Skills section. Keep skills you can accurately describe as current skills; list new technologies separately when you are actively learning them.
3. **Projects:** Duplicate or edit the project card in the Projects section. Add a GitHub link only when a real project repository is available.
4. **Social links:** Update the GitHub and LinkedIn `href` values in the Contact section.
5. **Colours:** Edit the CSS custom properties under `:root` and `[data-theme="light"]` near the top of the `<style>` block.
6. **Sections:** Add or remove a section and its matching navigation link together so the page navigation remains consistent.
7. **Theme behaviour:** The JavaScript stores the selected theme in local storage. Remove the local-storage lines if you prefer the theme to reset on every visit.

Do not add private contact details to a public portfolio unless you intentionally want them published.

## Publish using GitHub

1. Sign in to GitHub and create a new **public** repository, for example `avari-anshika-portfolio`.
2. Upload `index.html` and `README.md` to the repository root (the top level).
3. Commit the files.
4. To publish with GitHub Pages, open **Settings → Pages** in the repository.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)` folder, then save.
7. Wait for GitHub Pages to provide the published website URL in the Pages settings.

## Deploy using Vercel

1. Push the repository containing `index.html` and `README.md` to GitHub.
2. Sign in to Vercel and choose **Add New → Project**.
3. Import the portfolio repository.
4. Keep the framework preset as **Other**. No build command or output directory is needed for this static site.
5. Deploy the project.
6. Vercel will provide a deployment URL after a successful deployment.

The website has not been represented as deployed; publish it using one of the steps above to receive a genuine live URL.
=======
# my-portfolio
this is a portfolio
>>>>>>> b8cf91e37e6115a49492531959efb1088278632b

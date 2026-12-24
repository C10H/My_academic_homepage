# Hongjin Zhu — Academic Homepage

Source code of my personal academic website: <https://c10h.github.io/My_academic_homepage/>.

Built with [al-folio](https://github.com/alshedivat/al-folio) (v1.x, Jekyll) and deployed to GitHub Pages by GitHub Actions.

## Where things live

- `_config.yml` — site settings (title, description, URL, scholar name)
- `_pages/about.md` — home page: biography, education, contact
- `_bibliography/papers.bib` — publications in BibTeX
- `_data/cv.yml` — CV content (RenderCV format); `_pages/cv.md` renders it
- `_data/socials.yml` — email and social links
- `_news/` — short news items (shown on the home page once announcements are enabled in `_pages/about.md`)
- `_projects/`, `_teachings/`, `_posts/` — projects, courses and blog posts
- `assets/img/prof_pic.svg` — profile photo (SVG wrapper around the JPEG, stored as text)

## Local preview

```bash
bundle install
bundle exec jekyll serve
# http://localhost:4000/My_academic_homepage/
```

Pushing to `main` triggers the `Deploy site` workflow, which builds the site and publishes it to the `gh-pages` branch.

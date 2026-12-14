# paulinakulyte.github.io

Personal website of Paulina Kulytė, live at <https://paulinakulyte.github.io>.

Built with Jekyll on the [AcademicPages](https://github.com/academicpages/academicpages.github.io) template
(a fork of [Minimal Mistakes](https://mmistakes.github.io/minimal-mistakes/), MIT licensed; see `LICENSE`).
The site is deployed by the GitHub Actions workflow in `.github/workflows/jekyll-gh-pages.yml` on every push to `master`.

## Where things live

| What | File |
| --- | --- |
| Homepage text and publication list | `_pages/about.md` |
| Name, bio, sidebar links, site URL, SEO description | `_config.yml` |
| Top navigation menu (currently empty) | `_data/navigation.yml` |
| Images (avatar, link-preview image) | `images/` |

To add a section later (e.g. a CV page or talks), create a page in `_pages/`, add any PDFs to `files/`,
and link it from `_data/navigation.yml`.

## Previewing locally

```bash
bundle install
bundle exec jekyll serve -l -H localhost   # then open http://localhost:4000
```

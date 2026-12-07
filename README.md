# ericbardon.com

Source for my personal website: **[ericbardon.com](https://ericbardon.com)**

I'm a student at Harvard studying chemistry and physics. The site covers my research (including computational work on mitochondrial proteomes at the Mootha Lab, Broad Institute / MGH, published in *Cell*), news, resume, and tutoring.

## Pages

| Page | Contents |
|---|---|
| `index.html` | About me |
| `research.html` | Research and publications |
| `news.html` | Updates |
| `resume.html` | Resume |
| `tutoring.html` | Tutoring services |

## How it's built

- Plain HTML and CSS, with no framework or build step
- Shared `header.html` and `footer.html` loaded into each page with `fetch()`, so navigation lives in one place
- Email address assembled in JavaScript to deter scrapers
- `sitemap.xml` for search indexing

## Running locally

Pages load the header and footer with `fetch()`, so serve the folder instead of opening the files directly:

```bash
python3 -m http.server
```

Then open http://localhost:8000.

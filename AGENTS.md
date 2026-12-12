# Wormation website

- This repo is the static landing page. Product code lives in [`wormation/wormation`](https://github.com/wormation/wormation); documentation is at `https://docs.wormation.com/`.
- GitHub Pages serves the root `index.html`, `styles.css`, and `assets/` as-is. `.nojekyll` bypasses Jekyll; `CNAME` defines `wormation.com`. If the domain changes, update the canonical URL, `og:url`, and `og:image` in `index.html` too.
- From the repo root, run `python3 -m http.server 8000 --bind 127.0.0.1` and open `http://127.0.0.1:8000/`. There is no install, build, or automated test/lint command. For layout changes, check both desktop and narrow widths; CSS breakpoints are `50rem` and `31rem`.
- The WebP screenshots in `assets/` are both inline images and full-size link targets. When replacing one, check its HTML dimensions, alt text, and link targets. The workflow editor screenshot also supplies `og:image` and `og:image:alt`.
- Use [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) for commit messages: `type(scope): description`, with an optional scope. Examples: `feat: add a product screenshot` and `fix(styles): prevent mobile overflow`.

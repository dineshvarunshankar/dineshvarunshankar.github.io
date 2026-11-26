# Portfolio website

The homepage uses `about.md` for the introduction, `_layouts/portfolio.liquid` for featured research, and `_data/portfolio.yml` for navigation and selected project links. Edit the research index, publication record, code links, and background in `_pages/`. All portfolio pages use the shared shell in `_layouts/site.liquid` and stylesheet in `assets/css/barron.css`.

The portrait is a web-sized copy of the existing profile photograph. The Drone Soccer image is a resized JPEG of [Figure 1 by Joglekar et al.](https://arxiv.org/html/2609.38588v1#S1.F1), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Run `bundle exec jekyll serve` locally. Pull requests build the site for review. Merging into main triggers the GitHub Pages workflow.

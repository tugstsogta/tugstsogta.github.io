# tugstsogta.github.io

Personal homepage of Amarjargal Tugstsogt, live at https://tugstsogta.github.io

## Credits

This site is based on the [Academic Pages](https://github.com/academicpages/academicpages.github.io) template, which is forked from the [Minimal Mistakes](https://github.com/mmistakes/minimal-mistakes) Jekyll theme. Both are licensed under the MIT License (see `LICENSE`).

## Editing

- `_config.yml`: site title, author info, sidebar links
- `_pages/about.md`: home page content
- `_pages/cv.md`: CV page
- `_data/navigation.yml`: top menu

## Running locally

Requires Ruby and Bundler.

    bundle install
    bundle exec jekyll serve

Then open http://localhost:4000

## Deployment

Every push to `master` triggers `.github/workflows/jekyll.yml`, which builds the site with Jekyll and deploys it to GitHub Pages.

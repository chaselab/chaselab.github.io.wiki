
- Current site: https://www.cnbc.cmu.edu/~schase/people.php
- New site: https://chaselab.github.io/
- Source code: https://github.com/chaselab/chaselab.github.io

# Editing the website

First, make sure you are a member of the [Chase Lab](https://github.com/chaselab) github group. Then for editing you have two choices:

- Option #1: edit data in browser (good option for easy data changes)
    - Commit a change to this repo in the browser by editing the appropriate file in `_data/*.yml`
    - Examples: Adding a news item (`_data/news.yml`), a new lab member (`_data/people.yml`), or a new paper (`_data/papers.yml`)
- Option #2: run a local server (best choice for changing styling/functionality/etc.)
    - Clone/pull this repo to your local computer
    - Edit whatever files you want to change (i.e., edit your local copy)
    - Run `bundle exec jekyll serve` in a command line (see "Setting up a local server" section below)
    - Make sure the website looks how you want by browsing on the local server (e.g., at http://127.0.0.1:4000 or wherever jekyll tells you it is)
    - For debugging, it's helpful to use your browser's web developer tools (by right-clicking and choosing "Inspect")
    - Once you're satisfied, commit/push your changes

Notes:
- In both cases, it may take a while for your edits to be "live" (i.e., visible at https://chaselab.github.io)
- All images, pdfs, .js, etc., should go in the `static` dir.
- Make sure to compress images/pdfs beforehand! Otherwise things will load slowly. Images should be compressed _and_ resized to the size they will be displayed. For example, if you have a 4000 x 4000 pixel image, but it's only going to be displayed as 800 x 800, resize the image to 800 x 800.

# Setting up a local server

Follow the instructions [here](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/testing-your-github-pages-site-locally-with-jekyll). Warning: This may be painful.

# Components

In case you get stuck and are looking for google-able keywords...

- [Github Pages](https://pages.github.com/): hosts/runs your repo as a website
- [jekyll](https://jekyllrb.com/): the thing that that builds your github repo into a website (useful in general for making static websites--i.e., a website with fixed content)
- [Liquid](https://github.com/Shopify/liquid/wiki/Liquid-for-Designers): used for building webpages programmatically--e.g., compare the source for [`papers.html`](https://github.com/chaselab/chaselab.github.io/blob/main/papers.html) to the [output](https://chaselab.github.io/papers.html); useful when combined with yaml (see below)
- [yaml](https://en.wikipedia.org/wiki/YAML): for writing human-readable-but-machine-friendly data; very useful for avoiding copy-pasting when generating web pages (e.g., see `_data')!
- [Sass](https://sass-lang.com/): basically just CSS but with variables; see `_sass/_papers.scss` (n.b. jekyll converts `.scss` files into `.css`, so you should only have to write the `.scss`)
- [Ruby/Bundler/gem/etc.](https://jekyllrb.com/docs/ruby-101/): tldr is that Jekyll is a package (aka "gem") written in Ruby, and Bundler is a gem that installs all the other gems your website needs


# fasia.github.io: full site replacement

This folder is the complete new content of the `fasia/fasia.github.io` repo.

## What changed
- `index.html`: new single-page site.
- `about/`, `education/`, `publications/`, `projects/`, `achievements/`, `posts/` (and `posts/p1` to `p4`):
  now redirect to the matching section of the new page, so old links still work. Marked noindex.
- `404.html`: rebuilt to match the new design (the old one was a Hugo dev build).
- `sitemap.xml`: points to https://fasia.github.io/ (the old one pointed to localhost).
- `robots.txt`: adds the sitemap location.
- `.gitignore`: ignores `.DS_Store`.
- Removed: `css/`, `fonts/`, `webfonts/`, `categories/`, `tags/`, `posts/posts/`, `posts/p2-copy/`,
  `index.xml` and the other Hugo XML feeds, and all `.DS_Store` files. Only the old pages used them.

## How to apply (Terminal, inside your local clone of the repo)
    git pull
    git rm -r -q .
    unzip -o /path/to/fasia-site.zip -d .
    rm README.md
    # add your CV here as Siavashi_CV.pdf
    git add -A
    git commit -m "New single-page site; redirect old pages"
    git push

Check https://fasia.github.io/ and https://fasia.github.io/about/ a minute or two after pushing.

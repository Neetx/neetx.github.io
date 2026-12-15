# Antonio Pastorelli · Neetx

[neetx.github.io](https://neetx.github.io/) is a single static page in English.
GitHub Pages serves the root of `main`. Edit the HTML, CSS and SVG files there
directly. The site requires no build, JavaScript or package manager.

## Local preview

From the root of a checkout of `main`, run

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open <http://127.0.0.1:8000/>. If the checkout is in a subdirectory called
`main/`, add `--directory main` when running the command from its parent.

Keep `.nojekyll` and the redirect from `/contacts/index.html` to `/#contact`.
The header and browser tab share the same N monogram. The ICO fallback contains
16, 32 and 48 px versions. Gmail, Proton Mail and GitHub icons are from
[Simple Icons](https://github.com/simple-icons/simple-icons). Their CC0 license
is included in `assets/licenses/simple-icons.txt` on `main`.

## Historical content

The `src` branch preserves the original Markdown in `posts/` and `pages/`,
supporting files in `images/` and `files/`, and the repository and theme
licenses. The former Nikola generator and deployment configuration have been
retired. This branch is an archive and is not used to publish the site.

To retrieve an original article or the previous homepage without changing the
working tree, use the source snapshot `07c99c4` or the published snapshot
`a43a8bb` in a clone with both branches.

```sh
git show 07c99c4:posts/ELF-symbols.md > /tmp/ELF-symbols.md
git show a43a8bb:index.html > /tmp/previous-home.html
```

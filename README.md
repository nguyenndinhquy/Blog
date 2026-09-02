# Nguyen Dinh Quy — Data Engineer portfolio

English-language portfolio built with [Hugo](https://gohugo.io/) and [Hextra](https://github.com/imfing/hextra). Deployed to GitHub Pages.

## Run locally

```bash
git clone https://github.com/nguyenndinhquy/Blog.git
cd Blog
git submodule update --init --recursive
hugo server
```

Open http://localhost:1313/Blog/

## Production build

```bash
./build.sh "https://nguyenndinhquy.github.io/Blog/"
```

## Folder tree

```
content/
  _index.md             # Home
  projects/             # Case studies
  profile/              # CV / capabilities
static/images/          # Avatar, certificates
assets/css/custom.css
layouts/
design-system/the-dev-log/
themes/hextra/          # Theme submodule — do not edit
```

Images in Markdown use the `img` shortcode so `baseURL` stays correct:

```
{{</* img src="images/avatar.png" alt="Nguyen Dinh Quy" class="profile-hero-avatar" width="120" height="120" */>}}
```

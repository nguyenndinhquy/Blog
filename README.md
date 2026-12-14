# Nguyen Dinh Quy — Data Engineer portfolio

Bilingual (English + Vietnamese) portfolio built with [Hugo](https://gohugo.io/) and [Hextra](https://github.com/imfing/hextra). Deployed to GitHub Pages.

## Run locally

```bash
git clone https://github.com/nguyenndinhquy/Blog.git
cd Blog
git submodule update --init --recursive
hugo server
```

Open http://localhost:1313/Blog/ (English) or http://localhost:1313/Blog/vi/ (Vietnamese).

## Production build

```bash
./build.sh "https://nguyenndinhquy.github.io/Blog/"
```

## Folder tree

```
content/
  _index.md             # Home (English); _index.vi.md is the Vietnamese twin
  projects/             # Case studies (*.md + *.vi.md)
  profile/              # Profile: about, skills, education
  cv/                   # One-page CV, printable to PDF
i18n/                   # UI strings (en.yaml, vi.yaml)
static/images/          # Avatar, logo, certificates
assets/css/custom.css
layouts/
design-system/the-dev-log/
themes/hextra/          # Theme submodule — do not edit
```

Images in Markdown use the `img` shortcode so `baseURL` stays correct:

```
{{</* img src="images/avatar.png" alt="Nguyen Dinh Quy" class="profile-hero-avatar" width="120" height="120" */>}}
```

## Languages

English is the default and lives at the site root; Vietnamese lives under `/vi/`. Every page has a twin file with a `.vi.md` suffix. When you change a page, update its twin so both languages say the same thing. Menus and site titles per language are in `hugo.yaml` under `languages:`.

## CV as PDF

Open `/cv/` (or `/vi/cv/`) and click **Download PDF**. The print stylesheet hides the navigation and lays the CV out on A4; choose “Save as PDF” in the print dialog.

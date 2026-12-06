# naosinfosec.com

Source of [naosinfosec.com](https://naosinfosec.com), my personal notebook on offensive security and ethical hacking: HackTheBox write-ups, tools and useful commands.

The site is built with Jekyll by a GitHub Action (`.github/workflows/pages.yml`) and deployed to GitHub Pages on every push to `main`.

## Writing a new post

1. Copy `_templates/machine-template.md` into `hackthebox/` (or write a new file in `tools/`), named `YYYY-MM-DD-name.md`.
2. Fill in the front matter (`title`, `date`) and the sections.
3. Push to `main`. The post appears on the home page automatically, newest first.

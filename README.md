# HoangHaoHanx.github.io

Personal portfolio and interactive Web CLI for **Hoang (`HoangHaoHanx`)** — zero dependencies, 100% bilingual (`EN / VI`).

Live site: https://hoanghaohanx.github.io

## Highlights

- Clean multi-view navigation (`#home`, `#work`, `#about`, `#contact`, `#cli`) with responsive mobile layout
- Dedicated **About** page with full biography, education, teaching & freelance IT career, operating systems (`Arch Linux`, `Android Termux`, `Windows`, `macOS`, `iOS`), and full language/tool stack
- Live GitHub API sync (profile repos/followers, pinned repository stars & latest push) with 15-minute `localStorage` cache and manual `[sync]` trigger
- Interactive Web CLI (`LiveTerm` / `m4tt72/terminal` inspired) with Tab autocomplete, Up/Down history, `Ctrl+L`, and virtual Arch Linux filesystem (`ls`, `cd`, `pwd`, `cat`, `tree`)
- Direct Gmail contact compose form (`hl283267@gmail.com`) and social bio links
- Persisted `EN / VI` language and theme (`matrix`, `arch`, `violet`, `gruvbox`) preferences in `localStorage`

## CLI Commands

```text
help        List available commands
sumfetch    System & developer profile summary
os          Operating systems I use daily
ls / cd     Browse virtual Arch Linux filesystem
cat <file>  Read virtual files (README.md, skills.json, contact.txt, anime.log)
tree        Display virtual directory tree
projects    Pinned active & collaboration repositories
collab      Collaboration repositories only
social      GitHub, Gmail, Facebook, YouTube, Discord, Zalo
gmail       Jump to direct Gmail contact form
lang en|vi  Switch language (100% EN / 100% VI)
theme set   Switch color theme (matrix | arch | violet | gruvbox)
uname -a    Linux kernel info
ping [host] Simulated network ping
matrix      Monochrome ASCII rain (ESC to exit)
```

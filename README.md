# Ali Kuzhuget — Portfolio Website

Static GitHub Pages portfolio for Ali Kuzhuget.

## Files

```text
index.html
content/
  profile.jpeg
  lim-coffee.png
  yurta.png
  rf-keyboards.png
  ct-mobile.png
  dj-mix-pads.png
  pro-microphone.png
  volume-booster.png
  dj-mix-pads3.png
  nomad-play.png
  top5.jpg
  talentmaster.jpg
  storystudio.jpg
  audioedit.png
```

## Image slots (optional files)

`index.html` has three image slots. Each slot stays hidden until its file is in `content/`:

```text
content/
  ios27-keyboard.png      your own iPhone screenshot of the iOS 27 keyboard (portrait)
  google-translate.svg    official Google Translate logo file
  gemini.svg              official Gemini logo file
```

To see where the missing images will appear, open the page with `?slots` at the end of the address, for example `index.html?slots`.

The TalentMaster and StoryStudio cards use `content/talentmaster.jpg` and `content/storystudio.jpg`, built from screenshots of the Mac apps, and the AudioEdit card uses `content/audioedit.png`. The Nomad Play card uses its logo, `content/nomad-play.png`, and the Top5 card uses `content/top5.jpg`, built from the screenshots on the Top5 support page. A comment above each cover in `index.html` shows how to swap in a screenshot.

## Publish on GitHub Pages

### Option 1: User site

1. Create a repository named:

```text
Agisight.github.io
```

2. Upload `index.html`, `README.md`, and the `content/` folder to the repository root.
3. The site should become available at:

```text
https://Agisight.github.io
```

### Option 2: Project site

1. Create any repository, for example:

```text
portfolio
```

2. Upload the files to the repository root.
3. Go to `Settings → Pages`.
4. Select `Deploy from branch` → `main` → `/root`.
5. The site will be available at:

```text
https://Agisight.github.io/portfolio/
```

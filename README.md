# LAST ZONE 3D STUDIO

This repository contains the project package and a GitHub Pages deployment workflow.

## Upload the source ZIP once

From the project ZIP you uploaded to ChatGPT, upload the exact file to this repository root with this name:

`LAST-ZONE-3D-STUDIO-source.zip`

On GitHub: **Add file → Upload files → choose the ZIP → Commit changes**.

The workflow in `.github/workflows/pages.yml` extracts the ZIP and deploys only the browser frontend to GitHub Pages.

## Enable Pages

Open **Settings → Pages → Build and deployment → Source → GitHub Actions**. Then open **Actions** and run or wait for **Deploy LAST ZONE 3D STUDIO frontend**.

When the deployment succeeds, the site will be:

https://dhanushkaprasad2001-max.github.io/last-zone-3d-studio/

## Important limitation

GitHub Pages hosts static frontend files only. It does not run the Python backend or provide an NVIDIA GPU. Photo-to-3D AI generation therefore will not work until the backend is separately deployed on a compatible GPU host and its API address is configured in the frontend. No paid or unlimited free GPU is included.

## Sinhala quick guide

1. ඉහත නමෙන් ZIP එක මේ repository එකේ root එකට upload කරන්න.
2. Settings → Pages → Source එකට ගිහින් **GitHub Actions** තෝරන්න.
3. Actions tab එකේ deployment එක සාර්ථක වෙනකම් බලන්න.
4. ඉන්පසු ඉහත Pages link එකෙන් frontend එක විවෘත කරන්න.

ZIP එකේ මුල් project files වෙනස් කරලා නැහැ.
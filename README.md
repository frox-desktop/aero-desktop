# Aero Desktop

A Frutiger Aero style simulated desktop in the browser: boot screen, login, eight retro system themes (Aero / Vista / XP / 98 / Win7 / Aqua / Ubuntu / DOS), 27 apps, widgets, bubble rain, original synthesized sounds, and Traditional Chinese / Japanese / English UI. All state is stored in `localStorage`; no backend.

Live site: https://qwer5238-cmd.github.io/aero-desktop/

## Run locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

## Notes

- Style homage only. No Microsoft or Apple logos, sounds, or assets are used; artwork and audio are original/generated.
- Weather uses the public Open-Meteo API. RSS and embedded bookmarks depend on third-party CORS / framing policies and may show a fallback link.
- DOS theme is a full-screen terminal; type `WIN` to return to the desktop.

## License

MIT — see [LICENSE](LICENSE). Asset sources: [ASSETS.md](ASSETS.md).

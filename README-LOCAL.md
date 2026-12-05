# Portfolio: monochrome theme

A copy of the live portfolio with the monochrome look: DM Sans for all text,
pill and round buttons, rounded cards, and black, white and greys only. The
navigation is in the bar at the top, as on the live site; the section being
read is shown as a filled pill. Content, sections and behaviour are the same
as the live site.

## Run it

The site is plain HTML, CSS and JavaScript, so any local web server works.
You need Python 3 (check with `python --version`; on some systems it is
`python3` or `py`).

1. Open a terminal in this folder. On Windows: open the folder in File
   Explorer, click the address bar, type `cmd` and press Enter.
2. Run:

   ```
   python -m http.server 8000
   ```

3. Open http://localhost:8000 in a browser.
4. To stop the server, press Ctrl+C in the terminal.

If port 8000 is busy, use another number, for example
`python -m http.server 8080` and http://localhost:8080. In VS Code, the Live
Server extension works too.

If the browser still shows the old bottom bar, reload without the cache:
Ctrl+Shift+R (Cmd+Shift+R on a Mac).

## Where the theme lives

- `assets/theme-dock.css`: the whole theme, loaded after `assets/site.css`.
  (The name is left over from the earlier dock version.) `site.css` and
  `site.js` are unchanged from the live site, so removing that one `<link>`
  in `index.html` brings the old look back.
- `assets/fonts/dm-sans-*.woff2`: DM Sans (SIL Open Font License,
  `assets/fonts/LICENSE-DMSans.txt`), in two weights: 400 for text and 500 for
  names, titles and headings. The dyslexia-friendly font button still switches
  everything to OpenDyslexic.
- `index.html`: two small changes: the theme's `<link>`, and the surname in
  the intro wrapped in a span so it can be set in grey.

## Editing projects

Projects are Markdown files in `content/projects/`. After editing one, run
`node scripts/build.js` (needs Node.js) to rebuild `content/site-content.js`.

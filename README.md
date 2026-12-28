# Web-HTML-Preview

A live preview tool for HTML, CSS and JavaScript/TypeScript. It is one page, and it runs fully in the browser.

## What it does

- Gives you three editors: HTML, CSS and JS / TS.
- Click **Start Live** and the preview panel shows the result straight away.
- TypeScript is compiled in the browser with Babel, so there is nothing to install.
- Drag the divider to resize the editors and the preview. On a wide screen they sit side by side; on a phone they stack.
- Press Tab inside an editor to insert two spaces.

## How to use it

1. Open `index.html` in any modern browser.
2. Write your HTML in the first box, your CSS in the second and your JS or TS in the third.
3. Click **Start Live**.
4. Change the code and click again to see the update.

## Notes

- There is no build step and no server. The whole tool is the single `index.html` file.
- The preview runs in an iframe, so the code you test cannot change the tool around it.
- Babel, Font Awesome and the Cairo font load from public CDNs, so the page needs a connection to load them.

Made by Kevy.

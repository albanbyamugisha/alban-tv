# ALBAN TV: Just Level

The website for ALBAN TV, a channel founded by Alban Byamugisha in Kampala, Uganda. It is a one-page React site built with Anthony Byamugisha.

## What it does

- A title section with the founder's portrait
- The channel trailer, with captions
- The upcoming programmes
- A founder section
- A contact form that opens the visitor's email app with a pre-filled message, plus the email address and social links

## Tech stack

<table>
  <tr>
    <td align="center"><img src="docs/icons/react.svg" width="36" height="36" alt=""><br>React</td>
    <td align="center"><img src="docs/icons/javascript.svg" width="36" height="36" alt=""><br>JavaScript</td>
    <td align="center"><img src="docs/icons/css.svg" width="36" height="36" alt=""><br>CSS</td>
  </tr>
</table>

- React 19 and Vite 8
- Plain CSS in `src/index.css`
- ESLint

## How to run it

You need Node.js and npm.

```sh
npm install
npm run dev      # development server, http://localhost:5173/
npm run build    # production build into dist/
npm run preview  # serve the production build
npm run lint     # ESLint
```

I ran `npm ci`, `npm run build` and `npm run lint` for this README. The build finished and lint reported no problems. I did not look at the site in a browser.

## How it works

Almost all of the text is in `src/content.js`, so change words there. Colours and layout are in `src/index.css`. Each section of the page is one file in `src/components/`.

```text
public/images/   logo, portrait, trailer poster (PNG and WebP)
public/videos/   trailer.mp4 and trailer.vtt (captions)
src/content.js   all the text and links
src/components/  Header, Hero, Strap, Watch, Programmes, Founder, Contact, Footer
src/hooks/       scroll spy for the menu
```

To change a picture or the trailer, replace the file in `public/` and keep the same file name.

## Putting it online

The repository has no deploy workflow. It builds to static files, so any static host works. For GitHub Pages in a project repository, set `base: '/alban-tv/'` in `vite.config.js` first. The assets already use `import.meta.env.BASE_URL`, so they follow the base path.

## Known limits

- `public/sitemap.xml` and `public/robots.txt` still use the placeholder address `albantv.example`.
- `public/videos/trailer.vtt` has placeholder captions. The file says to replace them with the real dialogue.
- The Open Graph tags in `index.html` need full web addresses once the site has a final address.
- The contact form depends on the visitor having an email app set up. Nothing is sent to a server.

<a href="https://codenest-studio.pages.dev/?demo=seating"><img src="cover.svg" width="100%" alt="ÜnnepTér – open the browser demo"></a>

# ÜnnepTér

Arrange a seating plan and print matching place cards.

[Try the demo](https://codenest-studio.pages.dev/?demo=seating) · [More projects](https://codenest-studio.pages.dev/#munkak)

**JavaScript, CSS Grid, Print CSS** · Interface in Hungarian

## Try it

Click two guests to swap their seats. Select a guest and open the print preview to see the updated name and table number.

## How it works

The room and the printable card read the same seating order. Reset restores the sample guest list. No guest information leaves the browser.

## Run locally

Use Node.js 22.12 or later.

```sh
npm test
npm start
```

Open [localhost:4177](http://127.0.0.1:4177/). The server serves the static files in `site/` without a build step.

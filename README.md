<p align="center">
  <img alt="" src="public/icon.svg" width="56" />
</p>
<h1 align="center">QR Code</h1>
<p align="center">
  Turn a link or a message into a QR code, or read one from a picture.
</p>
<p align="center">
  <a href="https://qrcode-generator-react-alpha.vercel.app"><b>Open the site</b></a> ·
  <a href="https://geisiel.com"><b>Portfolio</b></a>
</p>

<p align="center">
  <img alt="A link typed into the generator becomes a QR code, and the reader turns the saved code back into the link" src="src/images/preview.gif" width="720" />
</p>

## What you see

The arrows at the top switch between the generator and the reader.

| Side | What it does |
| --- | --- |
| Generator | Draws the code as you type, and saves it as a PNG image of 600 x 600 pixels |
| Reader | Opens a PNG or JPG picture and shows the text inside its code |

## How it works

Your browser makes and reads the codes, so the text and pictures are never sent to a server.

The text is stored inside the code, so the ones you save keep working even if this site goes offline.

## Limits

- The reader can't use the camera.
- You can't change the colors or add a logo.

## Tech stack

- [React](https://react.dev) 19, with styled-components and Material UI icons
- [react-qr-code](https://github.com/rosskhanas/react-qr-code) draws the code on the page
- [qrcode](https://github.com/soldair/node-qrcode) makes the image you download
- [qr-scanner](https://github.com/nimiq/qr-scanner) reads the pictures

## Running it

You need [Node.js](https://nodejs.org).

```bash
git clone https://github.com/GeisielMelo/qrcode-generator-react.git
cd qrcode-generator-react
npm install
npm run dev
```

The site opens at <http://localhost:5173>.

## License

[MIT](LICENSE)

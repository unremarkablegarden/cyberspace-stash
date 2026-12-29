# The Stash

Inventory for craft and workshop supplies: filament, sheet stock, leather, fabric, glue, hardware. It tracks how much is left, where it is kept, and when it runs low.

Live at [stash.cyberspace.online](https://stash.cyberspace.online).

The app is a single HTML file with no build step, no backend and no runtime dependencies to install. Fonts, icons and libraries are embedded.

## Features

- **Stock:** log what you use or add, or correct the count. Units include grams, millilitres, metres, sheets and pieces. Most changes can be undone from the notification.
- **Weighing:** enter the gross weight and the empty container is subtracted. Countable items can be counted by weight once the weight of one is known.
- **Running low:** set a warning level per item and copy a shopping list. Items with enough history show weekly use and an estimate of the time left.
- **Places:** nest racks, drawers and bins. Typing `Rack A / A3` creates any part that does not exist.
- **Tags:** print QR tags for items and places as a PDF. Layouts: plain A4, L7160 (A4), 5160 (US Letter), and 62 × 29 mm and 40 × 30 mm label printers.
- **Scanning:** use the camera, a photo, a typed code, or a USB or Bluetooth barcode reader. In "Put away" mode, scan several items and then a bin to move them all there.
- **Data:** full JSON backup and restore (items, places, log and preferences), CSV export, and a log of stock changes and moves.
- **Themes:** dark, light, VT320, C64 and LCD.

## Data storage

Data is kept in the browser's `localStorage`, under `stash.v1` (inventory) and `stash.ui` (preferences). Nothing is sent to a server, and nothing syncs between browsers or devices. Clearing site data deletes the inventory, so save a backup from Set-up regularly. Restoring a backup replaces the current inventory, and the preferences if the file contains them.

When the page runs as a Claude artifact with a database, it uses that shared store instead, and everyone with access sees the same inventory.

The first visit shows a sample workshop. It is not saved unless you choose "Keep it".

## Tag codes

Items are coded `S-XXXX` and places `P-XXXX`. By default a tag holds only the code, which the Stash's own scanner reads.

To make tags open from a phone's own camera, enter the page address in Set-up before printing. The tag then holds a link such as `https://stash.cyberspace.online/#s-7f3k`. The link carries only the code, so the phone's browser needs its own copy of the inventory to show the item.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `/` | Find |
| `n` | Add an item |
| `c` | Open the scanner |
| `↑` `↓` | Move through the list |
| `Esc` | Back |

## Browser support

- Camera scanning needs HTTPS or `localhost`. It uses `BarcodeDetector` where available and falls back to jsQR, which reads QR codes but not shop barcodes.
- Reading a USB scale directly needs WebHID, available in Chrome and Edge on desktop. In other browsers, type the reading in.

## Development

Edit `public/index.html`, then serve it locally:

```bash
npx wrangler dev
```

## Versioning

Changes are listed in [CHANGELOG.md](CHANGELOG.md). For a release, update `VERSION` in `public/index.html` and add a changelog entry. The version is shown at the bottom of Set-up and written to each backup.

## Deployment

The site is served as static assets by Cloudflare Workers. The custom domain is set in `wrangler.jsonc`; change `routes` to deploy your own copy.

```bash
npx wrangler deploy
```

## Third-party components

- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4, MIT
- [jsQR](https://github.com/cozmo/jsQR) 1.4.0, Apache-2.0
- [JetBrains Mono](https://github.com/JetBrains/JetBrainsMono) and [Departure Mono](https://github.com/rektdeckard/departure-mono), SIL Open Font License 1.1

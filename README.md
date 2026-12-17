# Meta-Scruber — Browser Tools Collection

A small collection of privacy-focused browser tools. The existing Meta-Scruber app remains at the site root; additional tools live in separate folders under `tools/`.

## Live tools

- **Meta-Scruber** — [Open](https://meta-scruber.vercel.app/) — inspect and remove image/video metadata locally in the browser.
- **DropLink** — [Open](https://meta-scruber.vercel.app/drop-link/) — experimental peer-to-peer file transfer using WebRTC DataChannels. Files are not uploaded to cloud storage by this app.

Browse the collection at [Tools](https://meta-scruber.vercel.app/tools/).

## Repository layout

```text
meta-scruber/
├── metaindex.html             # Existing Meta-Scruber homepage
├── metascript.js              # Existing metadata processing
├── metastyle.css              # Existing styles
├── logo.png
├── tools/
│   ├── index.html              # Tools directory
│   └── drop-link/
│       └── index.html          # DropLink app (self-contained)
├── vercel.json
└── README.md
```

## Adding another tool

1. Create a folder: `tools/<tool-name>/`.
2. Add that tool's `index.html` and its own assets/scripts in that folder.
3. Add a card linking to `/<tool-name>/` or `/tools/<tool-name>/` in `tools/index.html`.
4. Keep each tool self-contained so existing tools remain unaffected.
5. If the new tool needs a special route or backend, document and configure that separately.

Vercel deploys the repository from its connected Git branch. New commits to that branch will trigger deployments when Git integration is enabled.

## DropLink notes

DropLink uses a browser-to-browser WebRTC DataChannel. The two users manually exchange an offer and answer code, so this first version does not need an app-owned signaling server. A public STUN service is used only for network discovery; it does not receive file contents. There is no TURN relay in this version, so some NAT/firewall combinations will fail to connect. Files are transferred in chunks and are not persisted by this website.

- Maximum file size in this version: 1 GB.
- Both users must keep the page open during the transfer.
- Received chunks are held in browser memory until the download is created; very large files need sufficient device memory.
- Transfer does not automatically resume after a disconnection.
- WebRTC encrypts the peer data channel in transit. Share offer/answer codes privately.

## Privacy

Meta-Scruber and DropLink are designed for in-browser processing/transfer. Hosting the static web pages on Vercel does not mean the selected files are uploaded to Vercel. Normal website requests and connection setup still involve network services as described in each tool.

## License

MIT. See [LICENSE](LICENSE).

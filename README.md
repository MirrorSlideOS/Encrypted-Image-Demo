# ShockOS // Encrypted Image Gate

A tiny, local-first static web app: a demo image is **AES-GCM encrypted before it is ever shown**. The page displays only the ciphertext as scrambled noise until the player beats **level 1 of a mini-game**; on the win the image is decrypted and revealed automatically.

Neon purple + cyan ShockOS look. One file, no backend, no external requests, no libraries, no storage.

## How it works

1. On load, a neon image is drawn on an **offscreen** canvas (locally generated, no URLs). Its RGBA pixels are encrypted with Web Crypto **AES-256-GCM** (random 96-bit IV, non-extractable key held in memory). The plaintext copy is zero-filled and the offscreen canvas is discarded.
2. The visible canvas shows the raw **ciphertext bytes as RGB noise**. The image never reaches the screen in the clear before the gate is cleared.
3. **Level 1 (drone hunt):** destroy 5 drones within 30 seconds by clicking/tapping them. Lose and you can retry.
4. On a win, the ciphertext is decrypted with the in-memory key and swept onto the canvas.
5. **Reset gate** discards the decrypted pixels and shows the noise again.

You can also **Choose image** to encrypt and lock your own picture (it is read locally, center-cropped to 360x360, and never uploaded), or return to the **Demo art**.

## Run / deploy

- Locally: `python3 -m http.server 8000` in this folder, then open http://localhost:8000/ . (Opening `index.html` directly usually works too.)
- GitHub Pages: push `index.html` and `README.md` to the repo root, then Settings > Pages > Deploy from branch > `main` / `(root)`.

Web Crypto needs a secure context: `https://` (Pages), `http://localhost`, or `file://` in most browsers.

## Limitations

- This is a **game-mechanic demo, not security**. The key lives in the same page's memory, so anyone who can run or edit the page's JavaScript can decrypt it. Nothing here protects real secrets.
- Only one mini-game and one level.
- Uploaded images are downscaled/cropped to 360x360 and held only in memory; a page reload returns to the demo art in its locked state (no persistence).
- Needs a modern browser with Web Crypto and `createImageBitmap`.

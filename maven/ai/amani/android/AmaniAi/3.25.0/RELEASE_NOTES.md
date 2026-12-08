## amani-kyc 3.25.0

### What's Changed

- feature: **Document capture guidance (experimental)** — `IDCapture.enableGuidance(IDCaptureGuidance)` shows guide messages on the auto capture screen (document not detected, blurry, too small, phone not stable, out of frame, capturing). `IDCaptureGuidance.Builder` sets the texts, colours and text orientation (`HORIZONTAL` / `VERTICAL` / `AUTO`); values not set come from the remote config. The guidance applies to the next `start()` only. Without it, auto capture works as before.
- feature: **MRZ request timeout** — `IDCapture.getMRZ` improve timeout, after 40 seconds without a result and calls `onError` once with error code `10909`. The new `getMRZ(type, timeoutSeconds, onComplete, onError)` overload changes the limit (minimum 15 seconds).
- feature: **Selfie capture loader and screen flash** — `Selfie.setCaptureLoaderColor` (colour resource or `#RRGGBB` / `#AARRGGBB`) sets the loader shown while a manual selfie is processed; `Selfie.setScreenFlashEnabled` turns the screen flash on capture on or off.
- feature: **Residence permit card guides** — `TUR_ID_3` and `TUR_ID_5` capture screens show where the face photo (front) and the QR code (back) are on the card.
- change: **Mirrored selfies** — saved selfies (manual and auto) are now mirrored like the front camera preview, so the image matches what the user saw.
- fix: **MRZ result delivery** — `getMRZ` now returns the result even when it is not delivered through the event stream.

### Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `AmaniAi-3.25.0-sources.jar` | `3aa0d924d1fd9cadbba4035fff7114b0bffe2df60e785e5ed360659a0beac383` |
| `AmaniAi-3.25.0.aar` | `507291f9265cb5c2657ae5b1362af8d1cc21a9a4ec9f3ff842f638b49945b39a` |
| `AmaniAi-3.25.0.pom` | `e3743bf8dc53d9029f74becd7c4f50b137817f380c7898b6535e39aef8f39a7a` |

Verify a downloaded file:

```bash
shasum -a 256 AmaniAi-3.25.0.aar
```

or, with `SHA256SUMS` from this release in the same folder (checks the files you have):

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

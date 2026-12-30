## amani-kyc 3.30.0

### What's Changed

- change: **Minimum Android version** — the SDK now requires `minSdk 24` (Android 7.0), previously 23.
- fix: **ID auto capture** — auto capture no longer falls back to manual capture in minified builds made with Android Gradle Plugin 9.
- improvement: **Android Gradle Plugin 9** — apps can now build with Android Gradle Plugin 9.
- change: **LiteRT update** — `litert` and `litert-api` updated from 2.1.6 to 2.5.0.
- change: **LiteRT support libraries** — `litert-support-api` and `litert-metadata` updated from 1.4.2 to 2.5.0. The support classes moved from `org.tensorflow.lite.support` to `com.google.ai.edge.litert.support`.
- improvement: **Fewer permissions** — the SDK no longer adds `FOREGROUND_SERVICE` and `FOREGROUND_SERVICE_DATA_SYNC` to the app.
- improvement: **Smaller native libraries** — about 2.3 MB less on `arm64-v8a` devices (uncompressed).
- improvement: **Bundled R8 rules** — updated for LiteRT and ML Kit; no change is needed in the app.

### Checksums (SHA-256)

| File | SHA-256 |
|---|---|
| `AmaniAi-3.30.0-sources.jar` | `e06600a4d5484812a84c6db0a2b63c3405d6293b7d59cfb7bbca1ae4a861acea` |
| `AmaniAi-3.30.0.aar` | `415e7caa9a5ef26d61140546d45ec9b4f1dc4d802dbbc89ca6bf70d26fb28fc7` |
| `AmaniAi-3.30.0.pom` | `e34c9c417a0a639b9002c53c4cc1ac8c9c9eee3fdd1e06f9ef7131a3a5e73a0a` |

Verify a downloaded file:

```bash
shasum -a 256 AmaniAi-3.30.0.aar
```

or, with `SHA256SUMS` from this release in the same folder (checks the files you have):

```bash
shasum -a 256 -c SHA256SUMS --ignore-missing
```

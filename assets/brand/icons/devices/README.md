# Device category icons

Line icons for the device categories a test bench configures and graphs.

| File | Category | Suggested accent |
| --- | --- | --- |
| `meter.svg` | Optical power meter / gauge | `#2E8B57` |
| `source.svg` | Voltage or current source | `#D9A441` |
| `switch.svg` | Optical switch / routing | `#4A90D9` |
| `analyzer.svg` | DCA / eye diagram / scope | `#9B6DD6` |
| `spectrum.svg` | OSA / spectrum | `#2FB6A0` |
| `proxy.svg` | Proxy or share route | `#6B7280` |
| `device.svg` | Generic instrument | `#8A8F98` |

## Rules

- 24 × 24 viewBox.
- 1.6 px rounded stroke on a transparent fill.
- Prefer one clear silhouette or signal shape; avoid adding instrument text.
- Every file uses `currentColor`: the host application tints the icon at render
  time from its own theme, so the source carries no baked colour.

# awesome-m5stack-triviapod

EspHub projects and firmware examples for **M5Stack TriviaPOD** (`m5stack/triviapod`).

## Supported Boards

| Board ID | Model | SoC | Flash | PSRAM |
|---|---|---|---|---|
| `m5stack/triviapod` | M5Stack TriviaPOD | `esp32s3` | 32 MB (Quad) | Octal |

## Projects

| Slug | Name | Boards | EspHub Project ID |
|---|---|---|---|
| `chip-info` | TriviaPOD Chip Info | `m5stack/triviapod` | `c7bd2326-9541-4120-a9dc-60b3c8031651` |

## Local Validation & Build

```bash
npm run validate
npm test
python3 scripts/build.py --all --out dist
```

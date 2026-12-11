# FourthPyramid Firmware — G500

Firmware images for the G500 device (MIPS / OpenWrt, u-boot legacy uImage).

| File | Kernel | Compression | Build (per uImage header) |
|------|--------|-------------|----------------------------|
| `abujaser-bank1.bin` | Linux 5.15.137 | LZMA | 2026-07-22 |
| `basem-any-bank.bin` | Linux 6.6.144 | LZMA | 2026-07-24 |
| `horus-1.00.07-bank1.bin` | Linux 5.15.167 | None | 2024-09-23 |
| `horus-1.00.07-bank2.bin` | Linux 5.15.167 | None | 2024-09-23 |

Load address / entry point for all images: `0x80001000`.

## Verify integrity

```bash
sha256sum -c SHA256SUMS.txt
```

## Files

- `SHA256SUMS.txt` — SHA-256 checksums for all firmware images above.

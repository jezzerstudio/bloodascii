# bloodascii

Image to ASCII art, written in [Blood](https://blood-lang.org/), the
pre-alpha systems language from Anomaly (the OpenCode team). Built on
2026-12-30 against **Blood 0.0.28**. Blood is early pre-alpha with no
backward compatibility, so expect this code to need changes as the language
moves.

## Usage

```
bloodascii [OPTIONS] [FILE]
  --width N     output columns (default 80)
  --chars RAMP  character ramp, dark to bright (default " .:-=+*#%@")
  --invert      invert brightness (for light terminals)
  --color       ANSI truecolor foreground per character
  --help / --version
```

Reads stdin when FILE is omitted or `-`.

```sh
bloodascii --width 100 photo.jpg
bloodascii --color --width 60 logo.png
cat image.ppm | bloodascii --invert
```

## Formats

PPM/PGM (`P2`/`P3`/`P5`/`P6`, including 16-bit samples and `#` comments)
are parsed by hand in `main.blood`. Everything else — PNG, JPEG, GIF, BMP
and the rest of Blood's first-party `pkg/image` decoder — goes through that
package, which returns straight RGBA; alpha is composited over black.
Downscaling is a plain box average, and output height is halved to
compensate for terminal cell aspect ratio.

## Limits, honestly

- The binary is 928 KB, mostly the `pkg/image` decoder; the ASCII renderer
  itself is small. A PNM-only build would be far smaller.
- No dithering, no braille/block glyph modes, no edge detection.
- Animated formats render their first frame only (whatever `pkg/image`
  returns).

## Build

```sh
blood check
blood test
blood build -o ./bloodascii   # 928 KB on Linux x86-64
```

## License

MIT

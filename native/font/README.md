# Canvas font

`Canvas` draws text with DejaVu Sans 2.37 (the font matplotlib uses by default), from
<https://github.com/dejavu-fonts/dejavu-fonts/releases/tag/version_2_37>, under its licence in
`LICENSE` (Bitstream Vera licence; DejaVu's changes are public domain).

It is subset to what charts and math text need, so the plugin stays small (34 KB instead of
757 KB): Basic Latin, Latin-1, Greek letters, en and em dashes, curly quotes, bullet, ellipsis,
daggers, per mille, the minus sign, and math symbols (operators, relations, arrows, set and
logic signs, ∑ ∏ ∫ √ ∂ ∇ ∞, ℝ ℕ ℤ ℚ ℂ, ħ ℓ ⟨ ⟩), with kerning and without hinting:

```sh
pyftsubset DejaVuSans.ttf \
  --unicodes="U+0020-007E,U+00A0-00FF,U+0391-03A9,U+03B1-03C9,U+2013,U+2014,U+2018-201D,U+2022,U+2026,U+2212,U+2264,U+2265,U+00D7,U+221E,U+00AC,U+00F7,U+0127,U+2020,U+2021,U+2030,U+2032,U+2102,U+2113,U+2115,U+211A,U+211D,U+2124,U+2190,U+2191,U+2192,U+2193,U+2194,U+21A6,U+21D0,U+21D2,U+21D4,U+2200,U+2202,U+2203,U+2205,U+2207,U+2208,U+2209,U+220F,U+2211,U+2213,U+2216,U+2217,U+2218,U+221A,U+221D,U+2220,U+2225,U+2227,U+2228,U+2229,U+222A,U+222B,U+223C,U+2248,U+225C,U+225D,U+2260,U+2261,U+226A,U+226B,U+2282,U+2283,U+2286,U+2287,U+2295,U+2297,U+22A5,U+22C5,U+22C6,U+22EF,U+25B3,U+27E8,U+27E9" \
  --layout-features=kern --no-hinting --desubroutinize --output-file=DejaVuSans-subset.ttf
```

(`pyftsubset` is part of [fontTools](https://github.com/fonttools/fonttools).) The plugin
compiles the font in, from `dejavu_sans.h`, so compiled programs need no font file. After
changing the font, regenerate the header:

```sh
{ echo "// DejaVu Sans 2.37, subset for clay-image's Canvas (see font/README.md)."
  echo "// Generated with: xxd -i DejaVuSans-subset.ttf; do not edit."
  xxd -i -n dejavu_sans_ttf DejaVuSans-subset.ttf |
    sed 's/^unsigned char/static const unsigned char/; s/^unsigned int/static const unsigned int/'
} > dejavu_sans.h
```

Characters the font lacks are drawn as its empty box.

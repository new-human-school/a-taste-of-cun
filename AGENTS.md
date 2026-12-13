# A Taste of Cun

Use the bundled Noto Sans Cuneiform font for the cover mark. Keep 𒈗 above
𒊩 on the title page in `remembering-sumerian.tex` and on the print wrap in
`cover.tex` and the ebook title page in `scripts/ebook-source.py`.

Keep the Heisig-style explanations in `src/sumerian-heisig-*.json`.
Set them in reference blue (`#0046AA`) through `\SignEntry` in `layout.tex`
and `.mnemonic` in `ebook.css`. Keep the reader guide consistent with both
editions.

Run `make build cover` to rebuild `build/remembering-sumerian.pdf` and
`build/publish/a-taste-of-cun-cover-vectorized.pdf`. The cover command derives
the spine width from the rebuilt interior.

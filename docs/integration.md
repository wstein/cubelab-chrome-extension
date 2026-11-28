# Integration contract

How links are built for CubeLab and how the extension avoids acting on CubeLab itself. Back to the [README](../README.md).

See [SSE_NOTATION.md](SSE_NOTATION.md) for the Randelshofer move-family mappings,
size rules, supported operators, and validation against CubeLab's SSE updates.

See [SIGN_NOTATION.md](SIGN_NOTATION.md) for SiGN numbered layers, lowercase
blocks, ranges, and opposite-face/full-cube translations.

See [FINGERPRINT.md](FINGERPRINT.md) for the machine-readable hint that
CubeAssembler publishes: its moves and size are linked directly instead of
scraping the visible Moves line.

Reviewed CubeLab source at commit `e8b8ef45b348a91104b7402238556296eeac03ff` on 2026-09-15:

- [URL state reader/writer](https://github.com/wstein/cubelab/blob/e8b8ef45b348a91104b7402238556296eeac03ff/src/client/store.ts): `moves`, `alg`, `size`, `dialect`, `lowercase`, `scheme`.
- [Notation compatibility](https://github.com/wstein/cubelab/blob/e8b8ef45b348a91104b7402238556296eeac03ff/docs/move-notation-compatibility.md).
- [ACube state format](https://github.com/wstein/cubelab/blob/e8b8ef45b348a91104b7402238556296eeac03ff/docs/acube-notation.md).
- [Orbit64](https://github.com/wstein/cubelab/blob/e8b8ef45b348a91104b7402238556296eeac03ff/docs/orbit64.md).

Moves go to `/cubelab/workbench#moves=…`; states/cycles go to `/cubelab/#alg=…`. Nondefault sizes and known dialects are carried in the fragment. Twizzle widget setup algorithms are carried in `alg` alongside `moves`. CubeLab-specific parameters are added only for the default CubeLab host/path, not arbitrary custom destinations. `{notation}` and optional `{size}` placeholders support custom URL templates.

## Orbit64 V2 candidates

A token labeled `orbit64v2: <token>` (or `=`) is sent as `#orbit64v2=<token>`, for example `#orbit64v2=AAAAA`, only when CubeLab can import it: a color token whose length is 5, 12, 27, or 42 (framed 2×2 through 5×5). A canonical token such as `AAAA`, a picture token, or a larger size is not linked. The parameter value is the token, not the label. `alg` is omitted, so a V2 token is not placed in the setup field that CubeLab also uses for moves. The `size` fragment parameter carries the registry cube size when it is not 3. A widget setup with the same label uses `orbit64v2` instead of `alg`. A labeled setup whose token is not in a registry range, or whose size differs from the moves, suppresses the link.

`readCubeLabHash` reads that parameter back from a `https://wstein.github.io/cubelab` URL or from a raw `#orbit64v2=` hash, and keeps `moves`, `lowercase`, and `dialect` on the link it builds. Those notation settings outrank the extension's own. A link with no `lowercase` parameter stays CubeLab's Wide default. The notation tester uses it before the ordinary detector. CubeLab's own hash reader treats a present `orbit64v2` parameter as the setup and ignores `alg`.

## CubeLab self-exclusion

The official `wstein.github.io/cubelab/` path is excluded in the manifest. A
runtime guard also recognizes mirrors, development servers and SPA navigation.
The preferred portable signal is this standard head element:

```html
<meta name="application-name" content="CubeLab" />
```

Until CubeLab publishes that metadata, the extension recognizes the complete
current converter shell: `main[data-converter]` containing `data-size-control`,
`textarea[data-input]` and `data-workspace-tab`. A title, favicon, stylesheet
path or lone generic data attribute is intentionally insufficient, because it
could suppress unrelated pages. If either runtime marker appears after load,
existing extension badges are removed and the original text nodes restored.

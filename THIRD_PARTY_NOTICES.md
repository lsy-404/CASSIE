# Third-party notices

| Component | License | Source |
| --- | --- | --- |
| platform-kit Fluent 0.2.6 | Apache-2.0 | https://github.com/lsy-404/platform-kit/tree/fluent-v0.2.6 |
| Vue 3.5.43 | MIT | https://github.com/vuejs/core/tree/v3.5.43 |
| vue-i18n 11.4.13 and Intlify runtime modules | MIT | https://github.com/intlify/vue-i18n |
| SoundTouchJS core and Lanczos interpolation 2.1.1 | MPL-2.0 | https://github.com/cutterbl/SoundTouchJS |
| htmlparser2 12.0.0, dom-serializer, domelementtype, domhandler, domutils and entities | MIT AND BSD-2-Clause | https://github.com/fb55/htmlparser2 |
| ogg-opus-decoder 1.7.5 and Opus decoder/common modules | MIT | https://github.com/eshaz/wasm-audio-decoders |
| codec-parser | LGPL-3.0 | https://github.com/eshaz/codec-parser |
| libopus | BSD-3-Clause | https://opus-codec.org/license/ |
| ffmpeg.wasm wrapper 0.12.15 | MIT | https://github.com/ffmpegwasm/ffmpeg.wasm |
| ffmpeg.wasm core 0.12.10 | GPL-2.0-or-later | https://github.com/ffmpegwasm/ffmpeg.wasm/tree/v0.12.10 |
| phonemizer.js 1.2.1 wrapper | Apache-2.0 | https://github.com/xenova/phonemizer.js |
| eSpeak NG pronunciation engine and data | GPL-3.0-or-later | https://github.com/espeak-ng/espeak-ng |
| Echogarden 3.4.0 offline alignment | MIT AND GPL-3.0-or-later | https://github.com/echogarden-project/echogarden |
| nspell 2.1.5 and is-buffer | MIT | https://github.com/wooorm/nspell |
| dictionary-en 4.0.0 Hunspell data | MIT AND BSD | https://github.com/wooorm/dictionaries/tree/main/dictionaries/en |
| dictionary-en-gb 3.0.0 Hunspell data | MIT AND BSD | https://github.com/wooorm/dictionaries/tree/main/dictionaries/en-GB |
| WORLD vocoder at `d625e7608ca23a870018f01e7c562ac683d9847f` | modified BSD | https://github.com/mmorise/World/tree/d625e7608ca23a870018f01e7c562ac683d9847f |
| Emscripten 6.0.10 generated runtime, libc++/libc++abi and musl | MIT OR NCSA; Apache-2.0 WITH LLVM-exception; MIT/BSD | https://github.com/emscripten-core/emscripten/tree/6.0.10 |
| SCP: Secret Laboratory CASSIE audio, Ogg Opus adaptations (`public/audio/*.opus`) | CC BY-SA 3.0 | https://scpslgame.com/ ; notice in `public/audio/LICENSE.txt`, text in `data/licenses/CC-BY-SA-3.0.txt` |
| SCP Foundation emblem (`public/favicon.svg`, `public/favicon.ico`, `public/apple-touch-icon.png`) | CC BY-SA 3.0 | https://commons.wikimedia.org/wiki/File:SCP_Foundation_(emblem).svg |

The FFmpeg core is used unmodified from the pinned npm package. Its source, library build recipes and build configuration are maintained in the linked upstream repository. The core's constituent libraries retain their respective licenses; upstream licensing and source details: https://ffmpegwasm.netlify.app/docs/overview/ .

The WebAssembly decoder's distributed bundle retains its original copyright notices. MIT metadata and source are available in the locked npm packages and linked upstream repository. Runtime library license texts are served under `public/licenses/`.

SoundTouchJS is used unmodified from the pinned package to adjust speech duration independently of pitch. Its source is included in the published npm package and the linked upstream repository.

The pinned phonemizer package embeds the eSpeak NG engine and English pronunciation data. Its wrapper source and embedded engine are available in the linked upstream repository. Echogarden is used only to prepare the phoneme timestamps, and is not shipped as a browser dependency. Reproduction commands are in `scripts/README.md`.

WORLD source is linked at the exact revision above and built into the shipped WebAssembly module by the project-owned AGPL-3.0 under Responsible Source C ABI wrapper. Its modified-BSD copyright and disclaimer are retained in `src/audio/world/vendor/LICENSE.txt` and `public/licenses/world.txt`. Rebuild with `node scripts/build-world.mjs` under the pinned Emscripten SDK; see `scripts/README.md`.

SCP: Secret Laboratory audio: Northwood Studios and credited contributors, https://scpslgame.com/ . Original recordings extracted from the locally installed game; derived Ogg Opus copies (mono, 48 kbit/s VBR, some clips cut to excerpts) are distributed under CC BY-SA 3.0 as specified by the installed `license.txt`, with the notice in `public/audio/LICENSE.txt` and the legal code in `data/licenses/CC-BY-SA-3.0.txt`. Extraction and encoding details are recorded in `data/`. The AGPL-3.0 under Responsible Source program license does not cover this audio. This project is an independent fan tool.

SCP Foundation emblem: "SCP Foundation (emblem).svg", Wikimedia Commons, https://commons.wikimedia.org/wiki/File:SCP_Foundation_(emblem).svg , retrieved 2026-10-06. The original logo was designed by far2 (based on a free "Mad Science" vector asset, itself based on the ESD warning symbol, per the Commons file page) and the first high-resolution PNG was made by Aelanna; the Commons file page marks it CC BY-SA 3.0 (and as a simple shape), citing the license of the SCP Wiki, https://creativecommons.org/licenses/by-sa/3.0/ . The icon files are modified from the original: recoloured white on a dark rounded square, ring, outline and arrow strokes thickened, and rasterized to ICO and PNG by `scripts/build-icons.mjs`. The icon is licensed under CC BY-SA 3.0 and is separate from the project's AGPL-3.0 under Responsible Source code license. Details: `data/licenses/README.md`.

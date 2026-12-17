# Third-party notices

## Belly-laugh sprite

"奶蛙仰头捧腹大笑" (sticker s031), by WencueCryforme (NaiWa-Universe).

- Source: <https://naiwa.meme/sticker/s031/>
- License stated on the source page: MIT
- Changes: cropped to the character, background and ground shadow removed, resized, and embedded as WebP in `client.js`.

MIT License

Copyright (c) WencueCryforme (NaiWa-Universe)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Side-view running animation

The `running-right` frames from [timerring/codex-pet-naiwa](https://github.com/timerring/codex-pet-naiwa).

- Source: <https://github.com/timerring/codex-pet-naiwa>
- License: MIT
- Changes: eight frames cropped from `naifrog/web-spritesheet.png`, resized, converted to an animated GIF, and embedded in `client.js`.

MIT License

Copyright (c) 2026 timerring

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Background-removal engine

The automatic background removal runs locally in the browser and bundles:

- The U-2-Netp salient-object model, Apache License 2.0. The bundled copy is modified for WebGL compatibility; see `licenses/U2Netp-NOTICE.md`, `licenses/Apache-2.0.txt`, and the model source details in `licenses/rmbg-webgpu-THIRD_PARTY_NOTICES.md`.
- `@planby-tech/rmbg-webgpu` 0.2.1, MIT. See `licenses/rmbg-webgpu-LICENSE.txt` and `licenses/rmbg-webgpu-THIRD_PARTY_NOTICES.md`.
- ONNX Runtime Web 1.27.0, MIT. See `licenses/onnxruntime-LICENSE.txt` and `licenses/onnxruntime-ThirdPartyNotices.txt`.

The engine is embedded in `client.cutout.js` and loaded lazily when an image is added. Images are processed locally; the model and runtime are local package content.

## User-supplied images

The front/idle and static side sprites, plus the plugin icon, are cut out from the reference turnaround sheet supplied by the user. The second Idle built-in is the idle image the user added through settings: the plugin's 797 × 912 transparent WebP cutout, embedded unchanged alongside the original idle built-in. The dragged (dejected) sprite is derived from an AI-generated dragged-pose image supplied by the user (the source carries a "豆包AI生成" mark). The source already had a transparent background; the bottom-right watermark was removed, and the character was cropped and resized. The built-in home wallpaper is the image supplied by the user, embedded as WebP data in `client.js`. The Notice state's built-in sprite is cut out from the standing-pose image supplied by the user; its white background was removed locally, the character was trimmed, and it was embedded as a 179 × 360 transparent WebP in `client.js`. These images were supplied by the user; this plugin makes no ownership claim. 奶蛙/奶娃 is a fan-created meme character; this plugin is not affiliated with the original rights holders.

## User-supplied audio

The built-in Dragged, Laughing, and Notice voices are the user's previously configured audio files: `猴辣.wav`, `奶蛙大笑1.wav`, and `嘎嘎滴辣虾.wav`. They are embedded unchanged as PCM WAV data in `client.js`. These sounds were supplied by the user; this plugin makes no ownership claim.

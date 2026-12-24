# Third-party notices

Crimson Kitsune DJ Studio is proprietary software (see LICENSE). It is built with the open-source components
below. Each one is licensed under its own license, and nothing in the Crimson Kitsune license limits your rights
under those licenses for those components. The full license texts ship with the app:

- **Electron and Chromium:** `LICENSE.electron.txt` and `LICENSES.chromium.html` in the install folder.
- **JavaScript packages:** in each package's folder inside the app, and at the links below.
- **FFmpeg:** `resources/app.asar.unpacked/node_modules/ffmpeg-static/ffmpeg.exe.LICENSE` in the install folder.

## Runtime

| Component | Version | License | Source |
|---|---|---|---|
| Electron (includes Chromium and Node.js) | 45.8.2 | MIT (Chromium: BSD-3-Clause and others) | <https://github.com/electron/electron> |
| FFmpeg (`ffmpeg.exe`, used for streaming) | 6.1.1 essentials build by gyan.dev | GPL-3.0-or-later | <https://ffmpeg.org/download.html#releases>, build details: <https://www.gyan.dev/ffmpeg/builds/> |

### About FFmpeg

The app runs FFmpeg as a separate program (`ffmpeg.exe`) to encode and send live streams. FFmpeg is free software
licensed under the GNU General Public License version 3 or later. You may copy, change and share `ffmpeg.exe`
under the terms of that license. The FFmpeg source code for version 6.1.1 is at
<https://ffmpeg.org/releases/ffmpeg-6.1.1.tar.xz>, and the configuration and library versions of this build are in
`ffmpeg.exe.README` next to it. To ask for a copy of the complete corresponding source code, open an issue at
<https://github.com/FumikoEcho/crimson-kitsune-releases/issues>.

## JavaScript packages bundled with the app

| Package | Version | License | Source |
|---|---|---|---|
| @borewit/text-codec | 0.2.3 | MIT | <https://github.com/Borewit/text-codec> |
| @derhuerst/http-basic | 8.2.4 | MIT | <https://github.com/derhuerst/http-basic> |
| @tokenizer/token | 1.0.0 | MIT | <https://github.com/Borewit/tokenizer-token> |
| @types/node | 10.17.60 | MIT | <https://github.com/DefinitelyTyped/DefinitelyTyped> |
| @types/react | 19.3.4 | MIT | <https://github.com/DefinitelyTyped/DefinitelyTyped> |
| agent-base | 6.0.2 | MIT | <https://github.com/TooTallNate/node-agent-base> |
| argparse | 2.0.1 | Python-2.0 | <https://github.com/nodeca/argparse> |
| buffer-from | 1.1.2 | MIT | <https://github.com/LinusU/buffer-from> |
| builder-util-runtime | 9.7.0 | MIT | <https://github.com/electron-userland/electron-builder> |
| caseless | 0.12.0 | Apache-2.0 | <https://github.com/mikeal/caseless> |
| concat-stream | 2.0.0 | MIT | <http://github.com/maxogden/concat-stream> |
| csstype | 3.2.4 | MIT | <https://github.com/frenic/csstype> |
| debug | 4.4.3 | MIT | <https://github.com/debug-js/debug> |
| electron-updater | 6.8.11 | MIT | <https://github.com/electron-userland/electron-builder> |
| env-paths | 2.2.1 | MIT | <https://github.com/sindresorhus/env-paths> |
| ffmpeg-static | 5.3.0 | GPL-3.0-or-later | <https://github.com/eugeneware/ffmpeg-static> |
| fs-extra | 10.1.0 | MIT | <https://github.com/jprichardson/node-fs-extra> |
| graceful-fs | 4.2.12 | BlueOak-1.0.0 | <https://github.com/isaacs/node-graceful-fs> |
| http-response-object | 3.0.2 | MIT | <https://github.com/ForbesLindesay/http-response-object> |
| https-proxy-agent | 5.0.1 | MIT | <https://github.com/TooTallNate/node-https-proxy-agent> |
| ieee754 | 1.2.1 | BSD-3-Clause | <https://github.com/feross/ieee754> |
| inherits | 2.0.4 | ISC | <https://github.com/isaacs/inherits> |
| js-yaml | 4.3.3 | MIT | <https://github.com/nodeca/js-yaml> |
| jsonfile | 6.2.1 | MIT | <git@github.com:jprichardson/node-jsonfile> |
| lazy-val | 1.0.5 | MIT | <https://github.com/develar/lazy-val> |
| lodash.escaperegexp | 4.1.2 | MIT | <https://github.com/lodash/lodash> |
| lodash.isequal | 4.5.0 | MIT | <https://github.com/lodash/lodash> |
| media-typer | 2.0.0 | MIT | <https://github.com/jshttp/media-typer> |
| ms | 2.1.3 | MIT | <https://github.com/vercel/ms> |
| music-metadata | 13.6.5 | MIT | <https://github.com/Borewit/music-metadata> |
| openai | 7.82.1 | Apache-2.0 | <https://github.com/openai/openai-node> |
| parse-cache-control | 1.0.1 | BSD | <https://github.com/roryf/parse-cache-control> |
| progress | 2.0.3 | MIT | <https://github.com/visionmedia/node-progress> |
| react | 19.3.1 | MIT | <https://github.com/react/react> |
| react-dom | 19.3.1 | MIT | <https://github.com/react/react> |
| readable-stream | 3.6.2 | MIT | <https://github.com/nodejs/readable-stream> |
| safe-buffer | 5.1.2 | MIT | <https://github.com/feross/safe-buffer> |
| sax | 1.8.1 | BlueOak-1.0.0 | <ssh://git@github.com/isaacs/sax-js> |
| scheduler | 0.28.0 | MIT | <https://github.com/react/react> |
| semver | 7.7.4 | ISC | <https://github.com/npm/node-semver> |
| string_decoder | 1.1.1 | MIT | <https://github.com/nodejs/string_decoder> |
| strtok3 | 10.10.1 | MIT | <https://github.com/Borewit/strtok3> |
| tiny-typed-emitter | 2.1.0 | MIT | <https://github.com/binier/tiny-typed-emitter> |
| token-types | 6.2.1 | MIT | <https://github.com/Borewit/token-types> |
| typedarray | 0.0.6 | MIT | <https://github.com/substack/typedarray> |
| undici | 7.30.5 | MIT | <https://github.com/nodejs/undici> |
| universalify | 2.0.1 | MIT | <https://github.com/RyanZim/universalify> |
| util-deprecate | 1.0.2 | MIT | <https://github.com/TooTallNate/util-deprecate> |
| win-guid | 0.2.1 | MIT | <https://github.com/Borewit/win-guid> |
| zod | 4.6.7 | MIT | <https://github.com/colinhacks/zod> |
| zustand | 5.1.1 | MIT | <https://github.com/pmndrs/zustand> |

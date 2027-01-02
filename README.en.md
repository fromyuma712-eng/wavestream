# WaveStream

[![license: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![platform: web browser](https://img.shields.io/badge/platform-web%20browser-lightgrey.svg)

[日本語](README.md) | English

A browser tool that converts audio (MP3, M4A, the sound of MP4 video, OGG, AAC) to uncompressed Linear PCM WAV. It is a single HTML file, and the interface is in Japanese.

Try it: <https://wavestream.pages.dev>

## Features

- Files never leave your device. Decoding, resampling and writing all happen in the browser
- 16-bit output. Sample rate: unchanged, 48,000 Hz or 44,100 Hz. Channels: unchanged, stereo or mono
- Resampling is skipped when the output settings match the input
- No third-party libraries. Supported input formats depend on your browser's codecs

## Usage

Open `index.html` in a browser.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) and [SECURITY.md](SECURITY.md). Issues in English or Japanese are welcome.

## Use of AI

The code was written with the help of generative AI. The author set the requirement (conversion to uncompressed WAV entirely on the device) and checked that it works.

## License

[MIT](LICENSE). The embedded IBM Plex fonts are under the SIL Open Font License 1.1 ([OFL.txt](OFL.txt)).

# sherpa-sense-voice-int8-2024-07-17

Initial lightweight SoriShelf Android offline transcription model release.

This release uses the upstream `sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17` model. The upstream archive contains `model.int8.onnx`; SoriShelf publishes it as `model.onnx` so the current Android downloader can use it without code changes.

## Assets

- `model.onnx` - 239,233,841 bytes
- `tokens.txt` - 315,894 bytes
- `manifest.json`
- `SHA256SUMS`
- `LICENSE.upstream`
- `README.upstream.md`

## App Integration

```bash
flutter build apk \
  --dart-define=SORISHELF_SHERPA_MODEL_BASE_URL=https://github.com/moagalstudio/sorishelf-models/releases/download/sherpa-sense-voice-int8-2024-07-17
```

## Compatibility

- SoriShelf Android: `>=0.1.0`
- Audio input: 16 kHz mono WAV
- Runtime: `sherpa_onnx`
- Language config: `ko` for Korean, `en` for English

## Verification

- [ ] Fresh install downloads `model.onnx` and `tokens.txt`
- [ ] Korean short memo transcribes without empty output
- [ ] English short memo transcribes without empty output
- [ ] Missing/failed download state is handled in the detail screen
- [ ] SHA-256 checksums match release assets

## License And Attribution

Redistributed model assets must keep upstream attribution and model names.

- Model weights: FunASR Model Open Source License Agreement 1.1
- Runtime project: `k2-fsa/sherpa-onnx`
- Source model project: `FunAudioLLM/SenseVoice`

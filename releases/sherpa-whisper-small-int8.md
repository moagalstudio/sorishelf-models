# sherpa-whisper-small-int8

Whisper small int8 SoriShelf Android offline transcription model release.

This release replaces the default SenseVoice ASR model for better Korean/English mixed transcription. SoriShelf expects the Whisper files to be published with the exact asset names below.

## Assets

- `encoder.int8.onnx` - TODO bytes
- `decoder.int8.onnx` - TODO bytes
- `tokens.txt` - TODO bytes
- `manifest.json`
- `SHA256SUMS`
- `LICENSE.upstream`
- `README.upstream.md`

## App Integration

```bash
flutter build apk \
  --dart-define=SORISHELF_SHERPA_MODEL_BASE_URL=https://github.com/moagalstudio/sorishelf-models/releases/download/sherpa-whisper-small-int8
```

## Compatibility

- SoriShelf Android: `>=0.1.0`
- Audio input: 16 kHz mono WAV
- Runtime: `sherpa_onnx`
- ASR config: `OfflineWhisperModelConfig`, `modelType: whisper`, `task: transcribe`, automatic language selection

## Verification

- [ ] Fresh install downloads `encoder.int8.onnx`, `decoder.int8.onnx`, and `tokens.txt`
- [ ] Korean short memo transcribes without empty output
- [ ] English short memo transcribes without empty output
- [ ] Korean/English mixed sample improves over SenseVoice baseline
- [ ] Missing/failed download state is handled in the detail screen
- [ ] SHA-256 checksums match release assets

## License And Attribution

Redistributed model assets must keep upstream attribution and model names.

- Model weights: see upstream Whisper model license
- Runtime project: `k2-fsa/sherpa-onnx`
- Source model project: `OpenAI Whisper`

## Publishing Notes

Replace all TODO byte counts and checksums before marking this release as production-ready.

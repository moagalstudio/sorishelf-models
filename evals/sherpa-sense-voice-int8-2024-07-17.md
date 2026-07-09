# sherpa-sense-voice-int8-2024-07-17 Evaluation

Use this file to record whether the lightweight int8 model is good enough to ship in SoriShelf.

## Test Matrix

| Case | Language | Audio | Expected | Result |
| --- | --- | --- | --- | --- |
| Short memo | Korean | 10-20s, quiet room | Non-empty transcript | TODO |
| Short memo | English | 10-20s, quiet room | Non-empty transcript | TODO |
| Background noise | Korean | 10-20s, cafe/noise | Usable transcript | TODO |
| Long memo | Korean | 2-5m | No crash, acceptable latency | TODO |

## Device Notes

| Device | Android | Download OK | Transcribe OK | Notes |
| --- | --- | --- | --- | --- |
| TODO | TODO | TODO | TODO | TODO |

## Metrics

- Upstream archive size: 163,002,883 bytes
- Published `model.onnx` size: 239,233,841 bytes
- `tokens.txt` size: 315,894 bytes
- Cold transcription latency: TODO
- Warm transcription latency: TODO
- Peak memory: TODO
- Korean WER/CER: TODO
- English WER/CER: TODO

## Decision

Status: `pending`

Ship criteria:

- Download works on a clean install.
- No crash on representative Android device.
- Korean memo transcription is useful enough for note generation.
- License and attribution are included in the release.

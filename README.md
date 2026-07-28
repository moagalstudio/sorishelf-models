# SoriShelf Models

SoriShelf 앱에서 사용하는 온디바이스 음성 인식 모델과 배포 메타데이터를 관리하는 저장소입니다.

현재 앱은 `sherpa_onnx` 기반 Whisper small int8 모델을 사용하며, 런타임에는 아래 세 파일을 내려받아 Android 앱 저장소에 보관합니다.

- `encoder.int8.onnx`
- `decoder.int8.onnx`
- `tokens.txt`

## What Goes Here

이 저장소에는 모델 바이너리 자체보다 모델을 안전하게 배포하고 추적하기 위한 자료를 우선 둡니다.

- 모델별 `manifest.json`: 모델 이름, 버전, 언어, 파일 크기, 체크섬, 라이선스, 원본 출처
- 릴리스 노트: 어떤 모델을 왜 교체했는지, 앱 호환성, 품질 변화
- 체크섬 파일: `SHA256SUMS`
- 평가 샘플과 결과 요약: 한국어/영어 녹음 샘플 기준 WER, 지연 시간, 앱 기기별 메모리 사용량
- 앱 연결 문서: SoriShelf Android에서 사용할 release URL과 `--dart-define` 값

대용량 모델 파일은 Git 커밋에 넣지 않고 GitHub Releases의 asset으로 업로드합니다.

## Public Exposure Policy

이 저장소는 공개 저장소로 운영할 수 있지만, 아래 기준을 지킵니다.

공개해도 되는 것:

- 오픈 모델의 release asset: `encoder.int8.onnx`, `decoder.int8.onnx`, `tokens.txt`
- 모델 manifest, 체크섬, 릴리스 노트, 평가 요약
- 원본 모델명, 출처, 라이선스, 앱 호환성 정보

주의할 것:

- 모델 가중치는 비밀키는 아니지만 저작권/라이선스가 있는 배포물입니다.
- Whisper 모델 가중치는 OpenAI Whisper 모델 라이선스와 sherpa-onnx 배포 조건을 확인하고 출처를 유지해야 합니다.
- GitHub Release 트래픽과 저장 용량 비용이 생길 수 있습니다.
- 앱에서 다운로드 URL이 공개되면 누구나 해당 asset을 받을 수 있습니다.

넣으면 안 되는 것:

- API key, access token, signing key, private certificate
- 비공개 학습 데이터, 사용자 녹음, 실제 사용자 transcript
- 라이선스가 불명확한 모델 파일
- 앱 내부 빌드 비밀값이나 운영 계정 정보

## Current Model

| Field | Value |
| --- | --- |
| Engine | `sherpa_onnx` |
| Model family | Whisper |
| Suggested upstream | `sherpa-onnx-whisper-small` int8 export |
| App language config | Automatic language selection |
| Required files | `encoder.int8.onnx`, `decoder.int8.onnx`, `tokens.txt` |
| Release download size | About 466 MB class for Whisper small; exact bytes must be filled after export |

## Suggested Repository Layout

```text
sorishelf-models/
  README.md
  manifests/
    sherpa-whisper-small-int8.json
    sherpa-sense-voice-int8-2024-07-17.json
  releases/
    sherpa-whisper-small-int8.md
    sherpa-sense-voice-int8-2024-07-17.md
  checksums/
    sherpa-whisper-small-int8.SHA256SUMS
    sherpa-sense-voice-int8-2024-07-17.SHA256SUMS
  evals/
    sherpa-whisper-small-int8.md
    sherpa-sense-voice-int8-2024-07-17.md
```

## Release Assets

각 GitHub Release에는 최소한 아래 파일을 업로드합니다.

```text
encoder.int8.onnx
decoder.int8.onnx
tokens.txt
manifest.json
SHA256SUMS
```

권장 태그:

```text
sherpa-whisper-small-int8
```

기존 SenseVoice release는 지우지 않고 보관합니다. 새 Android 앱은 Whisper small release를 기본으로 사용합니다.

## Connect From SoriShelf Android

앱은 기본적으로 GitHub Release base URL 아래의 `encoder.int8.onnx`, `decoder.int8.onnx`, `tokens.txt`를 다운로드합니다.

빌드할 때 모델 저장소의 release URL을 지정할 수 있습니다.

```bash
flutter build apk \
  --dart-define=SORISHELF_SHERPA_MODEL_BASE_URL=https://github.com/moagalstudio/sorishelf-models/releases/download/sherpa-whisper-small-int8
```

앱에서 기대하는 URL:

```text
https://github.com/moagalstudio/sorishelf-models/releases/download/<tag>/encoder.int8.onnx
https://github.com/moagalstudio/sorishelf-models/releases/download/<tag>/decoder.int8.onnx
https://github.com/moagalstudio/sorishelf-models/releases/download/<tag>/tokens.txt
```

## Manifest Example

```json
{
  "id": "sherpa-whisper-small-int8",
  "engine": "sherpa_onnx",
  "modelFamily": "Whisper",
  "modelSize": "small",
  "quantization": "int8",
  "languages": ["auto", "ko", "en"],
  "files": [
    {
      "name": "encoder.int8.onnx",
      "sha256": "TODO",
      "bytes": 0
    },
    {
      "name": "decoder.int8.onnx",
      "sha256": "TODO",
      "bytes": 0
    },
    {
      "name": "tokens.txt",
      "sha256": "TODO",
      "bytes": 0
    }
  ],
  "source": {
    "name": "sherpa-onnx-whisper-small",
    "url": "https://github.com/k2-fsa/sherpa-onnx/releases/tag/asr-models"
  },
  "license": "See upstream Whisper and sherpa-onnx model licenses",
  "compatibleApps": {
    "sorishelf-android": ">=0.1.0"
  }
}
```

## Publish Checklist

1. Download or export the upstream Whisper small int8 model files.
2. Rename files to `encoder.int8.onnx`, `decoder.int8.onnx`, and `tokens.txt` if needed.
3. Verify local transcription with SoriShelf Android.
4. Generate SHA-256 checksums.
5. Update `manifests/sherpa-whisper-small-int8.json` with exact bytes and hashes.
6. Create a GitHub Release with the tag `sherpa-whisper-small-int8`.
7. Upload `encoder.int8.onnx`, `decoder.int8.onnx`, `tokens.txt`, `manifest.json`, and `SHA256SUMS`.
8. Confirm a clean app install can download and use the model.

## Generate Checksums

```bash
cd dist/sherpa-whisper-small-int8
shasum -a 256 encoder.int8.onnx decoder.int8.onnx tokens.txt manifest.json > SHA256SUMS
```

## Android Debug Install Path

When debugging without download flow, push files directly to the app model directory.

```bash
adb shell mkdir -p /sdcard/Android/data/com.moa.sorishelf/files/sherpa-onnx/whisper-small
adb push encoder.int8.onnx /sdcard/Android/data/com.moa.sorishelf/files/sherpa-onnx/whisper-small/encoder.int8.onnx
adb push decoder.int8.onnx /sdcard/Android/data/com.moa.sorishelf/files/sherpa-onnx/whisper-small/decoder.int8.onnx
adb push tokens.txt /sdcard/Android/data/com.moa.sorishelf/files/sherpa-onnx/whisper-small/tokens.txt
```

## Notes

- Keep model licenses and attribution explicit before shipping.
- Do not commit large `.onnx` files unless Git LFS is intentionally enabled.
- Prefer immutable release tags. If a model changes, publish a new tag.
- Keep the Android app's default model URL in sync with the latest stable release.
- The Android downloader expects the exact asset names `encoder.int8.onnx`, `decoder.int8.onnx`, and `tokens.txt`.

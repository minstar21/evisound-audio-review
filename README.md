# EviSound Audio Review

이미 받아쓴 긴 녹음에서 필요한 문장을 찾아 원음을 듣고 자막을 고칩니다. 다른 환경에 수정 내용과 확인 표시, 검토 위치를 넘길 수 있습니다. 표준 PCM16 WAV와 UTF-8 SRT는 브라우저에서 바로 엽니다.

[정식 0.1.0 ZIP 받기](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.0/evisound-audio-review-0.1.0.zip) · [릴리스와 SHA-256](https://github.com/minstar21/evisound-audio-review/releases/tag/v0.1.0)

릴리스의 Assets에 있는 `evisound-audio-review-0.1.0.zip`을 사용하세요. GitHub의 **Source code (zip)**에는 이 배포 파일이 들어 있지 않습니다. ZIP 안에 `README.md`, `LICENSE`, `release/audio_review/review.html`, `release/audio_review/review.py`가 있습니다.

## 처음 검토하기

1. ZIP의 **압축 풀기**를 먼저 실행합니다. 풀린 폴더 안의 `release/audio_review/review.html`을 Edge 또는 Chrome에서 엽니다. 처음에 시험하려면 가지고 있는 표준 PCM16 WAV와 같은 녹음의 UTF-8 SRT를 준비하세요.
2. **WAV와 SRT 열기**를 누르고 같은 녹음의 WAV와 SRT를 함께 선택합니다. 두 파일을 한 폴더에 두고 Ctrl을 누른 채 고르면 됩니다.
3. 구간을 찾아 원음을 듣고 문장을 고친 뒤 **구간에 반영**을 누릅니다. 다 듣고 확인한 곳에 표시하면 **다음 미확인 구간**으로 넘어갈 수 있습니다.
4. 나중에 이어서 검토할 때는 **이 브라우저에 작업 저장**, 별도 백업은 **작업 파일 받기**, 결과 자막은 **수정본 SRT 받기**를 누릅니다.

## 검토 작업 이어받기

1. 보내기 직전에 마지막 문장을 **구간에 반영**하고 **다른 환경에 작업 넘기기 → 인계용 작업 JSON 받기**를 누릅니다. 다운로드가 완료된 최신 JSON과 원본 WAV·처음 사용한 SRT를 한 폴더에 담아 전달합니다.
2. 받는 사람은 자신의 ZIP을 풀고 `review.html`을 엽니다. **인계받은 작업 열기**를 누르고 한 폴더의 세 파일을 Ctrl로 함께 선택합니다.
3. 상단의 확인 수·수정 수·선택 번호가 보낸 사람의 기록과 맞는지 확인합니다. 파일이 빠졌거나 원본이 다르면 화면에 이유가 표시됩니다. **수정본 SRT**를 받았으면 처음 사용한 SRT를 요청하세요. 원본이 같으면 여러 시점의 작업 JSON도 열리므로 보낸 사람이 사용한 파일을 확인하세요.

같은 브라우저에서 이어갈 때는 같은 HTML 경로에서 이전에 선택한 파일을 다시 엽니다. 브라우저 저장소와 별도로 작업 JSON을 보관하세요. 프리뷰 5를 사용했다면 새 폴더에 0.1.0을 풀고 백업 JSON으로 복구할 수 있습니다.

## 지원 범위

- 표준 PCM16 WAV는 256 MiB, UTF-8 SRT는 32 MiB와 5,000구간, 작업 JSON은 64 MiB까지 지원합니다. 자동 전사, 번역, 자막 시각 수정 기능은 없습니다.
- whisper.cpp 전사 JSON과 WAV 재선택을 줄이는 전용 검토 화면은 ZIP의 `README.md`에 있는 선택형 Python 경로를 사용합니다.
- 원본과 수정 내용은 이 기기에서 처리합니다. 작업 JSON과 검토 기록에는 고치기 전후 문장이 들어 있습니다. 자료를 공유할 때 내용을 먼저 확인하세요.
- 동봉 ZIP은 Apache-2.0입니다. 실험 원음·전사나 모델을 설치할 필요는 없습니다.

## 개발자가 소스를 찾을 때

배포 ZIP의 `review.html`에 파일 열기·검토·저장 코드가 들어 있습니다. `review.py`는 전사 형식을 읽고 검토 화면을 만드는 선택형 도구입니다. 두 파일을 같은 버전에서 사용하세요. 일반 WAV·SRT 경로에서 실행 파일·빌드·모델 설치는 필요 없습니다.

## English quick start

Download the release asset `evisound-audio-review-0.1.0.zip` and extract it, then open `release/audio_review/review.html` in Edge or Chrome. Choose **WAV와 SRT 열기** and select your paired PCM16 WAV and UTF-8 SRT. Listen, edit, and use **구간에 반영** to apply. Save a project with **작업 파일 받기** or export subtitles with **수정본 SRT 받기**. To resume on another device, choose **인계받은 작업 열기** and select the unchanged source WAV, SRT, and project JSON together. The UI is in Korean. The bundled README covers troubleshooting and optional Python commands.

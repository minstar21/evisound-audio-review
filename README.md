# EviSound Audio Review

이미 받아쓴 긴 녹음에서 필요한 구간을 찾아 듣고, 틀린 문장만 고칩니다. 작업을 다시 열 때 같은 원음과 원본 전사를 확인하고, 바꾼 문장과 검토 위치를 복원합니다.

[기술 프리뷰 3 ZIP 받기](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.0-preview.3/evisound-audio-review-search-recovery.zip) · [검증 범위와 SHA-256](https://github.com/minstar21/evisound-audio-review/releases/tag/v0.1.0-preview.3)

1. ZIP을 풀고, 같은 녹음의 PCM16 WAV와 UTF-8 SRT를 넣습니다.
2. Python 3.11 이상이 설치된 터미널에서 아래 명령을 실행합니다. 파일 이름은 자신의 파일 이름으로 바꿉니다.
3. 생성된 `review.html`을 Edge·Chrome·Chromium으로 열고 **원음 WAV 연결**을 누릅니다.

```text
python release/audio_review/review.py recording.wav transcript.srt review.html
```

**작업 파일 받기**는 나중에 같은 상태로 이어서 작업할 때 쓰는 JSON입니다. **수정본 SRT 받기**는 다른 자막 프로그램에서 열 수 있는 결과입니다. 재개 명령과 문제 해결은 ZIP 안의 README에 있습니다. 음성 모델과 추가 Python 패키지 설치는 필요 없습니다.

Windows 10 x64의 Edge로 프리뷰 3을 검증했습니다. Ubuntu 22.04 WSL2 검증은 프리뷰 1에 해당합니다. 새 PC 설치와 독립 사용자 사용성은 미검증입니다.

**English.** Download and extract the ZIP, then run the command above with your paired WAV and SRT. Open the generated HTML and select the original WAV. Save a project JSON to resume or export corrected SRT. The bundled README provides Linux and recovery instructions.

배포 ZIP의 `LICENSE`는 Apache-2.0입니다. Copyright 2026 EviSound contributors. This product includes software developed by the EviSound project.

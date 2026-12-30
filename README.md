# EviSound Audio Review

이미 받아쓴 긴 녹음에서 필요한 구간을 찾아 듣고, 틀린 문장만 고칩니다. 저장한 수정과 검토 위치를 복원하고, 같은 이름의 다른 원음을 잘못 연결하는 일을 막습니다.

[기술 프리뷰 5 ZIP 받기](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.0-preview.5/evisound-audio-review-preview-5.zip) · [변경 내용과 SHA-256](https://github.com/minstar21/evisound-audio-review/releases/tag/v0.1.0-preview.5)

1. ZIP을 풀고 같은 녹음의 PCM16 WAV와 UTF-8 SRT를 넣습니다.
2. Python 3.11 이상이 설치된 터미널에서 아래 명령을 실행합니다. 파일 이름을 실제 파일 이름으로 바꿉니다.
3. 터미널에 표시된 HTML을 Edge·Chrome·Chromium으로 열고 **원음 WAV 연결**을 누릅니다.

```powershell
python release/audio_review/review.py "recording.wav" "transcript.srt" "first-pass.html"
```

Linux와 WSL에서는 `python3`를 씁니다. Ubuntu 22.04 기본 Python 3.10에서 호환 Python을 쓰는 방법은 ZIP의 README에 있습니다. 음성 모델과 추가 Python 패키지는 필요 없습니다.

- **같은 브라우저에서 재개**할 때 **이 브라우저에 작업 저장**을 누릅니다. **다음에도 이 WAV 연결**을 선택해서 저장했다면 같은 HTML을 다시 열 때 원음도 확인해 연결합니다.
- **새 프로필에서 재개**할 때는 **작업 파일 받기**로 받은 JSON과 원본 WAV·전사를 ZIP의 README에 있는 재개 명령에 사용합니다.
- **수정본 SRT 받기**로 결과만 내보낼 수 있습니다.

한 PC의 Windows 10 Edge와 Ubuntu 22.04 WSL2 Chromium에서 43분 38초 회의·698개 자막을 자동 검증했습니다. 같은 프로필의 재개, 오연결 차단, 새 프로필에서 작업 JSON 복구를 확인했습니다. 새 PC 설치와 사람 사용성은 미검증입니다. [시험 자료](https://groups.inf.ed.ac.uk/ami/download/)

**English.** Download and extract the ZIP, run the command above with your paired WAV and SRT, and open the printed HTML path. Save in this browser and optionally keep one verified WAV copy. To restore on a fresh profile, download the project JSON and follow the resume command in the bundled README with the original inputs.

배포 ZIP의 라이선스는 Apache-2.0입니다. Copyright 2026 EviSound contributors. This product includes software developed by the EviSound project.

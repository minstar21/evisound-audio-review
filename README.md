# EviSound Audio Review

이미 받아쓴 긴 녹음에서 필요한 구간을 찾아 듣고, 틀린 문장만 고칩니다. 작업을 다시 열 때 같은 원음과 원본 전사를 확인하고, 바꾼 문장과 검토 위치를 복원합니다.

[기술 프리뷰 4 ZIP 받기](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.0-preview.4/evisound-audio-review-onboarding.zip) · [변경 내용과 SHA-256](https://github.com/minstar21/evisound-audio-review/releases/tag/v0.1.0-preview.4)

1. ZIP을 풀고 같은 녹음의 PCM16 WAV와 UTF-8 SRT를 넣습니다.
2. Python 3.11 이상이 설치된 터미널에서 아래 명령을 실행합니다. 예시의 파일 이름을 실제 파일 이름으로 바꿉니다.
3. 터미널에 표시된 HTML을 Edge·Chrome·Chromium으로 열고 **원음 WAV 연결**을 누릅니다.

```powershell
python release/audio_review/review.py "recording.wav" "transcript.srt" "first-pass.html"
```

Linux와 WSL에서는 `python3`를 씁니다. Ubuntu 22.04 기본 Python 3.10에서 호환 Python으로 실행하는 방법은 ZIP의 README에 있습니다. 음성 모델과 추가 Python 패키지 설치는 필요 없습니다.

**작업 파일 받기**로 저장한 JSON은 수정·검토 상태를 이어서 여는 데 씁니다. **수정본 SRT 받기**로 저장한 자막은 다른 자막 프로그램에서도 열 수 있습니다. 재개 명령과 원음 연결 오류 해결 방법은 ZIP의 README에 있습니다.

공개 프리뷰 4에서 약 43분 38초의 공개 회의 녹음과 698개 자막으로 Windows 10의 Edge와 Ubuntu 22.04 WSL2의 Chromium을 자동 검증했습니다. 같은 이름·크기의 다른 WAV를 막고, 저장한 수정과 구간을 복원했습니다. 이번 검증은 한 PC에서 진행했습니다. 새 PC 설치와 사람 사용성은 미검증입니다. [시험 자료 출처](https://groups.inf.ed.ac.uk/ami/download/)

**English.** Download and extract the ZIP, run the command above with your paired WAV and SRT, and open the printed HTML path. Select the original WAV. Save a project JSON to resume or export the corrected SRT. See the bundled README for Linux, WSL, and recovery instructions.

배포 ZIP의 `LICENSE`는 Apache-2.0입니다. Copyright 2026 EviSound contributors. This product includes software developed by the EviSound project.

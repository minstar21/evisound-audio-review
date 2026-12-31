# EviSound Audio Review

이미 받아쓴 긴 녹음에서 필요한 문장을 찾아 원음을 듣고 자막을 고칩니다. 다른 환경에 수정 내용과 확인 표시, 검토 위치를 넘길 수 있습니다. 표준 PCM16 WAV와 UTF-8 SRT는 브라우저에서 바로 엽니다.

[정식 0.1.6 ZIP 받기](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.6/evisound-audio-review-0.1.6.zip) · [릴리스와 SHA-256](https://github.com/minstar21/evisound-audio-review/releases/tag/v0.1.6)

릴리스의 Assets에 있는 `evisound-audio-review-0.1.6.zip`을 사용하세요. GitHub의 **Source code (zip)**에는 이 배포 파일이 들어 있지 않습니다. ZIP 안에 `README.md`, `LICENSE`, `release/audio_review/review.html`, `release/audio_review/review.py`가 있습니다.

배포 ZIP의 SHA-256은 `fefe3d26d5873b65013511f4a5fb2983ff0ee18d8079fd6786d1e76d5e928412`입니다. 인계할 때는 작업 JSON을 내려받아 화면에 표시되는 별도 해시를 사용하세요.

## 처음 검토하기

1. ZIP의 **압축 풀기**를 먼저 실행합니다. 풀린 폴더 안의 `release/audio_review/review.html`을 Edge 또는 Chrome에서 엽니다. 처음에 시험하려면 가지고 있는 표준 PCM16 WAV와 같은 녹음의 UTF-8 SRT를 준비하세요.
2. **WAV와 SRT 열기**를 누르고 같은 녹음의 WAV와 SRT를 함께 선택합니다. 두 파일을 한 폴더에 두고 Ctrl을 누른 채 고르면 됩니다.
3. 구간을 찾아 원음을 듣고 문장을 고친 뒤 **구간에 반영**을 누릅니다. 다 듣고 확인한 곳에 표시하면 **다음 미확인 구간**으로 넘어갈 수 있습니다.
4. 나중에 이어서 검토할 때는 **이 브라우저에 작업 저장**, 별도 백업은 **작업 파일 받기**, 결과 자막은 **수정본 SRT 받기**를 누릅니다.

## 직전 회차 변경 구간 다시 듣기

1. **인계받은 작업 열기**에서 작업 ID와 이번 회차, 확인 문구를 입력하고 원본 WAV·SRT와 이번 작업 JSON을 고릅니다.
2. 검색어를 비웁니다. **직전 회차 확인 문구**에 직전에 받은 문구 한 줄 전체를 붙여 넣고 **직전 작업 JSON과 비교**에서 해당 파일을 고릅니다. 예를 들어 4회차 작업을 열었으면 3회차 파일과 문구를 사용합니다.
3. 목록에서 바뀐 문장·확인 표시와 원문으로 되돌린 구간을 선택해 원음을 듣습니다. **비교 끝내기**를 누르면 받은 뒤 내가 바꾼 곳을 따로 볼 수 있습니다.

두 회차가 같은 원본을 써야 합니다. 다시 열 때 직전 작업 JSON과 문구가 필요합니다. 신뢰하는 경로로 문구를 받으세요. 비교는 두 스냅샷을 보여 주며 파일 병합이나 시각 재정렬은 지원 범위에서 제외합니다. 비교 중 받은 검토 기록에는 두 회차의 문장이 들어 있습니다.
## 내가 받은 뒤 바꾼 구간 확인

1. 원본 WAV·SRT와 받은 작업 JSON을 함께 엽니다. 문장 또는 확인 표시를 바꾼 다음 **받은 작업과 달라진 구간만**을 켭니다.
2. 처음 받은 문장과 현재 문장을 비교하고 선택한 구간을 다시 들으세요. 이전 담당자의 수정을 원문으로 되돌렸을 때도 받은 상태와 다르면 목록에 남습니다. 검색어를 함께 쓰면 현재 문장에서 찾습니다.
3. **수정·검토 기록 받기**에 원본과의 차이(`edits`)와 받은 JSON과의 차이(`receivedChanges`)가 따로 담깁니다. 검토 기록에는 양쪽 문장이 들어 있습니다. 다음 작업자에게 넘길 때는 **인계용 작업 JSON 받기**를 사용하세요.

기준은 처음 불러온 작업 JSON입니다. 새 JSON으로 시작하면 그 파일이 새 기준이 됩니다. 같은 내용으로 돌아온 중간 수정이나 편집자의 신원은 추적하지 않습니다.

## 검토 작업 이어받기

**앱 ZIP**은 이 README의 다운로드 링크에서 받습니다. **인계 ZIP**은 보낸 사람이 작업 JSON·원본 WAV·원본 SRT를 묶은 파일입니다. 각 ZIP을 별도 폴더에 풉니다. 받는 사람은 앱 폴더의 `release/audio_review/review.html`을 열고 인계 폴더에서 자료 세 개를 선택합니다.

1. 보낼 문장을 **구간에 반영**한 뒤 **다른 환경에 작업 넘기기 → 인계용 작업 JSON 받기**를 누릅니다. 인계 화면의 파일명과 다운로드 목록을 대조하세요. 예를 들어 `review-project-83c3004ebcff.json`처럼 SHA-256의 앞 12자가 붙어 변경된 작업을 구분할 수 있습니다. 파일 이름을 바꿔도 수신 확인에는 SHA-256 전체를 사용합니다.
2. 인계 화면에서 **SHA-256 복사**를 누릅니다. `Ctrl+C`로 복사하라는 안내가 나오면 화면에서 선택된 해시를 `Ctrl+C`로 복사하세요. 해시 전체를 한 줄로 복사해 다운로드한 JSON, 원본 WAV, 처음 사용한 SRT와 함께 전달합니다. 파일 세 개를 새 폴더에 모아 그대로 보내세요. 파일을 하나씩 전달하기 어렵다면 폴더를 ZIP으로 묶어 보내고, 받는 사람은 압축을 풀어 세 파일을 고릅니다.
3. 받는 사람은 앱 폴더의 `release/audio_review/review.html`을 엽니다. **보낸 사람이 알려 준 작업 JSON의 SHA-256 (선택)**에 일반 인계는 작업 ID·회차를 비우고 해시 64자만 붙여 넣으세요. 작업 확인은 아래 절을 따릅니다. **인계받은 작업 열기**에서 같은 폴더의 세 파일을 Ctrl로 함께 선택합니다.
4. 화면의 SHA-256 일치 안내를 확인합니다. 같은 브라우저에서 그 뒤에 저장한 수정도 복원했다면 화면에 함께 표시됩니다. 아래 복구 표를 사용하면 어떤 파일을 다시 받아야 하는지 확인할 수 있습니다.

| 화면 또는 상황 | 복구 방법 |
|---|---|
| 해시 복사 버튼을 눌렀는데 `Ctrl+C` 안내가 나옴 | 선택된 값에 `Ctrl+C`를 누릅니다. 수신자는 해시 필드에 `Ctrl+V`로 붙여 넣습니다. |
| 작업 JSON의 SHA-256이 다르다는 안내 | 해시 입력을 그대로 둡니다. 보낸 사람에게 이번 작업의 JSON과 SHA-256이 들어 있는 최신 메시지를 확인합니다. 올바른 ZIP을 받으면 새 폴더에 풀어 세 파일을 다시 선택합니다. |
| WAV·SRT·JSON이 빠졌다는 안내 | 인계 폴더에 파일이 있으면 세 파일을 함께 다시 선택합니다. ZIP 내용에 파일이 빠졌으면 보낸 사람에게 세 파일이 모두 든 ZIP을 다시 요청합니다. |
| 원음 SHA-256이 다르거나 원본 전사가 다르다는 안내 | 재인코딩하지 않은 WAV와 고치기 전 SRT를 다시 받습니다. Windows와 Linux 사이에서 SRT를 편집기로 다시 저장하면 글자가 같아도 줄바꿈이 바뀌어 열리지 않을 수 있습니다. SRT의 텍스트를 복사해 새로 저장한 파일 대신 원본 파일을 그대로 전달하세요. 두 파일이 모두 다르면 JSON이 해당 녹음의 것인지 먼저 확인합니다. |
| 종류별로 하나씩 선택하라는 안내 | 예전 JSON과 새 JSON을 함께 선택했을 수 있습니다. 재전송받은 인계 ZIP을 빈 폴더에 풀고 그 폴더의 WAV·SRT·JSON만 선택합니다. |
| 화면은 열렸는데 고친 문장이 예전 문장입니다. | 이전 ZIP과 그에 해당하는 이전 SHA-256을 함께 받았다면 그대로 열릴 수 있습니다. 보낸 사람에게 이번에 보낼 ZIP과 SHA-256을 한 메시지로 다시 요청합니다. 새로 바꾼 문장이 있다면 다른 작업을 열기 전에 별도 JSON으로 보관합니다. |

### 같은 회차의 여러 작업 구분

작업 ID와 회차에 따라 브라우저 저장본을 구분하는 절차는 0.1.4 이상에서 같습니다.

1. ZIP을 받기 전에 **작업 ID와 회차**를 따로 확인합니다. 예를 들어 이번 인계는 `REVIEW-A`의 8회차로 정합니다. 두 값은 ZIP 안의 메모에서 가져오지 않습니다.
2. 보내는 사람은 인계 화면에 작업 ID와 회차를 입력한 뒤 JSON을 내려받습니다. **회차 확인 문구 복사**가 만든 한 줄과 인계 ZIP을 보냅니다.
3. 받는 사람은 **미리 확인한 작업 ID**와 **미리 확인한 작업 회차**를 입력하고, 해시 입력란에 받은 **확인 문구 전체**를 붙여 넣습니다. 작업 ID나 회차가 다르면 파일 선택 전에 안내됩니다. ZIP은 빈 폴더에 풀고 그 안의 WAV·SRT·JSON을 선택합니다.

4. 받은 상태를 확인할 때는 **이 작업·회차의 브라우저 저장본 이어 열기**를 끄세요. 같은 작업 ID·회차·JSON으로 이 기기에서 추가로 저장한 편집을 이어갈 때만 켭니다. 받은 상태에서 고친 내용을 따로 보관하려면 **작업 파일 받기**를 누릅니다.

**0.1.6에서 인계 파일을 다시 보낼 때**

- 문장 입력·확인 표시·선택 위치·작업 ID·회차가 바뀌면 화면에서 이전 확인 문구와 해시가 사라집니다. 클립보드와 이미 받은 파일은 남습니다. 마지막에 수정 내용을 반영하고 인계용 JSON을 다시 받은 뒤 새 문구를 복사하세요.
- 이어 열기를 켰는데 일치하는 저장본이 없으면 받은 JSON만 열었다는 안내가 뜹니다. 예전 브라우저 프로필, HTML 경로, 작업 ID, 회차와 처음 받은 JSON을 확인하세요. 원래 저장본을 찾을 때까지 빈 작업으로 덮어쓰지 마세요.

`REVIEW-B`의 8회차는 `REVIEW-A`의 8회차와 구분됩니다. 작업 ID는 영문·숫자·하이픈 3~32자로 구분하고, 같은 작업을 수정해 다시 보낼 때는 회차를 높이세요. 같은 작업 ID와 회차를 재사용하거나 동일한 이전 메시지에서 기대값도 가져오면 이전 파일을 구분하기 어렵습니다.

**재전송받은 ZIP은 기존 인계 폴더에 덮어 풀지 마세요.** 새 폴더를 사용하면 이전 JSON이 같은 목록에 남는 일을 피할 수 있습니다.

**SHA-256 입력이 비어 있으면** 원본 WAV·SRT는 확인하지만, 보내는 사람이 지정한 JSON인지는 확인할 수 없습니다. SHA-256은 지정한 파일을 확인하는 값입니다. 발신자 신원과 어느 저장 시점이 업무상 최신인지는 별도로 확인하세요.

Python으로 전용 화면을 만들 때는 복구 명령을 실행하기 전에 보낸 JSON의 SHA-256을 수동으로 대조합니다.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\review-project-current.json"
```

```bash
sha256sum review-project-current.json
```

### 0.1.4에서 업데이트

저장한 작업 JSON이 있으면 0.1.6의 **인계받은 작업 열기**에서 원본 두 개와 함께 엽니다. 브라우저에만 남은 수정은 먼저 기존 경로의 0.1.4를 같은 프로필로 열어 **작업 파일 받기**로 따로 보관하세요. 팀 인계 뒤 수정했다면 기존 ID·회차·확인 문구를 입력하고 **이 작업·회차의 브라우저 저장본 이어 열기**를 켠 뒤 처음 받은 세 파일을 고릅니다. 0.1.4에서는 저장본이 없어도 받은 파일만 열릴 수 있으므로 마지막 수정과 선택 번호를 확인하세요. 0.1.6는 별도 폴더에 풀고 두 버전의 작업이 일치할 때까지 이전 폴더를 유지하세요.

### 0.1.3에서 업데이트

이미 내려받은 0.1.3 작업 JSON은 0.1.6에서 그대로 열립니다. **브라우저에만 저장한 수정**은 0.1.3에서 먼저 파일로 꺼내야 합니다. 예전 폴더와 브라우저 데이터를 그대로 두세요.

1. 저장할 때 쓴 브라우저 프로필로 **기존 경로의 0.1.3 `review.html`**을 엽니다.
2. 처음 시작한 방식대로 여세요. 원본으로 시작했다면 **WAV와 SRT 열기**에서 그 두 파일을 고릅니다. JSON을 받아 시작했다면 **인계받은 작업 열기**에서 원본 두 개와 **처음 불러온 JSON**까지 세 파일을 고릅니다.
3. “이 브라우저에 저장한 작업을 복원했습니다.”가 뜨는지 보고, 마지막에 고친 문장·수정 수·확인 수·선택 번호를 대조합니다. **같은 원본을 두 방식으로 열어 저장했다면 두 파일만 선택해도 이전 작업의 복원 문구가 뜰 수 있습니다.** 내용이 다르면 저장하거나 지우지 말고 1~2단계를 확인하세요. 0.1.3은 같은 원본과 같은 JSON으로 시작한 다른 회차를 분리하지 못합니다.
4. **작업 파일 받기**로 새 JSON을 내려받습니다. 다운로드 목록에서 방금 받은 파일을 확인하고 원본 WAV·SRT와 함께 빈 폴더에 모으세요.
5. 0.1.6 ZIP을 별도로 풀고 새 `review.html`을 엽니다. 이 개인 백업은 ID·회차·SHA-256 입력란을 비워 둔 채 **인계받은 작업 열기**에서 세 파일을 함께 고릅니다. 3단계의 문장과 숫자를 다시 확인한 뒤 팀에는 새 회차로 전달합니다.

## 지원 범위

- 표준 PCM16 WAV는 256 MiB, UTF-8 SRT는 32 MiB와 5,000구간, 작업 JSON은 64 MiB까지 지원합니다. 자동 전사, 번역, 자막 시각 수정 기능은 없습니다.
- whisper.cpp 전사 JSON과 WAV 재선택을 줄이는 전용 검토 화면은 ZIP의 `README.md`에 있는 선택형 Python 경로를 사용합니다.
- 원본과 수정 내용은 이 기기에서 처리합니다. 작업 JSON과 검토 기록에는 고치기 전후 문장이 들어 있습니다. 자료를 공유할 때 내용을 먼저 확인하세요.
- 동봉 ZIP은 Apache-2.0입니다. 실험 원음·전사나 모델을 설치할 필요는 없습니다.

## 개발자가 소스를 찾을 때

배포 ZIP의 `review.html`에 파일 열기·검토·저장 코드가 들어 있습니다. `review.py`는 전사 형식을 읽고 검토 화면을 만드는 선택형 도구입니다. 두 파일을 같은 버전에서 사용하세요. 일반 WAV·SRT 경로에서 실행 파일·빌드·모델 설치는 필요 없습니다.

## 개발자용 최소 예제

음원 없이 인계 동작을 확인하려면 아래 코드를 `make_handoff_demo.py`로 저장하고 Python 3으로 실행합니다. 표준 라이브러리만 씁니다. 기존 폴더를 덮어쓰지 않습니다.

```text
python make_handoff_demo.py handoff-demo
```

<details>
<summary>예제 WAV·SRT·작업 JSON 만들기</summary>

```python
"""Create a small EviSound handoff example with silent WAV files."""
import hashlib
import json
from pathlib import Path
import sys
import wave

folder = Path(sys.argv[1] if len(sys.argv) == 2 else "handoff-demo")
folder.mkdir()  # Keep an existing folder and its files safe.
wrong = folder / "wrong"
wrong.mkdir()

for path, last in [(folder / "recording.wav", 0), (wrong / "recording.wav", 1)]:
    with wave.open(str(path), "wb") as out:
        out.setparams((1, 2, 8000, 0, "NONE", "not compressed"))
        out.writeframes(bytes(95_998) + last.to_bytes(2, "little"))

original = (
    "1\n00:00:00,500 --> 00:00:02,000\nOpening\n\n"
    "2\n00:00:02,000 --> 00:00:03,500\nCheck the value\n\n"
    "3\n00:00:04,000 --> 00:00:05,500\nEnd\n\n"
)
(folder / "original.srt").write_bytes(original.encode("utf-8"))
(wrong / "original.srt").write_bytes(original.replace("Opening", "Changed").encode("utf-8"))

def digest(name):
    return hashlib.sha256((folder / name).read_bytes()).hexdigest()

for name, revision in [("older", "March 12"), ("current", "March 21")]:
    project = {
        "schema": 1, "kind": "evisound-review-project",
        "wavSha256": digest("recording.wav"), "sourceSha256": digest("original.srt"),
        "activeCueId": 2, "reviewed": [2],
        "edits": [{"cueId": 2, "startMs": 2000, "endMs": 3500,
                   "before": "Check the value", "after": revision}],
    }
    path = folder / f"review-project-{name}.json"
    path.write_text(json.dumps(project, indent=2) + "\n", encoding="utf-8", newline="\n")
    print(path.name, digest(path.name))
```
</details>

1. 배포 ZIP의 `review.html`을 엽니다. 예제 생성 명령이 출력한 `review-project-current.json`의 SHA-256을 붙여 넣고 예제 폴더의 `recording.wav`, `original.srt`, `review-project-current.json`을 함께 선택하면 2번 문장에 `March 21`이 표시됩니다. WAV는 6초의 무음입니다.
2. **다른 작업 열기**로 돌아간 뒤 최신 파일의 SHA-256을 다시 붙여 넣고 `review-project-older.json`을 선택하면 불일치 안내가 나옵니다. 같은 SHA-256으로 최신 JSON을 다시 선택하면 복구됩니다.
3. `review-project-current.json`을 `wrong` 폴더에 복사하고 그 폴더의 세 파일을 함께 선택하면 원본 불일치가 표시됩니다. 원래 폴더에서 두 파일만 선택하면 누락 안내가 표시됩니다. 올바른 세 파일을 다시 선택해 복구를 확인합니다.

## 사용 문의와 기여

재현 가능한 오류는 저장소 Issues에 앱 버전, 운영체제와 브라우저, 다시 만드는 순서를 적어 주세요. 실제 원음·전사·작업 JSON을 공개 이슈에 올리지 마세요. 위의 무음 예제로 재현할 수 있습니다. 배포 ZIP의 HTML과 Python 원본을 Apache-2.0 조건으로 읽고 수정할 수 있습니다. 새 ZIP은 별도 폴더에 풀어 기존 파일을 보존한 채 검증하세요.

## English quick start

Extract [EviSound Audio Review 0.1.6](https://github.com/minstar21/evisound-audio-review/releases/download/v0.1.6/evisound-audio-review-0.1.6.zip) and open `release/audio_review/review.html` in Edge or Chrome. The UI is in Korean. Choose **WAV와 SRT 열기** to open PCM16 WAV and UTF-8 SRT together. Apply edits with **구간에 반영**. Download a project with **작업 파일 받기** or a subtitle file with **수정본 SRT 받기**.

**Upgrade from 0.1.3 or 0.1.4.** Export browser-only work from the original HTML path and profile first. Reopen the same inputs, including the initial project JSON if used. For a tracked 0.1.4 handoff, enter the original ID, round and confirmation and choose local resume. Check the last edit, counts and selected cue. Download your project before moving to a separate folder. Open the new JSON with both originals using **인계받은 작업 열기**.

**Team review.** Compare the job ID and round independently and paste the sender’s complete confirmation. Keep local resume off to inspect exactly what was sent. A warning appears if you request local edits and no matching checkpoint is found. Enable **받은 작업과 달라진 구간만** to see changes in text or review marks since receiving the JSON. After changes, download a fresh handoff file and copy the new confirmation. Previously copied text and downloaded files remain on your device.

**Previous-round review.** Open the latest handoff with its agreed job ID and round. Paste the preceding confirmation into **직전 회차 확인 문구** and pick the matching JSON with **직전 작업 JSON과 비교**. The list contains differences between delivered snapshots, including reversions. Your current edits have a separate filter.

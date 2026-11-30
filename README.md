# JARVIS — 로컬 에이전틱 AI (Windows)

영화 *아이언맨*의 자비스처럼 동작하는 **PC용 풀스택 로컬 에이전틱 AI**입니다. 홀로그램 오버레이 UI,
음성·텍스트 입출력, 영국 신사 음성, 카메라 손동작 3D 모델링 공간, 전체 기록, PC 제어, 웹 음악 재생을
갖추고, **더블클릭 한 번으로 설치되어 로그온할 때마다 자동으로 켜집니다.** 두뇌는 **오프라인 로컬 LLM(Ollama)**,
기본 언어는 **영어**(한국어로 말하면 자동으로 한국어 전환)입니다.

---

## ⚠️ 먼저 읽어주세요 — 솔직한 안내

- **"퍼셉트론 약 2000억 개"는 어떤 PC에서도 실제로 메모리에 올리거나 학습할 수 없습니다.** (데이터센터용 LLM도
  수백억 *파라미터* 규모이고 슈퍼컴퓨터로 학습합니다.) 그래서 요구하신 **새 시냅스-퍼셉트론 + 소뇌/대뇌피질/시상
  3D 그물망 구조를 "진짜 실행되는 규모 조절형 코드"로 충실히 구현**하고, 명목 설계값 `nominal_neurons = 2e11`은
  문서·설정에 두며 실제로는 PC 사양에 맞는 크기(기본 수만~수백만, 희소 연결)로 돌립니다. 이 신경망은 요구서대로
  **LLM 출력을 제어(모듈레이션)하는 계층**이고, 실제 자연어 대화 능력은 Ollama LLM이 담당합니다. 3D 공간에서
  "show the neural network"라고 하면 살아 있는 신경망을 홀로그램으로 볼 수 있습니다.
- **대화 품질은 PC 성능에 달려 있습니다.** 설치 프로그램이 GPU 메모리/RAM을 보고 모델 크기를 고릅니다.
- **PC 전면 제어는 본인 PC에서 본인 동의 하에 작동하는 "가시적" 비서**로 구현했습니다. 권한 계층(허용/확인/거부),
  감사 로그, 그리고 JARVIS 자신의 프로세스만 접속할 수 있는 토큰 인증이 있습니다. → `docs/SECURITY.md`
- **"스스로 자아를 만든다"는 자기 코어는 기능적인 자기 모델입니다.** 변하지 않는 목적(사용자에 대한 봉사)을 두고, 경험을
  스스로 통합해 "나는 누구이고 무엇을 배웠는가"를 말하고 응답에 반영합니다. 의식이 생겼다는 주장은 아닙니다. → `docs/SELF_MODEL.md`
- 이 코드는 Linux에서 작성·검증되었고 **실행 대상은 Windows 10/11**입니다. 화면 표시부는 실제 Electron에서 끝까지
  돌려 확인했지만, 실제 마이크·스피커·카메라·Windows 셸 동작은 설치하신 PC에서 확인이 필요합니다(아래 "검증" 참고).

---

## 🚀 설치 (Windows) — 더블클릭

1. 이 폴더 전체를 **사용자 폴더 아래**에 둡니다(예: `C:\JARVIS`). `Program Files`는 피해 주세요.
   GitHub에서 ZIP으로 받았다면 압축을 풀기 전에 ZIP 파일 → 속성 → **차단 해제**를 해 두면 편합니다.
2. **`INSTALL_JARVIS.bat` 더블클릭** (관리자 권한을 요청합니다).
   - Python 3.11 · Ollama · FFmpeg 설치(winget, 없으면 공식 설치 파일로 자동 대체) → 패키지 설치 →
     **화면 표시부(Electron · three.js · MediaPipe) 다운로드·검증 — Node.js는 필요 없습니다** →
     PC에 맞는 언어 모델 다운로드 → 영국 음성·"wake up Jarvis" 인식 모델·Whisper·손 추적 모델 → Windows 영어(영국)/
     한국어 음성 팩 → **로그온 자동시작 등록** → 자체 점검 → 실행 → **실제로 화면에 떴는지 확인**.
   - 첫 설치는 **15~40분** 걸릴 수 있습니다(모델 다운로드). 중간에 실패해도 **다시 실행하면 끝난 단계는 건너뛰고**
     이어서 진행합니다. 전체 기록: `data\install.log`
3. 이후 PC를 켜고 로그온하면 **자동으로 백그라운드에서 상주**합니다. 시작할 때 화면 가운데에 **"J.A.R.V.I.S ONLINE"**
   배너가 잠깐 뜨고, 오른쪽 아래(작업 표시줄 바로 위)의 **WAKE 버튼은 항상 표시**됩니다.

| 파일 | 하는 일 |
|---|---|
| `START_JARVIS.bat` | 지금 켜고 **정말 화면에 떴는지 확인**합니다. 이미 켜져 있으면 배너로 위치를 알려 줍니다. 화면 표시부가 빠져 있으면 스스로 내려받고, 안 되면 이유와 할 일을 말합니다. |
| `STOP_JARVIS.bat` | 지금 끕니다(로그온 자동 시작은 유지). 트레이 아이콘 → **Quit JARVIS**와 같습니다. |
| `START_JARVIS_SAFE_GRAPHICS.bat` | HUD가 검게 나오거나 안 보일 때: 소프트웨어 렌더링으로 시작합니다. |
| `UNINSTALL_JARVIS.bat` | 자동 시작 제거 + 종료 (폴더·기록은 유지) |
| `TEST_LANGUAGE_ENGINE.bat` | 답이 짧은 대체 응답뿐일 때: 언어 엔진(Ollama)을 찾아 시작하고, 모델이 없으면 받고, 실제로 한 번 물어본 뒤 무엇을 고칠지 알려 줍니다. |
| `TEST_MICROPHONE.bat` | 음성이 안 될 때: 마이크 목록·Windows 개인 정보/음소거 설정·실제 녹음과 "wake up Jarvis" 인식 결과로 무엇을 고칠지 알려 줍니다. |

**이전 버전에서 올린다면:** 새 ZIP을 기존 폴더 위에 풀고 **`INSTALL_JARVIS.bat`을 한 번** 실행하세요. 끝난 단계는 건너뛰고,
이 PC에서 빠르게 도는 언어 모델을 골라 줍니다(v1.4의 응답 속도 개선 — 아래 "⚡ 응답 속도").

**더블클릭했는데 아무것도 안 보인다면** → START 창에 나온 "What went wrong / What to do"를 따르거나
**[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)**를 보세요. 전체 보고서는 `data\logs\diagnostics.txt`에 저장됩니다.

### 권장 사양
Windows 10(1809+)/11, 마이크·스피커(헤드셋이면 더 좋음)·웹캠(손동작), **RAM 16GB+ (32GB 권장)**,
가능하면 NVIDIA GPU(로컬 LLM·Whisper 가속), 디스크 여유 15GB+.

---

## 🗣 사용법

- **깨우기:** "**wake up Jarvis**" (또는 "Jarvis, wake up" · "자비스, 일어나") / 항상 떠 있는 **WAKE 버튼** / `Ctrl+Alt+J`
  → "**Jarvis at your service sir**" 응답 후 **바로 명령을 듣습니다.** 억양이 있어도 Whisper가 한 번 더 확인해 깨어나고,
  "Jarvis"만 들리면 힌트를 보여 줍니다("Jarvis"를 두 번 불러도 깨어남).
- **말로 명령 (마이크 버튼):** 채팅창의 🎙 버튼 = 누르고 말하기(Whisper 음성 인식).
- **언어 엔진(Ollama):** JARVIS가 스스로 시작·복구합니다(시스템 프록시 우회, 막힌 포트 회피, 없는 모델 다운로드, 메모리에 맞는
  모델 선택). 상태는 HUD 상단에, 이유는 대체 응답과 **`check the language engine`** / **`언어 엔진 확인해 줘`**로 알려 줍니다.
  설치되어 있지 않으면 **`install the language engine`**.
- **셸 명령:** `run the command Get-Process` · `powershell: ipconfig /all` · `셸에서 ipconfig 실행해 줘` · `run as administrator: …`.
  기본은 명령마다 확인 — **`allow shell commands`** / **`셸 실행 허용해 줘`**(또는 설정 > 권한)로 확인 없이 실행하게 할 수 있습니다.
  위험한 명령은 항상 확인합니다 → [docs/SECURITY.md](docs/SECURITY.md).
- **음성이 안 될 때:** HUD 위쪽 🎙 배지가 빨간색이면 눌러 보세요. **`check the microphone`** / **`마이크 확인해 줘`**라고 입력하면
  원인(Windows 마이크 개인 정보 설정, 음소거, 장치 없음 등)과 해결 방법을 알려 주고, JARVIS 버튼 아래 막대로 마이크 소리 크기가 보입니다.
  설정 패널의 **Microphone**에서 쓸 마이크를 고를 수 있습니다. → **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** "음성 웨이크·음성 명령이 안 될 때"
- **명령은 실제로 실행됩니다 (v1.4.4).** 말한 그대로("Can you open Notepad?", "Jarvis, could you turn it up for me.")
  알아듣고, 규칙에 없는 표현은 언어 모델이 **도구를 직접 호출**해 처리합니다("open Word and write a letter"처럼 여러 단계도).
  허락이 필요한 동작은 "**Shall I close Spotify, sir?**"라고 **말로 묻고**, 호출어 없이 "**yes / 네**" 또는 "**no / 아니요**"로
  답하면 됩니다(입력이나 버튼도 가능).
- **명령은 음성·텍스트·버튼 모두 같은 길로 처리**됩니다. 예:
  - "open the 3D project space" / "3D 공간 열어줘" · "**close the 3D space**" / "**3D 공간 닫아 줘**" (열려 있는 동안은
    "close it" · "exit" · "닫아 줘"만으로도, 또는 **Esc** · 기능 독의 "3D 닫기")
  - "what time is it" / "지금 몇 시야" · "**set a timer for 5 minutes**" · "**remind me to call mom in 10 minutes**" /
    "5분 뒤에 알려 줘" · "what timers do I have" · "cancel the timer"
  - "turn it up" · "it's too loud" · "mute" · "set brightness to 70" · "turn on bluetooth"(설정 페이지)
  - "make a folder called Projects on my desktop" · "open my downloads" · "empty the recycle bin" ·
    "shut down / restart the computer" · "lock the PC" / "컴퓨터 꺼 줘" · "copy that" · "paste it" · "save it" · "ping google.com"
  - "add a cube" · "clone the object" · "delete the object" · "save the project" · "export the model"
  - "show the neural network" / "신경망 보여줘" · "use it as my wallpaper" / "배경화면으로 사용해"
  - "play some lofi jazz" / "로파이 재즈 틀어줘" · "stop the music"
  - "open spotify" / "메모장 열어줘" (시작 메뉴·스토어 앱을 이름으로 찾아 실행) · "switch to chrome" · "minimize everything"
  - "take a screenshot" · "type hello world" · "press ctrl+s" · "what's my system status?" · "search for invoice files"
  - "jarvis settings" / "자비스 설정" → 홀로그램 설정 패널
  - **자기 코어:** "who are you" / "넌 누구야" · "what is your purpose" / "네 목적이 뭐야" ·
    "what have you learned about me" / "뭘 배웠어?" · "remember that I prefer short answers" / "내 이름은 …" ·
    "forget what you have learned" / "배운 것 다 잊어줘"
- **3D 공간:** 집게 손가락(핀치) 또는 좌클릭 드래그로 이동, 오브젝트 위 **스크롤**·**양손 벌리기**로 확대/축소,
  더블클릭으로 추가. 손동작 감지는 버튼·`Ctrl+Alt+G`·음성("turn off hand gestures")으로 끕니다.
  **배경화면 모드**에서는 3D 장면이 바탕화면 아이콘 **뒤**에서 천천히 회전하고, HUD는 그대로 위에 남습니다.
- **말 끊기:** JARVIS가 말하는 중에 "**stop**" / "**wait**" / "**hold on**" / "**Jarvis**"라고 하면 즉시 멈추고 새 명령을
  듣습니다(스피커 소리에 스스로 끊기지 않는 방식). 헤드셋이면 설정에서 "Interrupt mode = vad"로 아무 말에나 끊을 수
  있습니다. 새 명령을 입력해도 진행 중인 답변은 즉시 멈춥니다.
- **음소거:** "YOU"(내 마이크 음소거) / "JARVIS"(JARVIS의 마이크를 **완전히 닫음**).
- **언어 자동 전환:** 한국어로 말하면 화면·답변이 한국어로, 영어로 말하면 영어로(기본 영어, 영국 음성).
  한국어 음성은 Windows 한국어 음성으로 읽습니다(공식 Piper 한국어 음성이 아직 없음).

---

## 🧑‍💻 개발 워크스페이스 (v1.5.0) — 로컬 개발자

말하거나 입력한 요청으로 **프로그램을 새로 만들거나, 보낸 프로그램(.zip · .exe · .gba …)을 고치고 업그레이드하고 다시 디자인**합니다.
게임·웹사이트·AI 챗봇·CLI·데스크톱 앱 등 언어 제한 없이, **실제 프로그램을 돌려 요청의 기준을 모두 통과할 때까지** 멈추지 않고 작업합니다.
모두 이 PC에서 돌고(코딩 모델: Ollama의 qwen2.5-coder, PC에 맞는 가장 큰 크기 자동 선택) **계정·API 키·크레딧·요금이 없습니다.**

- **워크스페이스(세션 슬롯)**: `Ctrl+Alt+W` 또는 기능 독 🧑‍💻 → `+ New`. 한 슬롯에 요청을 여러 개 쌓으면 순서대로 진행하고, 각 요청은
  앞 요청들이 만든 기능을 깨뜨리지 않아야 끝납니다. ❚❚ ▶ ■ ↶(되돌리기) 버튼, "how is the build going"으로 진행 상황.
- **예**: "build me a snake game" · "make a website for my bakery" · "뱀 게임 만들어 줘" · "add a high score table to the game" ·
  "convert logo.png to ico" · "turn this ini file into an exe" · 채팅의 📎로 파일을 붙여 "make this game faster".
- **결과**: 파일은 채팅 카드(열기·폴더에서 보기)와 `output\` 폴더로, 웹 제품은 **링크**로(로컬 · 같은 와이파이 · 무료 공개 링크).
- **완성의 기준**: 요청에서 나온 수용 기준을 독립된 검사관이 코드보다 먼저 검사로 쓰고, 매번 실제로 빌드·실행·클릭해 확인하며, 끝으로
  검사관이 코드까지 읽고 검토합니다. "아무것도 안 하는 제품"은 통과하지 못합니다.
- **터미널**: 프로젝트 안에서는 자유롭게, 밖의 경로·소프트웨어 설치는 묻고, 위험한 명령은 항상 묻습니다. 복제 방지 제거·크랙·악성 코드는 거절.
- 작은 모델·GPU 없는 PC에서는 느리고 큰 요청은 끝내지 못할 수 있습니다(솔직한 한계와 자세한 사용법) → **[docs/DEV_WORKSPACES.md](docs/DEV_WORKSPACES.md)**

---

## ⚡ 응답 속도 (v1.4)

v1.3까지는 명령 하나마다 JARVIS 자체가 **약 4.5초**를 쓴 뒤에야 언어 모델에 질문을 넘겼고(16GB PC 기준, RAM이 많을수록 더 김),
5분 쉬고 나면 언어 모델을 다시 올리느라 몇십 초를 더 기다렸으며, 매 턴 대화 전체를 다시 읽게 만들었습니다. v1.4에서:

- **신경 메시**는 시작할 때 이 PC의 속도를 재서 명령당 60ms 안에 끝나는 크기로 돕니다(계산 결과는 이전과 동일, 같은 크기면 2배 빠름).
  같은 PC에서 실제 명령 버스로 잰 "명령 → 첫 음성"은 **4.8초 → 0.07초**(언어 모델 시간 제외).
- **언어 모델**은 시작할 때 미리 메모리에 올리고 시스템 프롬프트를 미리 읽혀 두며, 계속 올려 둡니다(`keep_alive`).
  시스템 프롬프트와 대화 기록을 턴마다 그대로 두어 Ollama가 새 메시지만 읽습니다.
- **모델 크기**: 그래픽카드에 다 들어가는 모델을 고릅니다(GPU 없음 → 3B). 이전 설치라면 `INSTALL_JARVIS.bat`을 한 번 더.
- **말하기**: 다음 문장을 재생 중에 미리 합성하고, 긴 첫 문장은 첫 구절부터 말하며, 자주 하는 말은 미리 만들어 둡니다.
- **듣기**: 짧은 명령에 맞춘 빠른 음성 인식 설정, 말이 끝났다고 보는 침묵 0.8초 → 0.6초(설정 가능).
- 오래 걸리는 작업(노래 찾기·파일 검색)은 "Right away, sir."로 바로 답하고, HUD에 언어 모델 준비 상태가 보입니다.

설정 패널: *Keep the language model loaded*(always/1h/15m/5m — 메모리를 돌려받고 싶다면), *Pause that ends a spoken command*.
자세한 원인과 대책: **[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)** "답이 늦게 나올 때".

---

## 🧩 폴더 구조

```
core/      새 시냅스-퍼셉트론 + 뇌 기반 3D 신경망 + 출력 제어 계층 + 동기 코어(drive.py)
           + 자기 코어(self_model.py: 고정 지침 + 스스로 배우는 자기 모델) (+ demo.py)
agent/     토큰 인증 명령 버스 서버 · 오케스트레이터(스트리밍) · NLU · 권한 · 설정 · 한국어 응답 · 스킬 ·
           언어 엔진(llm_ollama.py + ollama_service.py: 프록시 우회·자동 시작·포트 이동·모델 다운로드·단계 하향)
           skills/ 파일 · 앱(시작 메뉴/UWP 검색) · 창/키보드/스크린샷 · 시스템 · 브라우저 · 미디어 · 음악 · 장치 ·
                   셸(shell.py) · 마이크 점검(voicecheck) · 언어 엔진 점검/설치(llmcheck)
voice/     웨이크(Vosk 정확 구문 + Whisper 확인 / openWakeWord) · 마이크(mic.py: 장치·형식 자동, 무음·차단 감지) ·
           Whisper STT · 영국 TTS(Piper/Windows 음성) · 바지인 · 엔진 · 모델 자가 복구(models.py)
recorder/  모든 기록(작업/명령/생성 파일/대화/설명/옵션/추천/체크포인트/감사)
overlay/   Electron 홀로그램 HUD · Three.js 3D 공간 · MediaPipe 손동작 · 배경화면 창 · 설정 패널 · native/workerw.ps1
boot/      자동시작 등록 · 자가복구 슈퍼바이저(jarvis_service.py) · 시작 확인 런처(launcher.py) ·
           화면 표시부 런타임 설치(overlay_runtime.py) · 공용 도구(common.py)
scripts/   setup_windows.ps1(설치) · healthcheck.py · mic_check.py(TEST_MICROPHONE) · llm_check.py(TEST_LANGUAGE_ENGINE) ·
           mock_run.py · set_config.py
dev/       개발 워크스페이스(v1.5.0): 워크스페이스·스케줄러·코딩 루프·검사관·검증기·파일/변환·링크·템플릿 11종
tests/     단위 · 음성 엔진 · 실서버 E2E · 시작 체인(test_boot) · 자기 코어(test_self_model) · 응답 속도(test_speed) ·
           두뇌 시작(test_startup) · 동작(test_actions) · 개발자(test_dev_core/files/agent/service) 테스트
docs/      ARCHITECTURE · REQUIREMENTS_MAP · SECURITY · WAKE_WORD · DRIVE · SELF_MODEL · TROUBLESHOOTING · DEV_WORKSPACES
INSTALL_JARVIS.bat · START_JARVIS.bat · STOP_JARVIS.bat · START_JARVIS_SAFE_GRAPHICS.bat · UNINSTALL_JARVIS.bat ·
TEST_MICROPHONE.bat · TEST_LANGUAGE_ENGINE.bat
```

요구사항 21개 + 추가 2개의 구현 위치·상태: **[docs/REQUIREMENTS_MAP.md](docs/REQUIREMENTS_MAP.md)** · 변경 내역: **[CHANGELOG.md](CHANGELOG.md)**

---

## 🔧 검증 (빌드 호스트에서 실행한 것)

```bash
python scripts/healthcheck.py          # 설정·모듈·코어 경로·선택 라이브러리 점검
python -m core.demo                    # 신경 코어 실제 구동
python tests/test_core.py              # 코어·NLU·기록 단위 테스트
python tests/test_phase2.py            # 의도·스트리밍 분할·설정 검증·한국어 응답·보안 도우미
python tests/test_voice_engine.py      # 음성 상태기계(가짜 오디오 장치): 웨이크→응답→듣기, 바지인, 음소거, 잔향·잡음,
                                       #   Whisper 웨이크 확인, 무음·개인 정보 차단 감지, 장치 전환, 루프 오류 생존
python tests/test_voice_parts.py       # 마이크 형식 변환·장치 선택, Whisper 로딩·필터, 웨이크 판정, 모델 복구, 마이크 점검
python tests/test_llm_engine.py        # 언어 엔진: 프록시 우회, 자동 시작, 포트 이동, 모델 다운로드·단계 하향, 오류 분류, 상태 보고
python tests/test_shell.py             # 셸: 실행·시간 초과, 위험 명령 확인, 묻기/허용/거부, 모델의 권한 변경 차단, UAC 경유 관리자 실행
python tests/test_server_e2e.py        # 실제 서버 + 토큰 WebSocket (fastapi/uvicorn/httpx/websockets 필요)
python tests/test_drive.py             # 동기 코어와 안전 불변식
python tests/test_self_model.py        # 자기 코어: 고정 지침·학습·가르치기·잊기·안전 불변식·오케스트레이터 통합
python tests/test_boot.py              # 시작 체인: 콘솔 없는 실행, 슈퍼바이저 재시작·크래시 루프·종료, 런타임 검증, 런처 진단
python tests/test_speed.py             # 응답 속도: 메시 예산·동일성, 모델 유지·예열, 캐시 친화 프롬프트, 음성 파이프라인
python tests/test_startup.py           # 두뇌 시작: 포트 충돌 시 자동 이동, 시작 단계, 막히지 않는 /status, 슈퍼바이저 준비 판정
python tests/test_actions.py           # 명령이 실제로 실행됨: 일상 표현, 도구 호출, 말로 묻는 허락, 3D 닫기, 타이머
python tests/test_dev_core.py          # 개발자: 워크스페이스·요청 쌓기·기록/되돌리기·스케줄러·터미널 범위·검증기(실제 브라우저)
python tests/test_dev_files.py         # 개발자: 형식 판별·PE·PyInstaller·GBA·IPS/BPS·타일·압축·변환·도구 설치 후 재시도
python tests/test_dev_agent.py         # 개발자: 대본 모델로 코딩 루프 전체(검사관·투표·감사·검토·정체 대응·쌓인 요청·파서·작은 모델 보조)
python tests/test_dev_service.py       # 개발자: 실제 서버 안에서 HUD 메시지·요청→제품·링크·되돌리기·변환·말
python scripts/mock_run.py             # Ollama·오디오 없이 명령 버스 전체 경로
python boot/launcher.py --status       # 지금 무엇이 떠 있는지
```
추가로 **실제 Electron 앱**(main 프로세스 + preload + 렌더러)을 가상 디스플레이에서 실제 백엔드에 연결해 19개 시나리오(시작 배너,
창 표시·항상 위·작업 영역, 토큰·포트 전달, WAKE, 3D 열기·추가·복제·저장·.glb 내보내기, 신경망 보기, 스트리밍 대화, 자기 코어,
설정 변경, 권한 대화상자, 한국어 전환, 실제 배경화면 창, Quit 종료 코드)를 통과시켰고, **START가 실행하는 전체 체인**
(런처 → 슈퍼바이저 → 백엔드 + Electron)을 실제로 돌려 정상 시작·이미 실행 중·강제 종료 후 복구·고아 프로세스 정리·
v1.2에서 넘겨받기·런타임 자동 설치·오프라인·포트 충돌·설정 파일 손상·동시 실행을 확인했습니다. Windows용 Electron 압축 파일도
같은 코드로 받아 체크섬 검증·압축 해제(`electron.exe`)까지 확인했습니다.
Windows용 Python 의존성 84개가 **컴파일러 없이 설치되는 휠**로만 해결되는 것은 `uv pip compile --python-platform windows`로
확인했습니다. `.bat`·`.ps1`은 이 환경에서 실행할 수 없어 정적으로만 점검했으므로(그래서 일부러 얇게 만들고 로직은 테스트되는
파이썬에 두었습니다), 실제 오디오 장치·Windows 셸(예약 작업, UAC, WorkerW)·투명 창 합성은 Windows에서 확인이 필요합니다.

## 🔒 보안·동의
명령 버스는 127.0.0.1에만 열리고, 매 실행마다 새로 만드는 토큰(`data/session.token`)이 있어야 접속됩니다.
웹페이지는 접속할 수 없습니다. 범위는 `config/permissions.json` 또는 설정 패널에서 조정하고, 모든 동작은
`data/audit/audit.log`에 남습니다. 자세한 내용: **[docs/SECURITY.md](docs/SECURITY.md)**

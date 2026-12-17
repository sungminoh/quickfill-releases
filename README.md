# QuickFill for Mac

Dictate into any app from the menu bar. Press a shortcut, speak, press it again, and the text is pasted where your cursor is, optionally cleaned up by AI. Your voice is recognized on your Mac and never leaves it.

![QuickFill for Mac](images/mac-en.png)

**[Download QuickFill for Mac (DMG)](https://github.com/sungminoh/quickfill-releases/releases/latest/download/QuickFill.dmg)** · [All releases](https://github.com/sungminoh/quickfill-releases/releases)

Requires macOS 15 or later on an Apple silicon Mac.

## Install

1. Open `QuickFill.dmg` and drag QuickFill into Applications.
2. Open QuickFill. It lives in the menu bar. The setup window asks for the microphone, Accessibility, and optionally paste access: set QuickFill to **Always Allow** in System Settings › Privacy & Security, or macOS asks every time and QuickFill skips clipboard collection.
3. Download the recommended speech model (Whisper Large v3 Turbo). It is then prepared for your Mac's Neural Engine, which takes about two minutes once.

## Use

- **⌃⌥D**: click into any text field, press, speak, press again. Esc cancels.
- **⌃⌥V**: one panel for the clipboard, snippets, dictation history and AI actions on selected text.

Both shortcuts can be changed in Settings. With iCloud, QuickFill on your Mac and iPhone stay in sync.

## Updates

From version 1.0.2, QuickFill checks for a new version once a day and installs it (Settings › General has the switches). If you have 1.0.1 or earlier, download the DMG once more and replace the app; your settings, history and models are kept. All versions are on the [releases page](https://github.com/sungminoh/quickfill-releases/releases).

## Privacy

What you dictate, copy or write never goes to the developer. From version 1.2, QuickFill counts, anonymously, which features are used and whether they work: how dictations, AI runs and model installs ended, which kind of engine and model they used and how long they took, in ranges; with the app version, Mac model, macOS version, language and country. Settings › General › Anonymous Usage Statistics shows the random ID to quote if you want those counts deleted. Earlier versions send nothing.

[Website](https://quickfill.eoh-labs.com/) · [Privacy policy](https://quickfill.eoh-labs.com/privacy/) · [Support](https://quickfill.eoh-labs.com/support/)

---

## 한국어

메뉴 막대에서 어느 앱에든 받아쓰기를 합니다. 단축키를 누르고 말한 다음 다시 누르면 커서 자리에 글이 들어가고, 원하면 AI가 다듬어 줍니다. 음성은 Mac 안에서 인식되고 밖으로 나가지 않습니다.

![QuickFill for Mac](images/mac-ko.png)

**[QuickFill for Mac 다운로드 (DMG)](https://github.com/sungminoh/quickfill-releases/releases/latest/download/QuickFill.dmg)**

Apple 실리콘 Mac, macOS 15 이상이 필요합니다.

1. `QuickFill.dmg`를 열고 QuickFill을 응용 프로그램 폴더로 끌어 놓습니다.
2. QuickFill을 엽니다(메뉴 막대에 있습니다). 시작 도우미에서 마이크, 손쉬운 사용, (선택) 붙여넣기 권한을 허용합니다. 붙여넣기는 시스템 설정 › 개인정보 보호 및 보안에서 **항상 허용**으로 두세요. 아니면 매번 묻고, 클립보드는 모으지 않습니다.
3. 추천 음성 모델(Whisper Large v3 Turbo)을 받습니다. 처음 한 번 이 Mac의 Neural Engine에 맞게 준비하는 데 2분쯤 걸립니다.

**⌃⌥D**로 받아쓰기, **⌃⌥V**로 클립보드·스니펫·기록·AI 패널을 엽니다. 단축키는 설정에서 바꿀 수 있습니다.

1.0.2부터는 하루에 한 번 새 버전을 확인해 설치합니다(설정 › 일반). 1.0.1 이하라면 DMG를 한 번만 더 받아 앱을 바꿔 주세요. 설정, 기록, 모델은 그대로 남습니다. 모든 버전은 [릴리스 페이지](https://github.com/sungminoh/quickfill-releases/releases)에 있습니다.

받아쓰거나 복사하거나 쓴 내용은 개발자에게 가지 않습니다. 1.2부터 어떤 기능이 쓰이고 잘 되는지만 익명으로 셉니다. 받아쓰기, AI 실행, 모델 설치의 결과와 엔진·모델의 종류, 걸린 시간의 구간, 그리고 앱 버전, Mac 모델, macOS 버전, 언어, 국가입니다. 설정 › 일반 › 익명 사용 통계에서 그 집계의 삭제를 요청할 때 쓰는 무작위 ID를 볼 수 있습니다. 이전 버전은 아무것도 보내지 않습니다. 자세한 내용은 [개인정보처리방침](https://quickfill.eoh-labs.com/ko/privacy/)에 있습니다.

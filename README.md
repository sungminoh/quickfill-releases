# QuickFill for Mac

Dictate into any app from the menu bar. Press a shortcut, speak, press it again, and the text is pasted where your cursor is, optionally cleaned up by AI. Speech recognition runs on your Mac with Whisper, Parakeet or Apple's engine: free, offline, with no usage limit and no account.

![QuickFill for Mac](images/mac-en.png)

**[Download QuickFill for Mac (DMG)](https://github.com/sungminoh/quickfill-releases/releases/latest/download/QuickFill.dmg)** · [All releases](https://github.com/sungminoh/quickfill-releases/releases) · [What it does, and which model to pick](https://quickfill.eoh-labs.com/mac-dictation/?ref=github)

Requires macOS 15 or later on an Apple silicon Mac.

## Install

1. Open `QuickFill.dmg` and drag QuickFill into Applications.
2. Open QuickFill. It lives in the menu bar. The setup window asks for the microphone, Accessibility, and optionally paste access: set QuickFill to **Always Allow** in System Settings › Privacy & Security, or macOS asks every time and QuickFill skips clipboard collection.
3. Download the recommended speech model (Whisper Large v3 Turbo). It is a 1.6 GB download, then prepared for your Mac's Neural Engine, which takes about two minutes once.

In a hurry? In Open QuickFill › Models › Speech Recognition, pick the QuickFill Model: online, no download, free for 10 minutes a month. It asks before your first dictation is sent.

## Use

- **⌃⌥D**: click into any text field, press, speak, press again. Esc cancels.
- **⌃⌥V**: one panel for the clipboard, snippets, dictation history and AI actions on selected text.
- **⌃⌥C**: an AI chat that stays above your other windows.

The shortcuts can be changed in Settings › General. AI actions run on Apple Intelligence, Ollama, LM Studio, the QuickFill Model or your own API key. With iCloud, QuickFill on your Mac and iPhone stay in sync.

## Updates

QuickFill checks for a new version once a day and offers it in its menu. Turn on automatic installation in Settings › General, and it installs when you quit the app. All versions, with their SHA-256 checksums, are on the [releases page](https://github.com/sungminoh/quickfill-releases/releases).

## Privacy

With an on-device model, speech recognition happens on your Mac. The online QuickFill Model runs only once you allow it, and an API connection only once you add it. The [privacy policy](https://quickfill.eoh-labs.com/privacy/) has the rest.

[Website](https://quickfill.eoh-labs.com/?ref=github) · [Privacy policy](https://quickfill.eoh-labs.com/privacy/) · [Support](https://quickfill.eoh-labs.com/support/)

---

## 한국어

메뉴 막대에서 어느 앱에든 받아쓰기를 합니다. 단축키를 누르고 말한 다음 다시 누르면 커서 자리에 글이 들어가고, 원하면 AI가 다듬어 줍니다. 음성 인식은 Whisper, Parakeet, Apple 음성 인식 중 고른 것으로 Mac 안에서 돕니다. 무료이고 오프라인에서도 되며, 사용량 제한과 계정이 없습니다.

![QuickFill for Mac](images/mac-ko.png)

**[QuickFill for Mac 다운로드 (DMG)](https://github.com/sungminoh/quickfill-releases/releases/latest/download/QuickFill.dmg)** · [Mac 앱 소개와 모델 고르기](https://quickfill.eoh-labs.com/ko/mac-dictation/?ref=github)

Apple 실리콘 Mac, macOS 15 이상이 필요합니다.

1. `QuickFill.dmg`를 열고 QuickFill을 응용 프로그램 폴더로 끌어 놓습니다.
2. QuickFill을 엽니다(메뉴 막대에 있습니다). 시작 도우미에서 마이크, 손쉬운 사용, (선택) 붙여넣기 권한을 허용합니다. 붙여넣기는 시스템 설정 › 개인정보 보호 및 보안에서 **항상 허용**으로 두세요. 아니면 매번 묻고, 클립보드는 모으지 않습니다.
3. 추천 음성 모델(Whisper Large v3 Turbo, 1.6GB)을 받습니다. 처음 한 번 이 Mac의 Neural Engine에 맞게 준비하는 데 2분쯤 걸립니다.

**⌃⌥D**로 받아쓰기, **⌃⌥V**로 클립보드·스니펫·기록·AI 패널을, **⌃⌥C**로 AI 대화를 엽니다. 단축키는 설정 › 일반에서 바꿀 수 있습니다. 바로 써 보고 싶다면 QuickFill 열기 › 모델 › 음성 인식에서 QuickFill 모델을 고르세요. 내려받지 않고 온라인으로 받아쓰며 매달 10분까지 무료이고, 처음 보내기 전에 허용할지 묻습니다.

하루에 한 번 새 버전을 확인해 메뉴에서 알려 줍니다. 설정 › 일반에서 자동 설치를 켜면 앱을 종료할 때 설치합니다. 모든 버전과 SHA-256 체크섬은 [릴리스 페이지](https://github.com/sungminoh/quickfill-releases/releases)에 있습니다.

기기 안 모델을 쓰면 음성 인식이 Mac 안에서 끝납니다. 온라인 QuickFill 모델은 허용한 뒤에만, API 연결은 직접 추가한 뒤에만 씁니다. 자세한 내용은 [개인정보처리방침](https://quickfill.eoh-labs.com/ko/privacy/)에 있습니다.

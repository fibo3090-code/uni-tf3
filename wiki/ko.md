[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · **한국어** · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: 도움말과 문제 해결

**[문제 신고](https://github.com/fibo3090-code/uni-tf3/issues/new?template=ko.yml)**

Uni는 아직 출시되지 않았습니다. 이 안내는 첫 버전을 설명합니다. *기울임꼴* 이름은 영어판 게임의 표기입니다.

## 게임이 꺼지거나 멈춤

1. 게임을 다시 실행하고 문제가 생기기 **전**의 저장 파일을 불러오세요. 자동 저장은 *Load Game*에서 게임 카드의 설정 아이콘을 누르면 볼 수 있습니다.
2. 같은 순간에 다시 일어나면 [원인이 되는 모드를 찾으세요](#fault).
3. 두 경우 모두 [비정상 종료 파일](#files)과 함께 [보고서를 보내세요](#report). 비정상 종료 뒤에는 Uni가 버튼에 점을 표시하고 도움을 제안합니다.

## 게임이 실행되지 않음

1. **게임 파일을 검사하세요.** Steam: 게임을 마우스 오른쪽 버튼으로 누르고 *Properties*에서 파일을 검사하는 항목을 고릅니다. Epic: 게임 옆의 점 세 개, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **그래픽 카드 드라이버를 업데이트하세요.**
3. **게임을 닫은 상태에서 `shader_cache` 폴더를 삭제하세요.** [`crash_dump`](#files) 옆에 있으며 게임이 다시 만듭니다. 같은 곳에 저장 파일이 있으니 다른 것은 삭제하지 마세요.

## 저장한 게임이 불러와지지 않음

- ***Load Game* 버튼이 회색일 때:** 모드가 빠졌을 가능성이 큽니다. 게임 카드의 설정 아이콘을 눌러 모드 목록을 보고, 빠진 모드를 다시 구독하세요.
- **불러오는 중에 꺼질 때:** 이번에는 모든 모드를 끄고, *Mod Hub*에서 로그아웃한 뒤 게임을 다시 실행하세요. 확인만 하는 것이니 **원래 게임에 덮어써 저장하지 마세요**. 모드가 없으면 손상될 수 있습니다.

## Uni가 보이지 않음

- **구독만으로는 부족합니다.** 모드는 게임마다 따로 켭니다. 새 게임: *Add Mods* 탭에서 *Activate*. 기존 게임: 카드의 설정 아이콘을 누른 뒤 모드 목록.
- **Uni: Core도 켜세요.** 다른 모든 Uni 모드에 필요합니다.
- **내려받기에 실패할 때(오류 20997):** *Mod Hub*에서 자신의 이름을 눌러 로그아웃한 뒤 다시 로그인하세요.

<a name="fault"></a>

## 원인이 되는 모드 찾기

1. Uni 모드만 켜고 **새 게임**을 시작하세요. 문제가 있으면 Uni 때문입니다. 보고서를 보내세요.
2. 문제가 없으면 다른 모드를 절반씩 다시 켜면서 문제가 돌아오는지 보세요. 원인은 마지막에 켠 절반에 있습니다. 그것을 다시 절반으로 나누세요.
3. Uni가 아니더라도 그 모드의 이름을 보고서에 써 주세요. 두 모드가 서로 방해할 수 있습니다. 게임이 느릴 때도 이 방법을 쓸 수 있습니다.

<a name="files"></a>

## 비정상 종료 파일 찾기

Uni의 보고서 창에서 **비정상 종료 폴더 열기**를 누르세요. Uni가 없으면 게임의 *Settings*, *Advanced*, *Open User Data Folder*에서 `crash_dump` 폴더를 여세요. 게임이 열리지 않으면 여기에서 찾으세요.

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

가장 최근의 `.json` 파일과 같은 시각의 `.txt` 파일을 가져오세요. `stdout.txt`는 실행할 때마다 새로 쓰이니, 필요하면 게임을 다시 실행하기 전에 가져오세요.

**이 파일에는 Windows 계정 이름이 들어 있을 수 있습니다.** 보고서는 공개되므로 보내기 전에 찾아서 지우세요.

## 게임에서 Uni 제거하기

1. **Uni 설정**의 **Uni 제거** 탭에서 **제거 준비**를 누르세요. 모두 준비되었다고 Uni가 알려 줄 때까지 게임을 계속 돌리세요.
2. 저장하고 종료한 뒤, 그 게임에서 Uni 모드를 끄세요. 모드가 빠졌다고 나오지만 정상입니다.

<a name="report"></a>

## 문제 신고

1. 게임에서 **Uni 설정**을 열고 아래쪽의 **문제 신고**를 누르세요. 이 버튼은 첫 버전부터 있습니다.
2. 무슨 문제인지 쓰세요. 그러면 게임이 주소를 하나 알려 줍니다. 그 주소를 복사하세요.
3. 브라우저에서 열면 이미 채워진 한국어 양식이 나옵니다. **Create**를 누르세요.

**양식이 비어 있나요?** 게임에서 **전체 보고서 저장**을 누르고, `uni_report.lua`를 메모장으로 열어 내용을 첫 번째 칸에 붙여넣으세요.

**콘솔이거나 게임이 열리지 않을 때:** [양식을 직접 여세요](https://github.com/fibo3090-code/uni-tf3/issues/new?template=ko.yml). 보고서 카드 사진을 올리거나 첫 번째 칸에 "없음"이라고 쓰세요.

**이 페이지는 공개되어 있습니다.** 보내신 내용은 누구나 읽을 수 있습니다.

### 보고서에 들어 있는 것

게임 버전, 언어, Uni 모드와 그 버전, 발견된 다른 모드, 노선과 차량 수, 플레이 시간, 바꾼 설정, Uni가 잡아낸 오류입니다. 복사하기 전에 게임이 모든 내용을 보여 줍니다. 이름, 회사, 저장 파일은 들어 있지 않습니다.

---

모드가 하나도 없어도 문제가 생기나요? 그렇다면 게임 자체의 문제입니다: [Urban Games 지원](https://www.transportfever3.com/support/).

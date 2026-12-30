[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · **繁體中文**

# Uni：說明與疑難排解

**[報告問題](https://github.com/fibo3090-code/uni-tf3/issues/new?template=zh-tw.yml)**

Uni 尚未發布：本指南介紹的是第一個版本。*斜體* 名稱是英文版遊戲中的名稱。

## 遊戲崩潰或卡死

1. 重新啟動遊戲，載入問題出現**之前**的存檔。自動存檔：開啟 *Load Game*，再點擊你的遊戲卡片上的設定圖示。
2. 如果在同一時刻再次發生，請[找出有問題的模組](#fault)。
3. 無論哪種情況，都請[傳送報告](#report)並附上[崩潰檔案](#files)。崩潰之後，Uni 會在自己的按鈕上顯示一個圓點，並提供協助。

## 遊戲無法啟動

1. **檢查遊戲檔案。** Steam：右鍵點擊遊戲，選擇 *Properties*，再選擇驗證檔案的選項。Epic：點擊遊戲旁的三個點，選擇 *Verify*。GOG Galaxy：*Manage Installation*，再選 *Verify / Repair*。
2. **更新顯示卡驅動程式。**
3. **關閉遊戲後，刪除 `shader_cache` 資料夾。** 它在 [`crash_dump`](#files) 旁邊，遊戲會重新產生。不要刪除那裡的其他內容：你的存檔也在同一位置。

## 存檔無法載入

- ***Load Game* 按鈕是灰色的：** 很可能缺少某個模組。點擊該遊戲卡片上的設定圖示，查看模組清單，然後重新訂閱缺少的模組。
- **載入時崩潰：** 這次載入時關閉所有模組，在 *Mod Hub* 中登出，然後重新啟動遊戲。這只是測試：**不要覆蓋你的存檔**，缺少模組時存檔可能會損壞。

## Uni 沒有出現

- **只訂閱還不夠：** 每個遊戲都要單獨啟用模組。新遊戲：*Add Mods* 分頁，然後 *Activate*。已有遊戲：點擊其卡片上的設定圖示，再開啟模組清單。
- **也要啟用 Uni: Core。** 其他所有 Uni 模組都需要它。
- **下載失敗（錯誤 20997）：** 在 *Mod Hub* 中點擊你的名字，登出，然後重新登入。

<a name="fault"></a>

## 找出有問題的模組

1. 只用 Uni 模組開始一個**新遊戲**。如果問題仍然出現，就是 Uni 的問題：請傳送報告。
2. 如果沒有出現，就每次重新啟用一半的其他模組，直到問題再次出現。有問題的模組就在最後那一半裡：再把它分成兩半。
3. 即使不是 Uni，也請在報告中寫出該模組的名稱：兩個模組可能互相干擾。遊戲很慢時也可以用這個方法。

<a name="files"></a>

## 找到崩潰檔案

在 Uni 的報告視窗中點擊**開啟崩潰資料夾**。沒有 Uni 時：在遊戲的 *Settings* 中選擇 *Advanced*，點擊 *Open User Data Folder*，再開啟 `crash_dump` 資料夾。如果遊戲打不開，請在這裡尋找：

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

取最新的 `.json` 檔案和同一時間的 `.txt` 檔案。如果需要 `stdout.txt`，請在重新啟動遊戲之前取出：它在每次啟動時都會被重寫。

**這些檔案可能含有你的 Windows 帳戶名。** 報告是公開的，傳送前請找到並刪除。

## 從遊戲中移除 Uni

1. 開啟 **Uni 設定**，進入**移除 Uni** 分頁，點擊**準備移除**。讓遊戲繼續執行，直到 Uni 提示一切就緒。
2. 儲存並退出，然後為該遊戲關閉 Uni 模組。遊戲會提示缺少模組：這是正常的。

<a name="report"></a>

## 報告問題

1. 在遊戲中開啟 **Uni 設定**，然後點擊底部的**報告問題**。這個按鈕將隨第一個版本推出。
2. 說明出了什麼問題。遊戲隨後會給你一個網址：複製它。
3. 在瀏覽器中開啟它。中文表單會自動填好：點擊 **Create**。

**表單是空的？** 在遊戲中點擊**儲存完整報告**，用記事本開啟 `uni_report.lua`，把內容貼到第一個框中。

**主機玩家，或遊戲打不開時：** 請直接[開啟表單](https://github.com/fibo3090-code/uni-tf3/issues/new?template=zh-tw.yml)。上傳報告卡片的照片，或在第一個框中寫「無」。

**本頁面是公開的。** 所有人都能看到你送出的內容。

### 報告包含什麼

遊戲版本、語言、Uni 模組及其版本、發現的其他模組、路線和車輛數量、遊戲時間、你更改過的設定，以及 Uni 捕捉到的錯誤。複製之前，遊戲會向你顯示全部內容。其中不含姓名、公司或存檔。

---

不用任何模組也會出現問題？那就是遊戲本身的問題：[Urban Games 支援](https://www.transportfever3.com/support/)。

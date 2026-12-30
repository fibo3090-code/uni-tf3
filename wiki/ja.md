[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · **日本語** · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni：ヘルプとトラブル解決

**[問題を報告](https://github.com/fibo3090-code/uni-tf3/issues/new?template=ja.yml)**

Uni はまだ公開されていません。このガイドは最初のバージョンについて説明しています。*斜体* の名前は英語版ゲームでの表記です。

## ゲームが落ちる、固まる

1. ゲームを再起動し、問題が起きる**前**のセーブデータを読み込みます。自動セーブは *Load Game* を開き、ゲームのカードにある設定アイコンから選べます。
2. 同じところでまた起きる場合は、[原因の Mod を探してください](#fault)。
3. どちらの場合も、[異常終了時のファイル](#files)を付けて[報告を送ってください](#report)。異常終了のあと、Uni はボタンに点を表示し、手助けを提案します。

## ゲームが起動しない

1. **ゲームファイルを確認します。** Steam：ゲームを右クリックし、*Properties* からファイルの整合性を確認する項目を選びます。Epic：ゲームの横の三点メニューから *Verify*。GOG Galaxy：*Manage Installation* から *Verify / Repair*。
2. **グラフィックドライバーを更新します。**
3. **ゲームを閉じて `shader_cache` フォルダーを削除します。** [`crash_dump`](#files) の隣にあり、ゲームが作り直します。同じ場所にセーブデータもあるので、ほかのものは削除しないでください。

## セーブデータが読み込めない

- ***Load Game* ボタンが灰色のとき：** Mod が足りない可能性が高いです。ゲームのカードの設定アイコンから Mod の一覧を確認し、足りない Mod をもう一度サブスクライブしてください。
- **読み込み中に落ちるとき：** この読み込みではすべての Mod をオフにし、*Mod Hub* からサインアウトしてゲームを再起動します。これは確認のためだけです。**元のデータに上書きセーブしないでください。** Mod なしでは壊れることがあります。

## Uni が表示されない

- **サブスクライブだけでは有効になりません。** Mod はゲームごとに有効にします。新しいゲーム：*Add Mods* タブで *Activate*。既存のゲーム：カードの設定アイコンから Mod の一覧へ。
- **Uni: Core も有効にしてください。** ほかの Uni の Mod はすべてこれを必要とします。
- **ダウンロードに失敗するとき（エラー 20997）：** *Mod Hub* で自分の名前を押してサインアウトし、もう一度サインインしてください。

<a name="fault"></a>

## 原因の Mod を見つける

1. Uni の Mod だけで**新しいゲーム**を始めます。それでも問題が起きれば Uni が原因です。報告を送ってください。
2. 起きなければ、ほかの Mod を半分ずつ有効に戻し、問題が再び起きるまで続けます。原因は最後に戻した半分の中にあります。さらに半分に分けて探してください。
3. Uni でなくても、その Mod の名前を報告に書いてください。二つの Mod が干渉することがあります。ゲームが重いときにもこの方法が使えます。

<a name="files"></a>

## 異常終了時のファイルを見つける

Uni の報告ウィンドウで**異常終了のフォルダーを開く**を押します。Uni がない場合は、ゲームの *Settings*、*Advanced*、*Open User Data Folder* から `crash_dump` フォルダーを開きます。ゲームが開かない場合の場所は次のとおりです。

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

最新の `.json` ファイルと、同じ時刻の `.txt` ファイルを取ってください。`stdout.txt` は起動のたびに上書きされるので、必要な場合はゲームを再起動する前に取ってください。

**これらのファイルには Windows のアカウント名が含まれていることがあります。** 報告は公開されるので、送る前に探して削除してください。

## ゲームから Uni を取り外す

1. **Uni 設定**の **Uni を取り外す**タブで、**取り外しの準備をする**を押します。すべて準備ができたと Uni が表示するまで、ゲームを動かしておいてください。
2. セーブして終了し、そのゲームで Uni の Mod をオフにします。Mod が足りないと表示されますが、正常です。

<a name="report"></a>

## 問題を報告

1. ゲームで **Uni 設定**を開き、下にある**問題を報告**を押します。このボタンは最初のバージョンから使えます。
2. 起きたことを書きます。するとゲームがアドレスを一つ表示するので、コピーしてください。
3. ブラウザーで開くと、入力済みの日本語フォームが表示されます。**Create** を押してください。

**フォームが空のとき：** ゲームで**完全な報告を保存**を押し、`uni_report.lua` をメモ帳で開いて、内容を最初の欄に貼り付けてください。

**ゲーム機の場合、またはゲームが開かない場合：** [フォームを直接開いてください](https://github.com/fibo3090-code/uni-tf3/issues/new?template=ja.yml)。報告カードの写真を付けるか、最初の欄に「なし」と書いてください。

**このページは公開されています。** 送った内容は誰でも読むことができます。

### 報告に含まれるもの

ゲームのバージョン、言語、Uni の Mod とそのバージョン、見つかった他の Mod、路線と車両の数、プレイ時間、変更した設定、Uni が検出したエラーです。コピーする前に、ゲームがすべての内容を表示します。名前、会社、セーブデータは含まれません。

---

Mod をすべて外しても問題が起きるときは、ゲーム本体が原因です。[Urban Games のサポート](https://www.transportfever3.com/support/)へどうぞ。

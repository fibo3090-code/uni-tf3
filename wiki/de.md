[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · **Deutsch** · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: Hilfe und Fehlersuche

**[Problem melden](https://github.com/fibo3090-code/uni-tf3/issues/new?template=de.yml)**

Uni ist noch nicht erschienen: Diese Anleitung beschreibt die erste Version. *Kursive* Namen sind die des Spiels auf Englisch.

## Das Spiel stürzt ab oder friert ein

1. Starte das Spiel neu und lade einen Spielstand von **vor** dem Problem. Automatische Spielstände: *Load Game*, dann das Einstellungssymbol auf der Karte deines Spiels.
2. Passiert es im selben Moment wieder, [suche den Mod, der schuld ist](#fault).
3. Schick in beiden Fällen [einen Bericht](#report) mit den [Absturzdateien](#files). Nach einem Absturz zeigt Uni einen Punkt auf seinem Knopf und bietet Hilfe an.

## Das Spiel startet nicht

1. **Prüfe die Spieldateien.** Steam: Rechtsklick auf das Spiel, *Properties*, dann die Option zum Überprüfen der Dateien. Epic: die drei Punkte neben dem Spiel, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Aktualisiere den Treiber** deiner Grafikkarte.
3. **Lösche bei geschlossenem Spiel den Ordner `shader_cache`.** Er liegt neben [`crash_dump`](#files), und das Spiel legt ihn neu an. Lösche dort nichts anderes: Deine Spielstände liegen am selben Ort.

## Ein Spielstand lässt sich nicht laden

- **Der Knopf *Load Game* ist grau:** Wahrscheinlich fehlt ein Mod. Klicke auf das Einstellungssymbol auf der Karte des Spiels, sieh dir die Mod-Liste an und abonniere den fehlenden Mod neu.
- **Das Spiel stürzt beim Laden ab:** Schalte für diesen Versuch alle Mods aus, melde dich im *Mod Hub* ab und starte das Spiel neu. Das ist nur ein Test: **Überschreibe deinen Spielstand nicht**, ohne seine Mods kann er beschädigt werden.

## Uni erscheint nicht

- **Abonnieren reicht nicht:** Ein Mod wird für jedes Spiel aktiviert. Neues Spiel: der Reiter *Add Mods*, dann *Activate*. Vorhandenes Spiel: das Einstellungssymbol auf seiner Karte, dann die Mod-Liste.
- **Aktiviere auch Uni: Core.** Alle anderen Uni-Mods brauchen ihn.
- **Der Download schlägt fehl (Fehler 20997):** Klicke im *Mod Hub* auf deinen Namen, melde dich ab und wieder an.

<a name="fault"></a>

## Den Mod finden, der schuld ist

1. Beginne ein **neues Spiel** nur mit den Uni-Mods. Ist das Problem da, kommt es von Uni: Schick einen Bericht.
2. Wenn nicht, schalte deine anderen Mods hälftig wieder ein, bis es zurückkommt. Der schuldige Mod steckt in der letzten Hälfte: Teile sie noch einmal.
3. Nenne diesen Mod in deinem Bericht, auch wenn es nicht Uni ist: Zwei Mods können sich stören. Das hilft auch, wenn das Spiel langsam ist.

<a name="files"></a>

## Die Absturzdateien finden

Im Berichtsfenster von Uni: **Absturzordner öffnen**. Ohne Uni: *Settings* des Spiels, *Advanced*, *Open User Data Folder*, dann der Ordner `crash_dump`. Lässt sich das Spiel nicht öffnen, sieh hier nach:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Nimm die neueste `.json`-Datei und die `.txt`-Datei derselben Uhrzeit. Willst du `stdout.txt`, tu es vor dem nächsten Start: Sie wird bei jedem Start neu geschrieben.

**Diese Dateien können den Namen deines Windows-Kontos enthalten.** Such danach und entferne ihn vor dem Senden, denn Berichte sind öffentlich.

## Uni aus einem Spiel entfernen

1. Öffne **Uni-Einstellungen**, den Reiter **Uni entfernen**, dann **Entfernen vorbereiten**. Lass das Spiel laufen, bis Uni sagt, dass alles bereit ist.
2. Speichere, beende das Spiel und schalte dann die Uni-Mods für dieses Spiel aus. Das Spiel meldet fehlende Mods: Das ist normal.

<a name="report"></a>

## Problem melden

1. Öffne im Spiel **Uni-Einstellungen** und dann unten **Problem melden**. Dieser Knopf kommt mit der ersten Version.
2. Sag, was schiefging. Das Spiel gibt dir dann eine einzige Adresse: Kopiere sie.
3. Öffne sie in deinem Browser. Das Formular erscheint auf Deutsch und ist schon ausgefüllt: Klicke auf **Create**.

**Das Formular ist leer?** Klicke im Spiel auf **Ganzen Bericht speichern**, öffne `uni_report.lua` mit dem Editor und füge den Text in das erste Feld ein.

**Auf einer Konsole, oder wenn sich das Spiel nicht öffnen lässt:** [Öffne das Formular](https://github.com/fibo3090-code/uni-tf3/issues/new?template=de.yml) selbst. Füge ein Foto der Berichtskarte hinzu oder schreib „keiner“ in das erste Feld.

**Diese Seite ist öffentlich.** Alle können lesen, was du schickst.

### Was der Bericht enthält

Die Spielversion, die Sprache, die Uni-Mods und ihre Version, andere gefundene Mods, die Zahl der Linien und Fahrzeuge, die Spielzeit, die geänderten Einstellungen und die Fehler, die Uni abgefangen hat. Das Spiel zeigt dir alles, bevor du es kopierst. Er enthält keinen Namen, keine Firma und keinen Spielstand.

---

Das Problem tritt auch ganz ohne Mods auf? Dann kommt es vom Spiel: [Hilfe von Urban Games](https://www.transportfever3.com/support/).

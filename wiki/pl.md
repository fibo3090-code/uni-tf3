[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · **Polski** · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: pomoc i rozwiązywanie problemów

**[Zgłoś problem](https://github.com/fibo3090-code/uni-tf3/issues/new?template=pl.yml)**

Uni jeszcze się nie ukazało: ten poradnik opisuje pierwszą wersję. Nazwy pisane *kursywą* pochodzą z angielskiej wersji gry.

## Gra się zamyka lub zawiesza

1. Uruchom grę ponownie i wczytaj zapis **sprzed** problemu. Zapisy automatyczne: *Load Game*, a potem ikona ustawień na karcie Twojej gry.
2. Jeśli zdarzy się to znowu w tym samym momencie, [poszukaj winnego moda](#fault).
3. W obu przypadkach [wyślij raport](#report) z [plikami awarii](#files). Po awarii Uni pokazuje kropkę na swoim przycisku i proponuje pomoc.

## Gra się nie uruchamia

1. **Sprawdź pliki gry.** Steam: prawy przycisk myszy na grze, *Properties*, potem opcja sprawdzania plików. Epic: trzy kropki obok gry, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Zaktualizuj sterownik** karty graficznej.
3. **Przy zamkniętej grze usuń folder `shader_cache`.** Jest obok [`crash_dump`](#files), a gra utworzy go na nowo. Nie usuwaj tam niczego innego: w tym samym miejscu są Twoje zapisy.

## Zapis gry się nie wczytuje

- **Przycisk *Load Game* jest szary:** prawdopodobnie brakuje moda. Kliknij ikonę ustawień na karcie gry, sprawdź listę modów i zasubskrybuj brakujący ponownie.
- **Gra zamyka się podczas wczytywania:** wyłącz na tę próbę wszystkie mody, wyloguj się z *Mod Hub* i uruchom grę ponownie. To tylko test: **nie nadpisuj swojego zapisu**, bez modów może się uszkodzić.

## Uni się nie pojawia

- **Subskrypcja nie wystarczy:** mod włącza się osobno w każdej grze. Nowa gra: karta *Add Mods*, potem *Activate*. Istniejąca gra: ikona ustawień na jej karcie, potem lista modów.
- **Włącz też Uni: Core.** Potrzebują go wszystkie inne mody Uni.
- **Pobieranie się nie udaje (błąd 20997):** w *Mod Hub* kliknij swoją nazwę, wyloguj się i zaloguj ponownie.

<a name="fault"></a>

## Jak znaleźć winnego moda

1. Zacznij **nową grę** tylko z modami Uni. Jeśli problem występuje, pochodzi z Uni: wyślij raport.
2. Jeśli nie, włączaj pozostałe mody po połowie, aż problem wróci. Winny jest w ostatniej połowie: podziel ją jeszcze raz.
3. Podaj nazwę tego moda w raporcie, nawet jeśli to nie Uni: dwa mody mogą sobie przeszkadzać. To działa także wtedy, gdy gra działa wolno.

<a name="files"></a>

## Jak znaleźć pliki awarii

W oknie raportu Uni: **Otwórz folder awarii**. Bez Uni: *Settings* gry, *Advanced*, *Open User Data Folder*, potem folder `crash_dump`. Jeśli gra się nie otwiera, szukaj tutaj:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Weź najnowszy plik `.json` i plik `.txt` z tej samej godziny. Jeśli chcesz `stdout.txt`, zrób to przed ponownym uruchomieniem gry: jest nadpisywany przy każdym starcie.

**Te pliki mogą zawierać nazwę Twojego konta Windows.** Znajdź ją i usuń przed wysłaniem, bo raporty są publiczne.

## Usuwanie Uni z gry

1. Otwórz **Ustawienia Uni**, kartę **Usuń Uni**, potem **Przygotuj usunięcie**. Pozwól grze działać, aż Uni powie, że wszystko jest gotowe.
2. Zapisz, wyjdź, a potem wyłącz mody Uni dla tej gry. Gra powie, że brakuje modów: to normalne.

<a name="report"></a>

## Zgłoś problem

1. W grze otwórz **Ustawienia Uni**, a potem **Zgłoś problem** na dole. Ten przycisk pojawi się z pierwszą wersją.
2. Napisz, co poszło nie tak. Gra poda wtedy jeden adres: skopiuj go.
3. Otwórz go w przeglądarce. Formularz pojawi się po polsku, już wypełniony: naciśnij **Create**.

**Formularz jest pusty?** W grze naciśnij **Zapisz pełny raport**, otwórz `uni_report.lua` w Notatniku i wklej jego tekst w pierwsze pole.

**Na konsoli lub gdy gra się nie otwiera:** [otwórz formularz](https://github.com/fibo3090-code/uni-tf3/issues/new?template=pl.yml) bezpośrednio. Dodaj zdjęcie karty raportu albo wpisz „brak” w pierwszym polu.

**Ta strona jest publiczna.** Każdy może przeczytać to, co wyślesz.

### Co zawiera raport

Wersję gry, język, mody Uni i ich wersje, inne wykryte mody, liczbę linii i pojazdów, czas gry, zmienione ustawienia oraz błędy wychwycone przez Uni. Gra pokazuje wszystko, zanim to skopiujesz. Nie ma tam imienia, firmy ani zapisu gry.

---

Problem występuje też bez żadnych modów? W takim razie pochodzi z gry: [pomoc Urban Games](https://www.transportfever3.com/support/).

[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · [Italiano](https://github.com/fibo3090-code/uni-tf3/wiki/it) · **Nederlands** · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: hulp en problemen oplossen

**[Een probleem melden](https://github.com/fibo3090-code/uni-tf3/issues/new?template=nl.yml)**

Uni is nog niet uitgebracht: deze gids beschrijft de eerste versie. *Cursieve* namen zijn die van het spel in het Engels.

## Het spel crasht of loopt vast

1. Start het spel opnieuw en laad een opgeslagen spel van **vóór** het probleem. Voor automatisch opgeslagen spellen: *Load Game*, dan het instellingenpictogram op de kaart van je spel.
2. Gebeurt het op hetzelfde moment weer, [zoek dan de mod die het veroorzaakt](#fault).
3. Stuur in beide gevallen [een rapport](#report) met de [crashbestanden](#files). Na een crash zet Uni een stip op zijn knop en biedt het hulp aan.

## Het spel start niet

1. **Controleer de spelbestanden.** Steam: klik met rechts op het spel, *Properties*, dan de optie die de bestanden controleert. Epic: de drie puntjes naast het spel, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Werk het stuurprogramma** van je videokaart bij.
3. **Verwijder met het spel gesloten de map `shader_cache`.** Die staat naast [`crash_dump`](#files) en het spel maakt hem opnieuw. Verwijder daar niets anders: je opgeslagen spellen staan op dezelfde plek.

## Een opgeslagen spel laadt niet

- **De knop *Load Game* is grijs:** er ontbreekt waarschijnlijk een mod. Klik op het instellingenpictogram op de kaart van het spel, bekijk de lijst met mods en abonneer je opnieuw op de ontbrekende mod.
- **Het spel crasht tijdens het laden:** zet voor deze keer alle mods uit, meld je af bij de *Mod Hub* en start het spel opnieuw. Dit is alleen een test: **sla niet op over je eigen spel heen**, zonder zijn mods kan het beschadigd raken.

## Uni verschijnt niet

- **Abonneren is niet genoeg:** een mod activeer je per spel. Nieuw spel: het tabblad *Add Mods*, dan *Activate*. Bestaand spel: het instellingenpictogram op de kaart, dan de lijst met mods.
- **Activeer ook Uni: Core.** Alle andere Uni-mods hebben die nodig.
- **Het downloaden mislukt (fout 20997):** klik in de *Mod Hub* op je naam, meld je af en weer aan.

<a name="fault"></a>

## De mod vinden die het veroorzaakt

1. Begin een **nieuw spel** met alleen de Uni-mods. Is het probleem er ook, dan komt het van Uni: stuur een rapport.
2. Zo niet, zet je andere mods dan per helft weer aan, tot het terugkomt. De oorzaak zit in de laatste helft: deel die opnieuw.
3. Noem die mod in je rapport, ook als het niet Uni is: twee mods kunnen elkaar in de weg zitten. Dit werkt ook als het spel traag is.

<a name="files"></a>

## De crashbestanden vinden

In het rapportvenster van Uni: **Crashmap openen**. Zonder Uni: *Settings* van het spel, *Advanced*, *Open User Data Folder*, dan de map `crash_dump`. Opent het spel niet, kijk dan hier:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Neem het nieuwste `.json`-bestand en het `.txt`-bestand van hetzelfde tijdstip. Wil je `stdout.txt`, doe het dan voordat je het spel opnieuw start: het wordt bij elke start overschreven.

**Deze bestanden kunnen de naam van je Windows-account bevatten.** Zoek die op en haal hem weg voordat je ze stuurt, want rapporten zijn openbaar.

## Uni uit een spel verwijderen

1. Open **Uni-instellingen**, het tabblad **Uni verwijderen**, dan **Verwijdering voorbereiden**. Laat het spel lopen tot Uni zegt dat alles klaar is.
2. Sla op, sluit af en zet daarna de Uni-mods uit voor dit spel. Het spel zegt dat er mods ontbreken: dat is normaal.

<a name="report"></a>

## Een probleem melden

1. Open in het spel **Uni-instellingen** en dan onderaan **Een probleem melden**. Deze knop komt met de eerste versie.
2. Zeg wat er misging. Het spel geeft je dan één adres: kopieer het.
3. Open het in je browser. Het formulier verschijnt in het Nederlands en is al ingevuld: klik op **Create**.

**Is het formulier leeg?** Klik in het spel op **Volledig rapport opslaan**, open `uni_report.lua` met Kladblok en plak de tekst in het eerste vak.

**Op een console, of als het spel niet opent:** [open het formulier](https://github.com/fibo3090-code/uni-tf3/issues/new?template=nl.yml) zelf. Voeg een foto van de rapportkaart toe of schrijf "geen" in het eerste vak.

**Deze pagina is openbaar.** Iedereen kan lezen wat je stuurt.

### Wat er in het rapport staat

De spelversie, de taal, de Uni-mods en hun versie, andere gevonden mods, het aantal lijnen en voertuigen, de speeltijd, de instellingen die je hebt gewijzigd en de fouten die Uni heeft opgevangen. Het spel laat je alles zien voordat je het kopieert. Er staat geen naam, geen bedrijf en geen opgeslagen spel in.

---

Gebeurt het ook zonder mods? Dan komt het van het spel: [hulp van Urban Games](https://www.transportfever3.com/support/).

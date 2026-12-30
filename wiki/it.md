[English](https://github.com/fibo3090-code/uni-tf3/wiki/en) · [Français](https://github.com/fibo3090-code/uni-tf3/wiki/fr) · [Deutsch](https://github.com/fibo3090-code/uni-tf3/wiki/de) · [Español](https://github.com/fibo3090-code/uni-tf3/wiki/es) · **Italiano** · [Nederlands](https://github.com/fibo3090-code/uni-tf3/wiki/nl) · [Polski](https://github.com/fibo3090-code/uni-tf3/wiki/pl) · [Português (Brasil)](https://github.com/fibo3090-code/uni-tf3/wiki/pt-br) · [Русский](https://github.com/fibo3090-code/uni-tf3/wiki/ru) · [日本語](https://github.com/fibo3090-code/uni-tf3/wiki/ja) · [한국어](https://github.com/fibo3090-code/uni-tf3/wiki/ko) · [简体中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-cn) · [繁體中文](https://github.com/fibo3090-code/uni-tf3/wiki/zh-tw)

# Uni: aiuto e risoluzione dei problemi

**[Segnala un problema](https://github.com/fibo3090-code/uni-tf3/issues/new?template=it.yml)**

Uni non è ancora uscito: questa guida descrive la prima versione. I nomi in *corsivo* sono quelli del gioco in inglese.

## Il gioco si chiude o si blocca

1. Riavvia il gioco e carica un salvataggio fatto **prima** del problema. Per i salvataggi automatici: *Load Game*, poi l'icona delle impostazioni sulla scheda della tua partita.
2. Se succede di nuovo nello stesso momento, [cerca il mod responsabile](#fault).
3. In entrambi i casi, [invia un rapporto](#report) con i [file dell'arresto](#files). Dopo un arresto, Uni mette un punto sul suo pulsante e ti propone aiuto.

## Il gioco non parte

1. **Controlla i file del gioco.** Steam: clic destro sul gioco, *Properties*, poi l'opzione che verifica i file. Epic: i tre punti accanto al gioco, *Verify*. GOG Galaxy: *Manage Installation*, *Verify / Repair*.
2. **Aggiorna il driver** della scheda grafica.
3. **A gioco chiuso, elimina la cartella `shader_cache`.** È accanto a [`crash_dump`](#files) e il gioco la ricrea. Non eliminare altro lì: i tuoi salvataggi sono nello stesso posto.

## Una partita non si carica

- **Il pulsante *Load Game* è grigio:** probabilmente manca un mod. Clicca sull'icona delle impostazioni della scheda della partita, guarda l'elenco dei mod e iscriviti di nuovo a quello che manca.
- **Il gioco si chiude durante il caricamento:** disattiva tutti i mod per questo caricamento, esci dall'account nel *Mod Hub* e riavvia il gioco. È solo una prova: **non salvare sopra la tua partita**, senza i suoi mod può danneggiarsi.

## Uni non compare

- **Iscriversi non basta:** un mod si attiva per ogni partita. Nuova partita: la scheda *Add Mods*, poi *Activate*. Partita esistente: l'icona delle impostazioni sulla sua scheda, poi l'elenco dei mod.
- **Attiva anche Uni: Core.** Tutti gli altri mod Uni ne hanno bisogno.
- **Il download non riesce (errore 20997):** nel *Mod Hub* clicca sul tuo nome, esci e poi accedi di nuovo.

<a name="fault"></a>

## Trovare il mod responsabile

1. Inizia una **nuova partita** solo con i mod Uni. Se il problema c'è, viene da Uni: invia un rapporto.
2. Se non c'è, riattiva gli altri mod metà alla volta, finché non torna. Il responsabile è nell'ultima metà: dividila ancora.
3. Indica quel mod nel rapporto, anche se non è Uni: due mod possono disturbarsi. Funziona anche quando il gioco è lento.

<a name="files"></a>

## Trovare i file dell'arresto

Nella finestra del rapporto di Uni, **Apri la cartella degli arresti**. Senza Uni: *Settings* del gioco, *Advanced*, *Open User Data Folder*, poi la cartella `crash_dump`. Se il gioco non si apre, cerca qui:

| | |
|---|---|
| Steam, Windows | `C:\Program Files (x86)\Steam\userdata\<number>\3493540\local\crash_dump` |
| Steam, Linux | `~/.local/share/Steam/userdata/<number>/3493540/local/crash_dump` |
| Steam, macOS | `~/Library/Application Support/Steam/userdata/<number>/3493540/local/crash_dump` |
| GOG / Epic, Windows | `%APPDATA%\Transport Fever 3\crash_dump` |
| GOG, Linux | `~/.local/share/Transport Fever 3/crash_dump` |
| GOG / Epic, macOS | `~/Library/Application Support/Transport Fever 3/crash_dump` |

Prendi il file `.json` più recente e il `.txt` della stessa ora. Fallo prima di riavviare il gioco se vuoi `stdout.txt`: viene riscritto a ogni avvio.

**Questi file possono contenere il nome del tuo account Windows.** Cercalo e toglilo prima di inviarli, perché i rapporti sono pubblici.

## Togliere Uni da una partita

1. Apri **Impostazioni di Uni**, la scheda **Rimuovi Uni**, poi **Prepara la rimozione**. Lascia scorrere il gioco finché Uni non dice che tutto è pronto.
2. Salva, esci, poi disattiva i mod Uni per questa partita. Il gioco dirà che mancano dei mod: è normale.

<a name="report"></a>

## Segnala un problema

1. Nel gioco, apri **Impostazioni di Uni**, poi **Segnala un problema** in basso. Questo pulsante arriva con la prima versione.
2. Di' cosa è andato storto. Il gioco ti dà allora un solo indirizzo: copialo.
3. Aprilo nel browser. Il modulo arriva in italiano, già compilato: premi **Create**.

**Il modulo è vuoto?** Nel gioco premi **Salva il rapporto completo**, apri `uni_report.lua` con Blocco note e incolla il testo nella prima casella.

**Su console, o se il gioco non si apre:** [apri il modulo](https://github.com/fibo3090-code/uni-tf3/issues/new?template=it.yml) direttamente. Aggiungi una foto della scheda del rapporto o scrivi "nessuno" nella prima casella.

**Questa pagina è pubblica.** Tutti possono leggere quello che invii.

### Cosa contiene il rapporto

La versione del gioco, la lingua, i mod Uni e la loro versione, gli altri mod rilevati, il numero di linee e veicoli, il tempo di gioco, le impostazioni cambiate e gli errori rilevati da Uni. Il gioco ti mostra tutto prima di copiarlo. Non contiene nome, azienda né partita salvata.

---

Il problema c'è anche senza nessun mod? Allora viene dal gioco: [assistenza di Urban Games](https://www.transportfever3.com/support/).

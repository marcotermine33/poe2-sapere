# Sapere condiviso su Path of Exile 2

Appunti su build, crafting, prezzi e trappole che il Claude di ognuno di noi può leggere.

**Scegli cosa ti serve, copia il testo nel riquadro, incollalo nel tuo Claude e invia.**

- [Sono dal telefono](#1-sono-dal-telefono)
- [Sono dal computer](#2-sono-dal-computer)
- [Voglio mandare quello che so io](#3-voglio-mandare-quello-che-so-io)

## 1. Sono dal telefono

Non installi niente. Il testo va incollato ogni volta che apri una chat nuova. Se Claude non apre i link, accendi la ricerca web dal pulsante **+**.

```text
Aiutami con Path of Exile 2 usando gli appunti di un mio amico. Prima di rispondere apri e leggi questi due:
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/SKILL.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/trappole.md

Poi, quando serve per la mia domanda, leggi anche questi:
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/eviscerate-master-at-arms.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/livellare-duelist.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/gemling.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/crafting.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/mercato-e-oro.md
https://raw.githubusercontent.com/marcotermine33/poe2-sapere/main/plugins/poe2-sapere/skills/poe2/references/sekhemas.md

Parlami in italiano semplice, con passi brevi. Se non riesci ad aprire i link, dimmelo e non inventare. Quando hai letto, scrivi "Appunti letti" e chiedimi cosa mi serve.
```

## 2. Sono dal computer

Si fa una volta sola. Fa tutto Claude, oppure ti guida un clic alla volta.

```text
Voglio aggiungere al mio Claude gli appunti su Path of Exile 2 che un mio amico ha messo su GitHub: https://github.com/marcotermine33/poe2-sapere
È un plugin con soli testi da leggere: si chiama "poe2-sapere", nel marketplace "poe2-amici". Non sono pratico di computer: parlami in italiano semplice.

Se puoi eseguire comandi sul mio computer, installalo tu:
1. Se il comando "claude" non si trova, cerca claude.exe dentro la cartella dell'app Claude, in AppData.
2. Esegui: claude plugin marketplace add marcotermine33/poe2-sapere
3. Esegui: claude plugin install poe2-sapere@poe2-amici
4. Nel mio file .claude/settings.json, dentro extraKnownMarketplaces > poe2-amici, aggiungi "autoUpdate": true senza toccare il resto, così ricevo gli aggiornamenti.
5. Controlla con: claude plugin list. Poi dimmi di aprire una nuova chat.

Se non puoi eseguire comandi, guidami tu: un solo passo per messaggio, e aspetta che ti dica "fatto" o ti mandi una foto.
1. Apro https://claude.ai/customize/plugins dal computer.
2. Clicco Add, poi Add marketplace.
3. Scrivo marcotermine33/poe2-sapere e confermo.
4. Apro poe2-sapere nell'elenco e clicco Add.
5. Se vedo Sync automatically, lo accendo.

Alla fine fammi provare in una nuova chat con: "Che cosa devo controllare prima di comprare una spada per Eviscerate su Path of Exile 2?"
```

## 3. Voglio mandare quello che so io

Incollalo nella chat dove parli di solito del gioco. Serve un account GitHub (gratis). Quello che mandi è pubblico: rileggilo prima. Se non hai GitHub, manda l'elenco a chi ti ha dato questo link.

```text
Voglio condividere con i miei amici quello che sappiamo su Path of Exile 2. Lo mettiamo qui: https://github.com/marcotermine33/poe2-sapere

1. Raccogli tutto quello che abbiamo scoperto sul gioco in questa chat e in quello che ricordi delle altre: build, talenti, gemme, oggetti, crafting, prezzi, boss, errori da non rifare.
2. Scrivi un elenco. Per ogni cosa metti: il fatto in una o due righe, da dove viene (provato in gioco, guida con link, oppure stima), la data e l'argomento.
3. Metti solo cose utili a tutti. Togli nomi veri, email, account, quanti soldi ho e i nomi dei venditori. Non inventare: se non sei sicuro, scrivi "non sicuro".
4. Fammi vedere l'elenco e chiedimi se va bene.
5. Quando dico sì, scrivilo in un unico blocco da copiare e guidami, un passo alla volta, a incollarlo qui: https://github.com/marcotermine33/poe2-sapere/issues/new?template=novita.md

Non sono pratico: parlami in italiano semplice.
```

Le novità vengono controllate, messe nel file giusto e poi arrivano a tutti.

## Per chi è curioso

- Gli appunti sono in `plugins/poe2-sapere/skills/poe2/`. Le regole per sistemarli sono in `MANUTENZIONE.md`.
- Appunti fatti da giocatori, non ufficiali. I prezzi invecchiano in fretta.

# Il gioco ci mette molto ad avviarsi (Windows, scheda NVIDIA)

Visto su UN solo PC: avvio da 19,7 a 2,2 secondi dopo la pulizia.

**Come riconoscerlo:** in `Client.txt` (cartella `logs` del gioco) la riga `[STARTUP] Device in X seconds` supera 15-20 secondi, e in `%LOCALAPPDATA%\NVIDIA\DXCache` ci sono file da molti GB.

**Rimedio:**
1. Chiudere il gioco.
2. Nella cartella DXCache trovare i file enormi usati da PoE2 e rinominarli aggiungendo `.bak`. Su quel PC finivano in `919526d3102.nvph`; su altri il nome può cambiare.
3. Avviare il gioco. La prima volta può ricreare gli shader.
4. Se va tutto bene, cancellare i `.bak`, solo dopo il sì della persona.

La cache si può riempire di nuovo in pochi giorni. Un limite alla "Dimensione cache shader" nel pannello NVIDIA potrebbe aiutare: non verificato.

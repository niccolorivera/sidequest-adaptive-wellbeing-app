# SideQuest

Un'app mobile che propone micro-attività in base all'energia e al tempo libero, senza mettere pressione. Nata come concept, ora anche un prototipo funzionante.

## Contesto

Esercitazione universitaria di interaction e interface design, presentata come progetto individuale. Il concept è stato poi realizzato come prototipo che si apre dal telefono, senza installare nulla. Non è un'app pubblicata sugli store, e il codice è privato.

## Cosa è stato fatto

Il concept: le attività proposte si inseriscono negli spazi liberi della giornata, senza interrompere gli impegni, e tengono conto di energia, tempo disponibile e continuità della routine. Il percorso è progettato in sette schermate: Home, Energia giornaliera, Timeline, Dettaglio missione, Missione attiva, Missione completata, Progressi.

Scelte di progettazione:

- le missioni sono suggerimenti, non obiettivi rigidi;
- l'app spiega perché propone un'attività in quel momento;
- il timer è solo indicativo;
- non ci sono dinamiche competitive.

Il prototipo:

- il tempo libero nasce dagli impegni che si inseriscono o che si importano da un file di calendario;
- l'energia si indica su una barra e le proposte la seguono, tenendo conto di ciò che si è appena fatto;
- una missione si segue passo dopo passo, con un cerchio che guida il respiro quando serve; a fine missione l'energia viene stimata e si può correggere;
- i Progressi contano solo ciò che si è fatto davvero;
- è disponibile in italiano e in inglese;
- i dati restano sul dispositivo; un account facoltativo permette di ritrovarli su più dispositivi.

Il punteggio con cui si ordinano le proposte è descritto nel progetto [Agenda Smart](https://github.com/niccolorivera/agenda-smart-ux-case-study).

Il prototipo ha test automatici.

## Tecnologie e metodi

Figma, UX/UI design, calm technology, low pressure UX. Per il prototipo: React, TypeScript, Vite.

## Limiti

- Non è stata fatta una valutazione con utenti: la prova con alcune persone è preparata, ma non ancora svolta, quindi non ci sono risultati.
- Le attività, le durate e i valori di benessere sono ipotesi di buon senso, non dati di ricerca.
- Integrazione con dispositivi indossabili, monitoraggio del sonno e suggerimenti con machine learning sono possibili sviluppi, non realizzati.

---

Prototipo online: https://sidequest-app-ccz.pages.dev
Scheda del progetto: https://niccolorivera.github.io/progetti/sidequest

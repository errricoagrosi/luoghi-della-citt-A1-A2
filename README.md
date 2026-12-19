# Le parole della città

App interattiva per il corso di alfabetizzazione in italiano L2, livello **A1/A2**.
Argomento: **i luoghi della città**.

Funziona nel browser dello smartphone, senza installare nulla e senza registrazione.
È un unico file (`index.html`), senza server e senza dati personali raccolti.

## Attività

| Attività | Cosa si allena |
|---|---|
| Impara le parole | Lessico, articolo, pronuncia (audio) e frasi "Sono… / Vado…" |
| Che cos'è? | Immagine → parola |
| Ascolta e scegli | Comprensione orale (parola → immagine) |
| Dove vado? | Comprensione di frasi semplici e preposizioni (a, in, al, alla, all') |
| Nella strada | Posizione: a destra, a sinistra, tra (A2) |
| Scrivi la parola | Ortografia: mettere le lettere in ordine |

Il livello **A1** usa 12 luoghi, **A1 + A2** ne usa 20. I risultati (stelle) restano salvati sul telefono di ciascun corsista.

## Pubblicare su GitHub (GitHub Pages)

1. Crea un account su <https://github.com> (se non lo hai).
2. Clicca **New repository**, scegli un nome (es. `parole-della-citta`), lascia **Public**, poi **Create repository**.
3. Clicca **uploading an existing file**, trascina `index.html` e `README.md`, poi **Commit changes**.
4. Vai su **Settings → Pages**. In *Build and deployment* scegli **Deploy from a branch**, branch **main**, cartella **/ (root)**, poi **Save**.
5. Dopo 1–2 minuti l'app è online all'indirizzo:

   `https://TUO-UTENTE.github.io/NOME-REPOSITORY/`

## Creare il QR code

1. Copia l'indirizzo dell'app (punto 5 qui sopra).
2. Usa un generatore di QR gratuito (es. *qr-code-generator.com* oppure *goqr.me*), incolla l'indirizzo e scarica l'immagine **PNG** o **SVG**.
3. Stampa il QR o proiettalo sulla LIM. Prova sempre a scansionarlo con un telefono prima della lezione.

**Suggerimento:** fai una prova con l'indirizzo definitivo. Se cambi il nome del repository, l'indirizzo cambia e il QR va rigenerato.

## Uso in classe

- Il volume e l'audio italiano dipendono dal telefono: controlla che la **sintesi vocale** sia attiva (Android: impostazioni lingua e voce; iPhone: di solito funziona subito).
- Se un telefono non ha l'audio, le attività di lettura e scrittura funzionano comunque.
- Dopo il primo caricamento l'app resta aperta anche con poco segnale; per riaprirla offline, aggiungi la pagina alla schermata Home dal menu del browser.

## Personalizzare i contenuti

Apri `index.html` e modifica l'elenco `P` all'inizio dello script. Ogni luogo ha questi campi:

```js
{a:"la", n:"farmacia", e:"💊", l:1, v:"in farmacia", need:"Ho mal di testa. Compro una medicina."}
```

- `a` articolo, `n` nome, `e` emoji, `l` livello (1 = A1, 2 = A2)
- `v` completa "Vado … / Sono …"
- `need` è la frase dell'attività "Dove vado?"

Puoi aggiungere altri luoghi (es. *il commissariato*, *il negozio di scarpe*) copiando una riga.

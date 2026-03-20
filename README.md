# 📸 Galleria Foto Tour - Sea Tour Gallipoli

Pagina web per i clienti di Sea Tour Gallipoli dove possono visualizzare e scaricare le foto/video del loro tour in barca.

## Come funziona

I clienti possono accedere alla galleria in due modi:

1. **Link diretto** (ricevuto via email/SMS 48 ore dopo il tour) → le foto si aprono automaticamente senza inserire nulla
2. **Accesso manuale** → il cliente inserisce la data del tour e il numero di prenotazione (6 cifre)

## Come installare sul sito

### Opzione 1: File singolo nella root
1. Caricare `index.html` sul server di `www.seatourgallipoli.it` rinominandolo `gallery.html`
2. Il link finale sarà: `https://www.seatourgallipoli.it/gallery.html`

### Opzione 2: Sottocartella dedicata
1. Creare la cartella `gallery/` sul server
2. Caricare `index.html` dentro la cartella `gallery/`
3. Il link finale sarà: `https://www.seatourgallipoli.it/gallery/`

### Dopo il caricamento
Aggiornare l'URL nelle impostazioni di NauticFlow:
- Andare in **Impostazioni → Recensioni → Notifica Galleria Foto**
- Cambiare il campo **"URL base galleria"** con l'URL scelto

Questo URL viene usato per:
- Le email/SMS automatiche inviate ai clienti dopo il tour
- I link forniti dal chatbot Marina quando un cliente chiede le foto

## Requisiti

Nessuno! È una pagina HTML autocontenuta che si connette direttamente a Supabase. Non serve installare nulla sul server, basta caricare il file.

## Personalizzazione

- **Colori e stile**: Il design usa i colori blu di Sea Tour Gallipoli, modificabili nel CSS interno al file
- **Logo**: Cambiare l'URL dell'immagine nel tag `<img>` in cima alla pagina
- **Testi**: Tutti i testi sono in italiano e modificabili direttamente nell'HTML

# ♞ Scacchi 1v1

Gioco di scacchi per **due persone sullo stesso dispositivo**. Apri il link, gioca con il tuo amico passandovi il telefono, senza account e senza avversari automatici.

### ▶ Gioca ora

**https://dekujfan-cpu.github.io/n-45c80444be/**

Nessuna installazione, nessun login, nessuna pubblicità.

![Anteprima della scacchiera](preview.png)

## Funzionalità

- Scacchiera completa con pezzi e mosse legali
- Scacco, scacco matto e stallo
- Arrocco, en passant e promozione con scelta del pezzo
- Evidenziazione dell'ultima mossa e del re sotto scacco
- Interfaccia touch, pensata per il telefono
- Salvataggio automatico della partita sul dispositivo
- Pulsante **Reset** per ricominciare (con conferma)

## Come si gioca

1. Apri il link sul telefono o sul computer.
2. Tocca un pezzo: le mosse legali vengono evidenziate.
3. Tocca la casella di destinazione per muovere.
4. Passa il dispositivo all'altro giocatore.
5. Usa **Reset** per iniziare una nuova partita.

## Privacy e sicurezza

Questo progetto è un sito **completamente statico**, senza backend:

- nessun server da mantenere e nessuna porta aperta;
- nessun account, form, database o raccolta dati;
- nessun cookie, analytics o servizio esterno;
- nessuna richiesta di rete dopo il caricamento: la Content Security Policy blocca le connessioni (`connect-src 'none'`);
- lo stato della partita è salvato solo nel `localStorage` del dispositivo;
- il PC dell'autore non ospita il sito: i file sono serviti da GitHub Pages e il computer può essere spento.

Non esiste alcun collegamento tra il gioco e il PC dell'autore, quindi usare il sito non espone il PC ad attacchi.

## Sviluppo locale

Il sito è un unico file `index.html`: aprilo direttamente nel browser oppure servilo con:

```bash
python3 -m http.server 8000
```

Poi visita `http://localhost:8000`.

## Tecnologia

HTML, CSS e JavaScript vanilla. Nessuna dipendenza, nessun build step, nessuna richiesta esterna. Pubblicato con GitHub Pages.

## Licenza

[MIT](LICENSE) — puoi usare, modificare e condividere liberamente il progetto.

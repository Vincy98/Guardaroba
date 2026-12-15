# 👕 Guardaroba

Guardaroba digitale gratuito, per tutti, da PC e telefono: capi con foto, outfit abbinati e gestione magazzino/reselling per Vinted. Senza account: i dati restano salvati solo sul tuo dispositivo e funziona anche offline (PWA installabile).

**Sito:** https://vincy98.github.io/Guardaroba/

## Cosa fa

- **Capi con fino a 10 foto** etichettate fronte / retro / etichetta / dettaglio, con categoria, marca, taglia, colore, stile, stagione, condizioni e prezzo pagato.
- **Stato di ogni capo:** in guardaroba, in magazzino, in vendita o venduto.
- **Outfit / set abbinati** (cappello, occhiali, maglione, pantaloni, scarpe…): lo stesso capo può stare in più set.
- **Magazzino e reseller:** prezzo pagato vs prezzo annuncio Vinted, margine in € e %, totali investiti/incassati/guadagno e testo annuncio pronto da copiare.
- **Vetrina pubblica:** anteprima con soli capi in vendita e outfit pubblici — prezzi di acquisto e margini non compaiono mai.
- **Backup** esportabile/importabile in JSON.

## ✨ Riconoscimento AI gratuito (con la tua chiave)

L'app può riconoscere capo e brand dalle foto e generare la descrizione per l'annuncio. Su un sito statico come questo serve una **chiave AI gratuita tua**:

1. Vai su [Google AI Studio → API key](https://aistudio.google.com/apikey) e accedi con Google.
2. Tocca **Create API key** e copia la chiave.
3. Nell'app, sezione **Impostazioni AI**, incollala e salva.

La chiave resta **solo sul tuo dispositivo** (localStorage), non è mai nel codice del sito. Le foto vengono inviate a Google (Gemini) solo quando tocchi "Riconosci con AI". Senza chiave l'app funziona lo stesso, compilando i campi a mano. Se marca o taglia non si leggono dall'etichetta, l'app te lo segnala invece di inventarle.

## Privacy e limiti onesti

- Nessun server nostro, nessun account: capi, foto e outfit vivono in IndexedDB nel tuo browser. Se cambi dispositivo o cancelli i dati del browser, usa il backup JSON per spostarli.
- Il riconoscimento AI dipende dalla chiave gratuita Gemini e dai suoi limiti di utilizzo; la qualità varia con le foto (fronte + etichetta leggibile = risultati migliori).
- La "vetrina pubblica" è un'anteprima locale: per mostrarla ad altri fai uno screenshot o condividi il link dell'app; non esiste una pagina pubblica dei tuoi capi perché non c'è un server.

## Tecnologia

Singolo `index.html` con CSS/JS incorporati, `manifest.webmanifest` + service worker per l'uso offline, IndexedDB per i dati. Nessuna dipendenza esterna.

## Doppia manutenzione

Questa è la versione pubblica su GitHub. Esiste anche una versione privata parallela dentro Muse ("Guardaroba e reselling"), usata dall'autore con riconoscimento AI integrato. Le modifiche funzionali vanno applicate a **entrambe** le versioni per tenerle allineate.

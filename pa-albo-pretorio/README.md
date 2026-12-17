# PA – Albo Pretorio on line (plugin WordPress)

**Versione 2.4.0** · Plugin WordPress per le **Pubbliche Amministrazioni** (Comuni, IPAB, enti pubblici) che gestisce l'**Albo Pretorio on line** sulle tabelle di [TablePress](https://wordpress.org/plugins/tablepress/).

## ✨ Funzionalità

- **Calcolo automatico della data di ritiro**: basta inserire la data di pubblicazione, il plugin calcola la fine del periodo (N giorni consecutivi, giorno di inizio compreso)
- **Durata per tipologia di atto**: regole configurabili, ad esempio `conto consuntivo = 30`, con i giorni ordinari per tutti gli altri atti
- **Durata personalizzata per il singolo atto**: scrivi `30` o `45 gg` nella cella del ritiro e al salvataggio diventa la data corrispondente
- **Colonna "Stato"** nel sito pubblico: *In pubblicazione*, *Dal…* (pubblicazione futura), *Pubblicazione conclusa*, *Date da verificare*
- **Atti non più scaricabili** a fine pubblicazione: in tabella resta solo l'oggetto
- **Relata di pubblicazione stampabile** (o salvabile in PDF), solo nell'area riservata:
  - definitiva al termine della pubblicazione
  - con il periodo previsto, durante la pubblicazione
  - intestazione con logo, nome e dati dell'ente, riferimento all'art. 32 della L. 69/2009, firma del responsabile
- **Controllo delle anomalie**: elenco degli atti con date incoerenti (la relata non viene generata finché non vengono corrette)
- **Contatori di visite e download**, senza cookie, IP o dati personali
- **Stampa dell'elenco** dell'Albo con intestazione dedicata
- **Riconoscimento automatico delle colonne** dai titoli (numero, data, pubblicazione, ritiro, oggetto), in qualsiasi ordine
- **Reindirizzamento dei vecchi indirizzi** dell'Albo (301)

## ⚙️ Personalizzazione per ogni ente

Dal menu **Albo Pretorio › Impostazioni** ogni ente configura il plugin per il proprio sito, senza modificare il codice:

| Impostazione | Esempio |
|---|---|
| Tabelle TablePress dell'Albo | `7, 9` |
| Giorni di pubblicazione ordinari | `15` |
| Durata per tipologia di atto | `conto consuntivo = 30` |
| Qualifica del firmatario | `Il Segretario Comunale` |
| Nome del Responsabile della pubblicazione | `Dott.ssa Maria Rossi` |
| Luogo | `Roma` |
| Tipo di atto nella relata | `Deliberazione della Giunta Comunale`, `Determinazione` |
| Dati dell'ente nell'intestazione | indirizzo, C.F., PEC |

Il nome dell'ente nella relata è quello del sito e il logo è quello del tema. Se l'intestazione è vuota, il plugin usa i dati del tema **ItaliaWP3** (Dettagli), se presenti.

**Permessi**
- gli **amministratori** del sito modificano le impostazioni
- **redattori e autori** (chi può modificare gli articoli) vedono le relate e le stampano

## 📦 Requisiti

- WordPress con il plugin **TablePress** attivo
- PHP 7.4 o superiore
- Compatibile con i temi per la PA basati su Bootstrap (ItaliaWP2, ItaliaWP3…), funziona anche con altri temi

## 🔧 Installazione

1. Scarica [`pa-albo-pretorio.zip`](https://github.com/TANO82D/TANO82D/raw/main/pa-albo-pretorio.zip)
2. In WordPress vai su **Plugin › Aggiungi nuovo › Carica plugin**, scegli il file .zip e attivalo
3. Vai su **Albo Pretorio › Impostazioni** e inserisci gli ID delle tabelle e i dati dell'ente

## 📋 Uso

**Struttura della tabella TablePress** (la prima riga contiene i titoli; l'allegato è sempre nell'ultima colonna):

| N° | Data | Pubblicazione | Ritiro | Oggetto | Atto |
|---|---|---|---|---|---|
| 12-2027 | 10/01/2027 | 12/01/2027 | *(vuoto: calcolata)* | Approvazione conto consuntivo 2026 | [PDF] |

**Shortcode** da inserire nella pagina dell'Albo:

```
[albo_pretorio tabella="7" titolo="Albo Pretorio 2027" sottotitolo="Delibere 2027"]
```

**Relate**: menu **Albo Pretorio › Relate di pubblicazione** → pulsante *Stampa relata*.

## 🔄 Aggiornamento dalla versione IPAB

Se sul sito era installata la prima versione (*IPAB – Albo Pretorio*), impostazioni e contatori vengono copiati automaticamente una sola volta. I dati vecchi non vengono cancellati.

---

Autore: Gaetano D'Andrea · Segnalazioni e suggerimenti: apri una [Issue](https://github.com/TANO82D/TANO82D/issues).

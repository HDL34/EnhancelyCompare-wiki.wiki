<h1 align="center"><b>EnhancelyCompare - Manuale utente</b></h1>

**Confronta due immagini con un cursore prima/dopo, ingrandisci fino al singolo pixel e condividi il risultato con un semplice link.**

Applicazione online: <https://enhancelycompare.pages.dev>

- Autore: Harald de Luca

EnhancelyCompare è uno strumento web leggero e intuitivo per confrontare due immagini affiancate. Consente un'analisi visiva precisa grazie allo zoom, offre temi chiaro e scuro e funziona sia su PC sia su smartphone e tablet. L'ho sviluppato con l'aiuto di Google Gemini e poi con Claude Sonnet.

---

## Indice

1. [Primi passi in 1 minuto](#1-primi-passi-in-1-minuto)
2. [Esplorare la schermata](#2-esplorare-la-schermata)
3. [Aggiungere le due immagini](#3-aggiungere-le-due-immagini)
4. [Assegnare un titolo (tradotto automaticamente)](#4-assegnare-un-titolo-tradotto-automatizzato)
5. [Mostrare il confronto](#5-mostrare-il-confronto)
6. [Zoom e spostamento](#6-zoom-e-spostamento)
7. [Il pannello di regolazione dell'immagine PRIMA](#7-il-pannello-di-regolazione-dellimmagine-prima)
8. [Schermo intero](#8-schermo-intero)
9. [Condividere il confronto](#9-condividere-il-confronto)
10. [La cronologia (barra laterale)](#10-la-cronologia-barra-laterale)
11. [Salvare e ripristinare la cronologia](#11-salvare-e-ripristinare-la-cronologia)
12. [Lingua e tema](#12-lingua-e-tema)
13. [Domande frequenti e risoluzione dei problemi](#13-domande-frequenti-e-risoluzione-dei-problemi)
14. [Promemoria dei gesti](#14-promemoria-dei-gesti)

---

# ✨ **Funzionalità**

## 1. Primi passi in 1 minuto

1. Apri l'applicazione nel tuo browser (PC, smartphone o tablet).

<img src="https://github.com/user-attachments/assets/fdde84fc-f3fd-4dc5-8d35-c0bd5f1a1c7a" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/a9b63897-1110-432b-8e88-ad70dedd1141" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/06c7c6da-b51a-4c66-95ea-be08eb85d9c8" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/11d6b013-ac1b-4929-ad66-e8634cc89afa" alt="image" style="max-width: 100%; height: auto;">

2. Fai clic su **Sfoglia (PRIMA)** e scegli la prima immagine, poi su **Sfoglia (DOPO)** per la seconda.
3. Fai clic su **Conferma caricamento**.
4. Trascina il cursore bianco al centro dell'immagine per confrontare.
5. Fai clic su **Copia link di condivisione** per inviare il confronto a qualcuno.

Tutto qui. Il resto di questo manuale illustra ogni funzione nel dettaglio.

> Video: un tutorial mostra come ottenere link diretti dagli host di immagini: <https://www.youtube.com/watch?v=KWQblJgHV18>

[↑ Torna all'indice](#indice)

---

## 2. Esplorare la schermata

| Area | Ruolo |
| --- | --- |
| **Intestazione** (in alto) | Nome dell'applicazione (clic = ritorno alla home), link donazione PayPal, selezione lingua, interruttore tema chiaro/scuro |
| **Barra laterale** (a sinistra, ridotta) | La cronologia dei confronti. Aprila con la freccia al centro del bordo sinistro |
| **Pannello di creazione** (in alto nella pagina) | Titoli, scelta della modalità di importazione, campi PRIMA/DOPO, pulsanti di generazione e condivisione |
| **Area di confronto** (al centro) | Le due immagini, il cursore, i pulsanti di zoom e schermo intero |
| **Piè di pagina** | Link al wiki GitHub, crediti, contatore visite |

> Quando apri un **link condiviso**, viene visualizzato solo il confronto: la barra laterale, il pannello di creazione e il pannello di regolazione sono nascosti.

[↑ Torna all'indice](#indice)

---

## 3. Aggiungere le due immagini

Il menu **Modalità** nel pannello di creazione offre due modi per aggiungere le immagini.

### Modalità 1 - Carica un file (predefinita)

1. Fai clic su **Sfoglia (PRIMA)** o **trascina e rilascia** un file sul pulsante.

<img src="https://github.com/user-attachments/assets/20f49bd7-6884-451d-be7d-46f4f8ecc4cb" alt="image" style="max-width: 100%; height: auto;">

2. Fai lo stesso per **DOPO**.

<img src="https://github.com/user-attachments/assets/9e574f45-f034-4306-a8a4-185bc6f5bdf2" alt="image" style="max-width: 100%; height: auto;">

3. Il nome del file appare in un badge. La **x** rossa annulla la scelta. Se il nome è troppo lungo, viene troncato con «...»: passa sopra il cursore (mouse) o tocca (touchscreen) per leggerlo per intero.

<img src="https://github.com/user-attachments/assets/3303ec3d-eeb1-42fc-8f23-bc72188dd0b33" alt="image" style="max-width: 100%; height: auto;">

4. Fai clic su **Conferma caricamento**. L'immagine viene compressa in WebP e poi inviata sull'host ImgBB. Una barra di avanzamento viene mostrata durante la compressione e durante l'invio sull'host.

Da sapere:

- Formati accettati: JPEG, PNG, WebP, GIF, AVIF.
- Dimensione massima per file: **60 MB**. L'immagine viene compressa prima dell'invio, rendendo un file PNG pesante molto più leggero.
- I due file non sono obbligatori nello stesso momento: puoi inviarne solo uno dei due e mantenere il link esistente dell'altro.
- Se l'anteprima del confronto non viene visualizzata, non serve inviare di nuovo i file. I link sono già creati. Basta passare alla Modalità 2 - Incolla link (URL). Vedrai i link diretti. A quel punto basta fare clic su **Genera vista** per far apparire il confronto.

### Modalità 2 - Incolla link (URL)

Se le tue immagini sono già online, imposta il menu su **Incolla link URL**, poi incolla un link in ciascun campo.

- Usa **link diretti**, cioè che terminano con l'estensione dell'immagine (`.png`, `.jpg`, `.jpeg`, `.webp`...).
- Gli host consigliati sono proposti sotto forma di loghi (Zupimages, Freeimage, Goopics, Imgur, Postimages, ImgBB). Fai clic su un logo per aprire il sito, carica lì la tua immagine, poi copia il link diretto.
- I link **Google Drive** (condivisione pubblica) e le pagine **Imgur** vengono riconosciuti e convertiti automaticamente. Senza un link diretto, il confronto non può essere generato.

Da sapere:

Puoi combinare la Modalità 1 e la Modalità 2. Ad esempio, se hai già un'immagine in formato WebP (rinviarla in WebP può ridurne leggermente la qualità perché è già compressa e ricomprimerla degrada l'immagine come qualsiasi formato con perdita), crea un link dal tuo host e incollalo nel campo link della Modalità 2, poi torna alla Modalità 1 e carica la tua 2ª immagine. Conferma quindi il trasferimento. Vale anche l'inverso, perché ogni caricamento effettuato dalla Modalità 1 genera il link dell'immagine nella Modalità 2.

### Inverti PRIMA e DOPO

Il pulsante con la doppia freccia tra i due campi scambia le due immagini con un clic.

Non serve rifare tutto in caso di ordine errato: il confronto si aggiorna automaticamente.

<img src="https://github.com/user-attachments/assets/fc1f95f5-8497-495d-8049-8bd0327000d4" alt="image" style="max-width: 100%; height: auto;">

<br>

Il confronto è di nuovo nel verso giusto.

<img src="https://github.com/user-attachments/assets/21007649-43cd-48bd-9b8a-ad8e2578772e" alt="image" style="max-width: 100%; height: auto;">

[↑ Torna all'indice](#indice)

---

## 4. Assegnare un titolo (tradotto automaticamente)

Sono presenti cinque campi per il titolo: francese, inglese, tedesco, italiano, spagnolo.

- Scrivi il titolo in **un solo** campo: in meno di un secondo gli altri quattro vengono **tradotti automaticamente** (traduzione DeepL).
- Ogni persona vede il titolo nella **propria** lingua.
- Attenzione: se modifichi un campo in seguito, gli altri quattro vengono **sovrascritti** dalla nuova traduzione, anche se li avevi personalizzati.
- Una parola isolata viene talvolta tradotta male: preferisci una breve frase.
- Senza titolo, viene mostrato un titolo predefinito («Confronto immagini»).

[↑ Torna all'indice](#indice)

---

## 5. Mostrare il confronto

Fai clic su **Genera vista** (oppure **Conferma caricamento** in modalità file). Compare un indicatore di caricamento, poi viene mostrato il confronto e una nuova voce viene aggiunta alla cronologia.

Nell'area di confronto:

- L'etichetta **Prima** è a sinistra, **Dopo** a destra.
- **Trascina il cerchio bianco** (il cursore) verso sinistra o verso destra per rivelare l'una o l'altra immagine.
- Puoi afferrarlo in qualsiasi punto lungo la sua barra verticale, sia con il mouse sia con il tocco.

Buono a sapersi: l'immagine PRIMA viene mostrata **pixel per pixel** (utile per valutare la bassa risoluzione), mentre l'immagine DOPO viene **levigata** per una resa nitida anche con forte zoom.

[↑ Torna all'indice](#indice)

---

## 6. Zoom e spostamento

Lo zoom si applica a **entrambe le immagini contemporaneamente**, per confrontare esattamente la stessa area. Va da 1x a **40x**.

| Azione | PC (mouse) | Smartphone / tablet |
| --- | --- | --- |
| Ingrandire / ridurre | Rotellina oppure pulsanti **+** e **-** | Pizzico a due dita oppure pulsanti **+** e **-** |
| Zoom continuo | Tenere premuto un pulsante **+** o **-** | Tenere premuto un pulsante **+** o **-** |
| Spostarsi | Trascinare con il tasto sinistro | Trascinare con un dito |
| Zoom 10x rapido | Doppio clic su un punto (nuovo doppio clic = ritorno a 1x) | Doppio tocco su un punto (nuovo doppio tocco = ritorno a 1x) |
| Reimpostare tutto | Pulsante **Reimposta vista** (appare quando hai ingrandito o spostato) | idem |

- Un singolo clic su **+** o **-** ingrandisce o riduce del 50%. Se tenuto premuto per più di un quarto di secondo, lo zoom diventa continuo e fluido.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

- Zoom 10x rapido

<img src="https://github.com/user-attachments/assets/1ec45c77-4456-4974-99d4-fed6f0dc08f1"
     alt="image"
     width="100%"
     height="auto">

[↑ Torna all'indice](#indice)

---

## 7. Pannello di regolazione dell'immagine PRIMA:

Quando le due immagini non sono perfettamente sovrapposte (inquadratura o dimensioni leggermente diverse), questo pannello consente di **riallineare l'immagine PRIMA** rispetto all'immagine DOPO.

**Aprire**: fai clic sull'**icona dell'ingranaggio** a destra dell'area di confronto.

<img src="https://github.com/user-attachments/assets/df184395-1279-4acf-bdfb-f436dcae2251" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

<img src="https://github.com/user-attachments/assets/b84d32fd-a0eb-44c8-81bf-eab2abe20dbc" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

Fai clic nuovamente su di essa (o altrove nella pagina) per chiudere.

**A cosa serve?** È la modalità «Agnostica rispetto al formato (Omni-formato o Poli-formato)»: consente di confrontare immagini con **proporzioni diverse**, ad esempio una foto originale e una versione estesa con altro contenuto generato da un'IA, oppure una diversa inquadratura. Quattro cursori regolano l'immagine di sinistra rispetto a quella di destra.

### Le quattro regolazioni

| Regolazione | Effetto | Intervallo |
| --- | --- | --- |
| **Zoom** | Ingrandisce o riduce l'immagine PRIMA | da -100 a +100 |
| **Opacità** | Rende l'immagine PRIMA trasparente (utile per la sovrapposizione) | da 0 a 100 |
| **Orizzontale** | Sposta l'immagine PRIMA a sinistra/destra | da -100 a +100 |
| **Verticale** | Sposta l'immagine PRIMA in alto/basso | da -100 a +100 |

- Sposta il **cursore** di ciascuna regolazione oppure **fai clic sul numero** per digitare un valore preciso. In questo campo, le piccole frecce su/giù regolano al centesimo; tienile premute per uno scorrimento rapido.

<img src="https://github.com/user-attachments/assets/581a8eb8-765b-4f58-bf9b-6417481e3ae9" alt="image" style="max-width: 100%; height: auto;">

- La freccia circolare ↺ a destra di una regolazione la azzera. **Reimposta tutti i valori** azzera tutto.
- **Suggerimento di precisione**: trascina il **bordo sinistro** del pannello per allargarlo. Più lungo è il cursore, più fine è la regolazione. Su smartphone in orientamento verticale, le etichette riappaiono non appena il pannello è abbastanza largo.

<img src="https://github.com/user-attachments/assets/95a2e1e4-a89a-4a82-9095-b51218502747"
     alt="image"
     width="55%"
     height="auto">

- Le regolazioni vengono **salvate automaticamente** nella voce della cronologia e **incluse nel link di condivisione**.
- Le frecce della tastiera consentono una regolazione più precisa.

Puoi impostare i valori da finestre

<img src="https://github.com/user-attachments/assets/24a65bae-edba-4f30-98ee-9f686f541032" alt="image" style="max-width: 100%; height: auto;">

O dal vivo schermo

<img src="https://github.com/user-attachments/assets/8db85952-5ec1-4447-af46-8c83b14cc51c" alt="image" style="max-width: 100%; height: auto;">

A seconda dell'immagine, i valori si aggiorneranno tra schermo intero e finestra a finestra. Logico perché in schermo intero siamo in 16:9 e in finestra è in base al rapporto finale dell'immagine a destra.

Funziona anche su smartphone e tablet con supporto per la rotazione dello schermo (incluso schermo intero).

### Regolazione diretta (con mouse o tocco)

Subito sotto il titolo del pannello si trova un piccolo **blocco** (un interruttore a cursore). Per impostazione predefinita è **bloccato**. Quando lo **sblocchi** (cursore verso sinistra), puoi regolare l'immagine PRIMA direttamente, **solo nella parte a sinistra del cursore**:

<img src="https://github.com/user-attachments/assets/bd7404ab-8667-4aa7-b131-2ced4067cfde" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

| Gesto | Effetto |
| --- | --- |
| Trascinare | Sposta l'immagine PRIMA |
| Rotellina | Ingrandisce/riduce l'immagine PRIMA, centrato sul puntatore |
| Tasto destro tenuto premuto + movimento verticale (PC) | Zoom fine: verso l'alto = ingrandisci, verso il basso = riduci |
| Pizzico a due dita (tocco) | Ingrandisce/riduce e sposta l'immagine PRIMA |

A destra del cursore, lo zoom e lo spostamento restano quelli dell'intero confronto. Il blocco **torna automaticamente su «bloccato»** quando chiudi il pannello, per evitare spostamenti accidentali se dimentichi di ribloccarlo. Passa il cursore sul blocco per leggerne lo stato.

[Test del nuovo pulsante di blocco.webm](https://github.com/user-attachments/assets/c269e403-d343-4a94-876a-4b61c25b8310)

Metodo consigliato: esegui una regolazione grossolana con la regolazione diretta, poi rifinisci con i cursori e i valori digitati.

[↑ Torna all'indice](#indice)

---

## 8. Schermo intero

Il pulsante quadrato in basso a destra dell'area di confronto attiva (e disattiva) la modalità **schermo intero**. Puoi uscire anche con il tasto **Esc**.

<img src="https://github.com/user-attachments/assets/c2f70539-6400-4a7e-864a-57ac4ac5a578" alt="image" style="max-width: 100%; height: auto;">

- Zoom e posizione vengono mantenuti durante la transizione.
- Le impostazioni di regolazione vengono convertite automaticamente per mantenere l'allineamento tra modalità a finestra e schermo intero, anche se le proporzioni dello schermo sono diverse.
- Su smartphone puoi ruotare lo schermo: l'area ingrandita resta ferma.
- Se un pannello di regolazione aperto copre il pulsante, questo si sposta in basso a sinistra.

<img src="https://github.com/user-attachments/assets/b2d2bc9b-d45a-48b1-9837-4362d2255c1f"
     alt="image"
     width="50%"
     height="auto">

[↑ Torna all'indice](#indice)

---

## 9. Condividi il tuo confronto

1. Verifica che i campi PRIMA e DOPO siano compilati (link o file già caricati).
2. Fai clic su **Copia link di condivisione**. Il messaggio «Link copiato!» conferma la copia.
3. Incolla il link in un messaggio, un'e-mail, un social network...

Il link ottenuto è **breve** (nella forma `.../s/abcd1234`) e apre direttamente il confronto. Contiene le tue immagini, i tuoi titoli nelle 5 lingue e le tue impostazioni di regolazione. Le anteprime (Discord, social network...) mostrano la miniatura dell'applicazione.

I destinatari:

- vedono il confronto con cursore, zoom e schermo intero, nella propria lingua;
- non hanno accesso né alla tua cronologia né alle tue impostazioni di creazione.

> Le immagini devono restare online al loro indirizzo: se l'host le elimina, il link non le mostrerà più.

[↑ Torna all'indice](#indice)

---

## 10. La cronologia (barra laterale)

Apri la barra laterale con la freccia sul bordo sinistro. Ogni confronto generato viene salvato lì **automaticamente**, **solo nel tuo browser**.

<img src="https://github.com/user-attachments/assets/6379147a-7253-464e-9528-7d914b2be63b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/1ce3b424-0aa6-4f6d-9afa-70701b289f61" alt="image" style="max-width: 100%; height: auto;">

<br>

### Cosa mostra ogni scheda

Miniatura, titolo (nella tua lingua), data di scatto della foto (se presente nei metadati EXIF), risoluzione, formato e peso di ciascuna immagine, data di creazione (con la dicitura «modificata» se l'hai modificata).

### Azioni

| Azione | Come |
| --- | --- |
| **Aprire** un confronto | Fare clic sulla scheda |
| **Fissare** (resta in cima all'elenco) | Passare il cursore sulla scheda e fare clic sulla puntina |
| **Duplicare** | Icona di copia: crea una copia subito sotto l'originale |
| **Eliminare** | Icona del cestino |
| **Elimina tutto** | Pulsante rosso in alto nella barra (con conferma) |

<img src="https://github.com/user-attachments/assets/6a97e671-1629-4b18-a238-d6717a86979e" alt="image" style="max-width: 100%; height: auto;">

<br>

Quando fai clic sul pulsante di copia, la scheda copiata avrà la dicitura «(copia)» per distinguerla dall'originale.

<img src="https://github.com/user-attachments/assets/fece3525-53b4-4355-bbaa-9587deb41c62" alt="image" style="max-width: 100%; height: auto;">

### Modalità modifica

Aprire una scheda ti inserisce in **modalità modifica**: qualsiasi modifica a titolo, link o impostazione viene salvata direttamente in quella voce. Il pulsante verde **Esci dalla modalità modifica** ti riporta a ciò che avevi prima, senza modificare la voce.

<img src="https://github.com/user-attachments/assets/4850a981-c020-4606-b866-d34d136494d4" alt="image" style="max-width: 100%; height: auto;">

* In questa modalità puoi modificare i titoli, invertire le 2 immagini e modificare i link. Sia dalla Modalità 1 che dalla Modalità 2.

### Selezione multipla e riorganizzazione

- **Pressione prolungata** (circa 2 secondi) su una scheda: attiva la selezione multipla. Compaiono delle caselle di spunta.

<img src="https://github.com/user-attachments/assets/9d992110-7112-4ee5-b8e2-5d74a15e30f8" alt="image" style="max-width: 100%; height: auto;">

- Seleziona poi una o più voci da esportare o eliminare. Esempio:

<img src="https://github.com/user-attachments/assets/f6f1e94b-1021-439b-b361-ac1ab2fe63b8" alt="image" style="max-width: 100%; height: auto;">

- Una piccola barra propone: **seleziona tutto**, **elimina selezione**, **annulla**. Il pulsante **Esporta** esporta quindi solo la selezione.

<img src="https://github.com/user-attachments/assets/ff6967c0-674e-4fa6-9844-87f6e7194fad" alt="image" style="max-width: 100%; height: auto;">

- **Seleziona tutto** spunta tutte le voci con un clic (comodo per deselezionarne poi qualcuna).

<img src="https://github.com/user-attachments/assets/75c5c17c-1ed8-47fd-b2c5-d0f9768776e2" alt="image" style="max-width: 100%; height: auto;">

- Il terzo pulsante esce semplicemente dalla modalità selezione.

<img src="https://github.com/user-attachments/assets/62bdc8a4-ddbf-4f03-9522-3df9ec5da1ed" alt="image" style="max-width: 100%; height: auto;">

### Riorganizzazione delle voci della cronologia

In modalità selezione, **trascina e rilascia** una scheda (o un intero gruppo selezionato) per spostarla nell'elenco. Un bordo tratteggiato mostra dove atterrerà e l'elenco scorre automaticamente vicino ai bordi.

<img src="https://github.com/user-attachments/assets/1938e531-eb74-477c-9d45-1a11c85b5b2d"
     alt="image"
     width="36%"
     height="auto">

[↑ Torna all'indice](#indice)

---

## 11. Salvare e ripristinare la cronologia

La tua cronologia viene salvata **nel tuo browser**. Scompare se svuoti i dati del sito o cambi dispositivo. **Esportala regolarmente.**

- **Esporta**: scarica un file `enhancely-history-AAAA-MM-GG.json` contenente tutta la cronologia.
- **Importa**: seleziona uno o più file `.json` esportati. Le nuove voci vengono aggiunte in coda.
- Se una voce esiste già (stesse immagini PRIMA/DOPO), una finestra propone:
  - **Sostituisci**: l'importazione sovrascrive la voce esistente;
  - **Aggiungi una copia**: mantiene entrambe, la copia viene inserita sotto l'originale;
  - **Annulla** (o la crocetta): interrompe l'intera importazione.
- L'interruttore **«Applica a tutto il lotto»** trasforma i pulsanti in **Sostituisci tutto** / **Annulla tutto** per non ricevere più richieste.

<img src="https://github.com/user-attachments/assets/58915040-a58a-49ec-872e-27e54dfec0c3" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/bc828d14-81f4-434e-9e5d-8c476cc9b227" alt="image" alt="image" style="max-width: 100%; height: auto;">

Suggerimento: l'esportazione/importazione serve anche per trasferire la cronologia da un PC a uno smartphone.

[↑ Torna all'indice](#indice)

---

## 12. Lingua e tema

- **Lingua**: menu a bandiere nell'intestazione (francese, inglese, tedesco, italiano, spagnolo). All'inizio viene scelta la lingua del tuo browser. Scorrere la rotellina del mouse sul pulsante fa scorrere le lingue.

- **Tema**: pulsante **Modalità chiara / Modalità scura** (sole o luna su schermi piccoli). La tua scelta viene memorizzata. Alla prima visita, il tema segue quello del tuo browser o del sistema e la lingua dell'interfaccia segue quella del tuo browser (inglese se non disponibile).

### Altri elementi grafici

  - Contatore visite in fondo alla pagina, a destra dei crediti (non visibile se è attivo un blocco annunci).
  - Link GitHub alla documentazione del comparatore di immagini, a sinistra dei crediti.

[↑ Torna all'indice](#indice)

---

## 13. 🛠️ Domande frequenti e risoluzione dei problemi

- **«Errore: link non valido o immagine pesante»**
Il link non è diretto, l'immagine non esiste più o l'host la blocca. Apri il link in una nuova scheda: devi vedere solo l'immagine, senza pagina intorno.

- **Il caricamento di un file non riesce**
Controlla il formato (JPEG, PNG, WebP, GIF, AVIF) e il peso (massimo 60 MB). Riprova oppure carica tu stesso l'immagine su un host e poi usa la modalità URL.

- **«Troppe richieste, riprova tra qualche minuto»**
Un limite protegge il servizio (circa 150 richieste ogni 10 minuti per connessione). Attendi qualche minuto.

- **La mia cronologia è scomparsa**
La cronologia dipende dal tuo browser (dati del sito cancellati, navigazione privata, altro browser). Importa il tuo ultimo backup `.json`.

- **Le due immagini non si sovrappongono bene**
Usa il pannello di regolazione (sezione 7).

- **Il link condiviso non mostra più le immagini**
Probabilmente l'host le ha eliminate. Caricale di nuovo e genera un nuovo link.

- **Un'immagine molto pesante (oltre 100 milioni di pixel) appare meno nitida sul mio telefono**
Alcuni dispositivi limitano la memoria grafica: l'immagine viene ridotta automaticamente. Su PC e tablet recenti viene mantenuta la piena risoluzione.

- **Le mie immagini sono private?**
Sono ospitate pubblicamente presso l'host (ImgBB) o quello che scegli tu: chiunque abbia il link può vederle. Non inviare immagini riservate. L'applicazione non utilizza cookie.

---

## 📺 Tutorial video

Un video mostra lo strumento passo dopo passo: recuperare **link diretti** dagli host compatibili (Zupimages, Freeimage.host, ImgBB, Postimages, Imgur), modificare i titoli nelle cinque lingue, usare lo schermo intero e generare un link di condivisione:

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutorial Comparatore di immagini" width="100%">

[↑ Torna all'indice](#indice)

---

## 14. Promemoria dei gesti

| Voglio... | PC | Mobile |
| --- | --- | --- |
| Confrontare | Trascinare il cursore bianco | Trascinare il cursore bianco |
| Ingrandire / ridurre | Rotellina o **+** / **-** | Pizzicare o **+** / **-** |
| Zoomare velocemente su un punto | Doppio clic | Doppio tocco |
| Spostarmi (con zoom) | Trascinare | Trascinare |
| Riallineare l'immagine PRIMA | Ingranaggio > sblocca > trascina / rotellina / clic destro | Ingranaggio > sblocca > trascina / pizzica |
| Schermo intero | Pulsante quadrato o **Esc** per uscire | Pulsante quadrato |
| Condividere | **Copia link di condivisione** | idem |
| Selezione multipla | Pressione prolungata su una scheda | Pressione prolungata su una scheda |

[↑ Torna all'indice](#indice)

---

*EnhancelyCompare - Creato da Harald de Luca. Sostieni il progetto: <https://paypal.me/HaraldDL>*
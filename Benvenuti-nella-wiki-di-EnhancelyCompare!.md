<h1 align="center"><b>EnhancelyCompare - Manuale utente</b></h1>

**Confronta due immagini con un cursore prima/dopo, ingrandisci fino al singolo pixel e condividi il risultato con un semplice link.**

Applicazione online: <https://enhancelycompare.pages.dev>

- Video tutorial: <https://www.youtube.com/watch?v=KWQblJgHV18>
- Autore: Harald de Luca

EnhancelyCompare è uno strumento web leggero e intuitivo per confrontare due immagini affiancate. Consente un'analisi visiva precisa grazie allo zoom, offre temi chiaro e scuro e funziona sia su PC sia su smartphone e tablet. L'ho sviluppato con l'aiuto di Google Gemini e poi con Claude Sonnet.

<img src="https://github.com/user-attachments/assets/fdde84fc-f3fd-4dc5-8d35-c0bd5f1a1c7a" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/a9b63897-1110-432b-8e88-ad70dedd1141" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/06c7c6da-b51a-4c66-95ea-be08eb85d9c8" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/11d6b013-ac1b-4929-ad66-e8634cc89afa" alt="image" style="max-width: 100%; height: auto;">

---

## Indice

1. Primi passi in 1 minuto
2. Esplorare la schermata
3. Aggiungere le due immagini
4. Assegnare un titolo (tradotto automaticamente)
5. Mostrare il confronto
6. Zoom e spostamento
7. Il pannello di regolazione dell'immagine PRIMA
8. Schermo intero
9. Condividere il confronto
10. La cronologia (barra laterale)
11. Salvare e ripristinare la cronologia
12. Lingua e tema
13. Domande frequenti e risoluzione dei problemi
14. Promemoria dei gesti

---
## 1. Primi passi in 1 minuto

1. Apri l'applicazione nel tuo browser (PC, smartphone o tablet).
2. Fai clic su **Sfoglia (PRIMA)** e scegli la prima immagine, poi su **Sfoglia (DOPO)** per la seconda.
3. Fai clic su **Conferma caricamento**.
4. Trascina il cursore bianco al centro dell'immagine per confrontare.
5. Fai clic su **Copia link di condivisione** per inviare il confronto a qualcuno.

Tutto qui. Il resto di questo manuale illustra ogni funzione nel dettaglio.

> Video: un tutorial mostra come ottenere link diretti dagli host di immagini: <https://www.youtube.com/watch?v=KWQblJgHV18>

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
### Inverti PRIMA e DOPO

Il pulsante con la doppia freccia tra i due campi scambia le due immagini con un clic.

Non serve rifare tutto in caso di ordine errato: il confronto si aggiorna automaticamente.

<img src="https://github.com/user-attachments/assets/fc1f95f5-8497-495d-8049-8bd0327000d4" alt="image" style="max-width: 100%; height: auto;">

<br>

Il confronto è di nuovo nel verso giusto.

<img src="https://github.com/user-attachments/assets/21007649-43cd-48bd-9b8a-ad8e2578772e" alt="image" style="max-width: 100%; height: auto;">

---

## 4. Assegnare un titolo (tradotto automaticamente)

Sono presenti cinque campi per il titolo: francese, inglese, tedesco, italiano, spagnolo.

- Scrivi il titolo in **un solo** campo: in meno di un secondo gli altri quattro vengono **tradotti automaticamente** (traduzione DeepL).
- Ogni persona vede il titolo nella **propria** lingua.
- Attenzione: se modifichi un campo in seguito, gli altri quattro vengono **sovrascritti** dalla nuova traduzione, anche se li avevi personalizzati.
- Una parola isolata viene talvolta tradotta male: preferisci una breve frase.
- Senza titolo, viene mostrato un titolo predefinito («Confronto immagini»).

---

## 5. Mostrare il confronto

Fai clic su **Genera vista** (oppure **Conferma caricamento** in modalità file). Compare un indicatore di caricamento, poi viene mostrato il confronto e una nuova voce viene aggiunta alla cronologia.

Nell'area di confronto:

- L'etichetta **Prima** è a sinistra, **Dopo** a destra.
- **Trascina il cerchio bianco** (il cursore) verso sinistra o verso destra per rivelare l'una o l'altra immagine.
- Puoi afferrarlo in qualsiasi punto lungo la sua barra verticale, sia con il mouse sia con il tocco.

Buono a sapersi: l'immagine PRIMA viene mostrata **pixel per pixel** (utile per valutare la bassa risoluzione), mentre l'immagine DOPO viene **levigata** per una resa nitida anche con forte zoom.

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

Un singolo clic su **+** o **-** ingrandisce o riduce del 50%. Se tenuto premuto per più di un quarto di secondo, lo zoom diventa continuo e fluido.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

# ✨ **Funzionalità**

### **Confronto multimodale:**
Visualizza due immagini simultaneamente per rilevare le minime differenze.

### **Zoom interattivo e reimpostazione:**

Esplora i dettagli grazie alla funzione di zoom integrata tramite i pulsanti + e -. Un pulsante «Reimposta» appare automaticamente per tornare alla visualizzazione iniziale.
* Puoi utilizzare anche la rotellina del mouse per ingrandire e ridurre.
* Puoi anche fare doppio clic su aree del confronto. Questo ha la funzione di ingrandire a metà sull'area cliccata. Il doppio clic equivale a «Reimposta vista».

<img src="https://github.com/user-attachments/assets/1ec45c77-4456-4974-99d4-fed6f0dc08f1"
     alt="image"
     width="100%"
     height="auto">

* Una pressione prolungata sui pulsanti + e - consente anche di ingrandire e ridurre in modo fluido.

### **Pannello di regolazione dell'immagine PRIMA:**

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

Metodo consigliato: esegui una regolazione grossolana con la regolazione diretta, poi rifinisci con i cursori e i valori digitati.

## Schermo intero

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

---
## Condividi il tuo confronto

1. Verifica che i campi PRIMA e DOPO siano compilati (link o file già caricati).
2. Fai clic su **Copia link di condivisione**. Il messaggio «Link copiato!» conferma la copia.
3. Incolla il link in un messaggio, un'e-mail, un social network...

Il link ottenuto è **breve** (nella forma `.../s/abcd1234`) e apre direttamente il confronto. Contiene le tue immagini, i tuoi titoli nelle 5 lingue e le tue impostazioni di regolazione. Le anteprime (Discord, social network...) mostrano la miniatura dell'applicazione.

I destinatari:

- vedono il confronto con cursore, zoom e schermo intero, nella propria lingua;
- non hanno accesso né alla tua cronologia né alle tue impostazioni di creazione.

> Le immagini devono restare online al loro indirizzo: se l'host le elimina, il link non le mostrerà più.

---
### **Cronologia:**

Cerca e modifica i tuoi confronti utilizzando la cronologia nella barra laterale.

<img src="https://github.com/user-attachments/assets/6379147a-7253-464e-9528-7d914b2be63b" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/1ce3b424-0aa6-4f6d-9afa-70701b289f61" alt="image" style="max-width: 100%; height: auto;">

<br>

È possibile eliminare, copiare o aggiungere ai preferiti ogni singolo confronto, oppure rimuovere tutto tramite il pulsante rosso «Elimina tutto» (l'intero elenco verrà così cancellato). L'intera cronologia può inoltre essere importata ed esportata in formato JSON.

<img src="https://github.com/user-attachments/assets/6a97e671-1629-4b18-a238-d6717a86979e" alt="image" style="max-width: 100%; height: auto;">

<br>

Se si importa la cronologia con voci identiche al file JSON, verrà visualizzata una finestra di dialogo che chiede se si desidera "sostituire", "aggiungere una copia" o semplicemente "annullare". Inoltre, un interruttore (disattivato per impostazione predefinita) consente di passare alla modalità "Sostituisci tutto"/"Annulla tutto", per sostituire in un'unica operazione tutte le voci identiche. È possibile chiudere la finestra popup in qualsiasi momento utilizzando la piccola croce in alto a destra.

<img src="https://github.com/user-attachments/assets/58915040-a58a-49ec-872e-27e54dfec0c3" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/bc828d14-81f4-434e-9e5d-8c476cc9b227" alt="image" style="max-width: 100%; height: auto;">

<br>

Se desideri esportare o eliminare parte della cronologia in uno o due clic, puoi tenere premuto (circa 2 secondi) su una delle voci e queste verranno selezionate tutte.

<img src="https://github.com/user-attachments/assets/9d992110-7112-4ee5-b8e2-5d74a15e30f8" alt="image" style="max-width: 100%; height: auto;">

Potrai quindi selezionare una o più voci che desideri esportare o eliminare. Esempio:

<img src="https://github.com/user-attachments/assets/f6f1e94b-1021-439b-b361-ac1ab2fe63b8" alt="image" style="max-width: 100%; height: auto;">

Naturalmente, è disponibile il pulsante "Seleziona tutto" per selezionare tutte le voci. Questa funzione è ideale se si desidera escludere alcune voci (ad esempio, 2 o 3) da un numero elevato di voci della cronologia.

<img src="https://github.com/user-attachments/assets/75c5c17c-1ed8-47fd-b2c5-d0f9768776e2" alt="image" style="max-width: 100%; height: auto;">

Il terzo pulsante, invece, permette semplicemente di annullare l'operazione uscendo dalla modalità di selezione.

<img src="https://github.com/user-attachments/assets/62bdc8a4-ddbf-4f03-9522-3df9ec5da1ed" alt="image" style="max-width: 100%; height: auto;">

### **Riorganizzazione delle voci della cronologia:**

Sempre in modalità selezione, è possibile spostare le voci della cronologia, sia singolarmente che a gruppi.

<img src="https://github.com/user-attachments/assets/1938e531-eb74-477c-9d45-1a11c85b5b2d"
     alt="image"
     width="36%"
     height="auto">

### **Modalità modifica:**

Quando apri un confronto a partire dagli elementi creati, appare il pulsante "Esci dalla modalità modifica". In questo modo, non è necessario aggiornare la pagina per uscire dal confronto che si sta visualizzando.

<img src="https://github.com/user-attachments/assets/a3a83797-9168-4f93-bf61-6ca9c5fc7265" alt="immagine" style="max-width: 100%; height: auto;">

### **Compatibilità estesa:**
Funziona con i link di Google Drive e con qualsiasi servizio di hosting di immagini esterno, a condizione che siano link diretti: altrimenti il confronto non può essere generato. Funziona perfettamente su dispositivi touch come smartphone e tablet.

### **Interfaccia personalizable:**
* Passa dalla modalità scura a quella chiara in base alle tue preferenze.
* Controllo intelligente del tema in base alle impostazioni predefinite del browser.

### **Multilingue:**
* Supporto integrato per cambiare la lingua in un clic. Cinque lingue disponibili:
    - Francese
    - Inglese
    - Tedesco
    - Italiano
    - Spagnolo
* Controllo intelligente della lingua predefinita in base alla lingua del browser. Se la lingua non è disponibile, il sistema utilizzerà l'inglese.

### **Altri elementi grafici:**
* Contatore di visite in basso a destra (potrebbe non essere visibile con AdBlock attivo).
* Link GitHub alla documentazione a sinistra dei crediti.

# 🚀 **Come usarlo?**

### **Recuperare i link (se la modalità "Incolla link URL" è attiva):**
Copia l'URL delle immagini (Google Drive, Imgur o altro).

### **Configurare la visualizzazione:**
Incolla i link nei campi corrispondenti e aggiungi un titolo di confronto. Verrà tradotto automaticamente nelle altre lingue, nei campi titolo corrispondenti.

### **Usare i pulsanti "Sfoglia" (se la modalità "Carica via ImgBB" è attiva):**
Seleziona il file dalla tua cartella locale per importarlo.
Oppure trascina le tue immagini direttamente (drag and drop).

### **Generare:**
Clicca sul pulsante "Genera visualizzazione" per visualizzare il confronto se sei nella modalità "Incolla link URL", oppure su "Convalida caricamento" se sei nella modalità "Carica via ImgBB".

### **Analizzare:**
Utilizza il mouse su PC o le dita su uno schermo touch per ingrandire aree specifiche, se necessario.

### **Copia del link:**
Clicca su "Copia link di condivisione" per generare un link.


## 📺 Tutorial: Come usare lo strumento di confronto

Impara a integrare le tue immagini e a generare una visualizzazione comparativa in pochi clic. Questo video ti mostra come recuperare **link diretti** da diversi servizi di hosting di immagini compatibili.

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">
<a href="https://www.youtube.com/watch?v=KWQblJgHV18">
<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutorial Comparatore di immagini" width="100%">
</a>
</p>

### 🛠️ Punti chiave affrontati:
* **Hosting di immagini:** Utilizzo di Zupimages, Freeimage.host, ImgBB, PostImage e Imgur.
* **Estrazione di link diretti:** Come recuperare l'URL che termina in `.jpg`, `.png` o `.webp` (indispensabile per la visualizzazione).
* **Personalizzazione:** Modifica dei titoli (FR, EN, IT, ES, DE) e gestione della modalità a schermo intero.
* **Condivisione:** Generazione di un link unico per condividere il tuo confronto. Ho aggiunto l'API di TinyURL per abbreviare il link di condivisione. Quindi si aprirà una nuova finestra, ma puoi cliccare sull'area di anteprima per accedere direttamente al confronto delle immagini.
* **Risoluzione:** Supporto per immagini ad alta risoluzione. Si prega di notare che il caricamento delle immagini potrebbe richiedere un po' più di tempo prima che vengano visualizzate.
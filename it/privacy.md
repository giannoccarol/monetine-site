---
layout: default
title: "Informativa sulla privacy di Monetine"
lang: it
---

# Informativa sulla privacy di Monetine

Ultimo aggiornamento: 9 dicembre 2026

Monetine è un'app Android per tenere i conti di spese, entrate e patrimonio. La sviluppa Lorenzo Giannoccaro ("noi"). Questa pagina spiega quali dati usa l'app, dove finiscono e come controllarli.

## In breve

- I tuoi dati restano sul telefono. Monetine non chiede di creare un account, e movimenti, conti e saldi non ci vengono mai inviati.
- Non ci sono pubblicità, analytics o strumenti di tracciamento nostri. Se scegli Gemini Nano sul telefono, Google ML Kit, che lo fa girare, manda a Google dati tecnici di diagnostica (mai i tuoi testi, le foto o le risposte).
- Se colleghi un provider di intelligenza artificiale, Monetine gli invia il testo che detti o scrivi, le foto che alleghi e un riassunto dei tuoi conti, solo quando usi una funzione AI. Il provider lo scegli tu, con la tua chiave.
- Sui telefoni compatibili puoi usare invece Gemini Nano, un modello che gira sul telefono: quello che detti, scrivi o fotografi non va da nessuna parte per essere elaborato.
- Se segnali una risposta dell'AI, a noi arrivano solo quella risposta, il motivo che scegli e la tua nota.
- Il riconoscimento vocale è quello di sistema di Android.
- Se il backup di Android è attivo, una copia dei dati va nel tuo account Google.

## Cosa resta sul telefono

Tutto quello che inserisci è salvato solo nella memoria dell'app sul tuo telefono:

- movimenti (importo, data, titolo, categoria, negozio, note, conto);
- conti con i loro saldi mensili, categorie, spese ricorrenti, finanziamenti e import fatti;
- impostazioni dell'app (tema, promemoria, provider e modello scelti, indirizzo dell'endpoint personalizzato, somma da tenere da parte);
- le chiavi dei provider AI, cifrate con una chiave del sistema Android (Android Keystore) che non può uscire dal telefono.

Noi non abbiamo accesso a nessuno di questi dati.

## Cosa va al provider AI e quando

Le funzioni AI sono facoltative. Finché non configuri un provider in Impostazioni → "Provider e API key", Monetine non invia niente a nessuno, e con l'interruttore "Usa l'AI" spento non lo fa mai. Puoi sempre inserire e consultare i dati a mano.

Prima che i dati arrivino per la prima volta a un provider, Monetine mostra quale provider, modello e indirizzo li riceveranno e cosa parte, e ti chiede il consenso. Senza consenso non parte niente. Puoi revocarlo dalla pagina del provider nelle impostazioni ("Revoca"); viene richiesto di nuovo se cambi l'indirizzo di un endpoint personalizzato o se cambia quello che l'app invia.

Il provider lo scegli tu tra quelli in elenco (per esempio Anthropic, OpenAI, Google Gemini, Mistral, OpenRouter) oppure indichi un tuo endpoint, come un modello sul tuo computer. Monetine si collega direttamente al provider con la tua chiave: i dati non passano da noi.

**Chat e dettatura.** Quando mandi un messaggio all'assistente, scritto o dettato, Monetine invia:

- il tuo messaggio e quelli precedenti della stessa conversazione, con le proposte dell'assistente;
- un riassunto dei dati, che serve a rispondere: paese del telefono, lingua dell'app, valuta e data di oggi, categorie, conti con banca e ultimo saldo, gli ultimi 40 movimenti (data, importo, titolo, categoria, negozio, conto), i totali per categoria degli ultimi sei mesi, le spese ricorrenti, quanto puoi ancora spendere nel mese, i prezzi degli acquisti ripetuti nell'ultimo anno, i buoni pasto (saldo, valore e scadenza dei buoni, uso al mese e ricarica) e i finanziamenti (nome, banca o finanziaria, importi, tassi, rate).

**Foto.** In chat puoi allegare foto, come scontrini o schermate di un pagamento, fino a quattro per messaggio, dalla fotocamera o dalla galleria. Monetine le invia solo con quel messaggio e non le rimanda nel resto della conversazione. Prima di inviare una foto, l'app:

- la riduce, con il lato lungo al massimo di 1.600 pixel;
- la salva di nuovo in JPEG togliendo tutti i metadati: posizione, data dello scatto, modello del telefono e gli altri dati EXIF.

L'immagine invece parte così com'è: se lo scontrino riporta un nome, un codice fiscale o le ultime cifre della carta, il provider vede anche quelli. Per escluderli, ritaglia o copri la foto prima di allegarla.

Monetine non conserva le foto. Restano nella memoria del telefono finché la conversazione è aperta e spariscono quando confermi, ricominci la conversazione o Android chiude l'app. Una foto scattata con la fotocamera viene cancellata dalla memoria dell'app appena letta. Quello che l'AI legge diventa il movimento proposto: negozio, data, totale e, nella nota, le righe dello scontrino.

La prova del provider in Impostazioni invia solo una frase d'esempio e l'elenco delle categorie predefinite, mai i tuoi dati.

**Analisi in Statistiche.** Solo quando la chiedi, Monetine invia i totali di entrate e uscite di ogni mese, i totali per categoria mese per mese, le spese ricorrenti, i prezzi degli acquisti ripetuti e l'elenco delle categorie.

**Import di un estratto conto.** Se c'è un provider configurato:

- per le righe che le regole dell'app non sanno classificare, invia descrizione (fino a 140 caratteri), controparte (fino a 80), importo, tipo e categoria scritta nel file (fino a 60), per farsi suggerire categoria e titolo;
- se l'app non riconosce le colonne del file, invia le prime 20 righe (ogni cella tagliata a 40 caratteri), per capire com'è fatto.

Prima di inviarli, Monetine nasconde IBAN, numeri di carta e codici fiscali. Nelle righe che la banca mette sopra la tabella nasconde anche i valori accanto alle etichette, come intestatario e numero di conto. Un nome scritto da solo, senza etichetta, potrebbe comunque essere inviato.

**Dati tecnici.** Come ogni collegamento a internet, il provider vede l'indirizzo IP del telefono. Monetine si presenta come "Monetine/versione (Android)". Con OpenRouter invia anche il nome dell'app e l'indirizzo del suo sito, con OpenCode un codice casuale per ogni conversazione.

**Cosa ne fa il provider.** Conservazione, uso e sede dei dati dipendono dalle condizioni del provider che hai scelto, con cui hai un rapporto diretto. Alcuni provider, soprattutto con i piani gratuiti, possono conservare i messaggi o usarli per migliorare i loro modelli. Alcuni hanno sede fuori dall'Unione europea, per esempio negli Stati Uniti o in Cina. Prima di collegarne uno, leggi la sua informativa. Con un modello locale i dati restano sulla tua rete.

**Cifratura.** Monetine invia i dati solo con connessioni cifrate (HTTPS). L'unica eccezione è un endpoint personalizzato nella tua rete locale, come un modello sul tuo computer: per gli indirizzi locali (localhost, 127.x.x.x, 192.168.x.x, 10.x.x.x, 172.16–31.x.x, 169.254.x.x, nomi .local e gli indirizzi IPv6 ::1 e fc00::/7) l'app accetta anche `http://`, che non è cifrato ma resta nella rete locale. Per tutti gli altri indirizzi serve `https://`.

**Contenuti generati dall'AI.** Le risposte e le proposte dell'assistente sono generate da un modello di intelligenza artificiale e possono contenere errori. Nessuna operazione dell'assistente viene salvata senza la tua conferma, salvo che tu disattivi "Conferma prima di salvare"; eliminazioni di conti e movimenti chiedono sempre conferma.

## Gemini Nano sul telefono

Su alcuni telefoni recenti (per esempio Pixel 9 e successivi, Galaxy S25 e successivi e alcuni modelli Xiaomi, OnePlus e OPPO) puoi scegliere come AI "Gemini Nano", nelle impostazioni o nella guida al primo avvio. Gemini Nano è un modello di Google che gira sul telefono, attraverso il servizio AICore di Android. Con lui Monetine registra spese ed entrate, anche dalle foto degli scontrini; domande sui dati, grafici, consigli dell'AI e import con l'AI chiedono un provider con la chiave.

- **Cosa viene elaborato, e dove.** Il testo che detti o scrivi, le foto che alleghi, la data di oggi, la valuta, il paese del telefono e le tue categorie li elabora il modello sul telefono. Non parte niente verso un provider AI o verso di noi, quindi Monetine non chiede il consenso descritto sopra.
- **Il modello.** Lo scarica Android da Google la prima volta, attraverso AICore, e lo tiene aggiornato; Monetine chiede soltanto ad Android di scaricarlo.
- **La diagnostica di Google ML Kit.** Monetine parla con il modello attraverso Google ML Kit, una libreria di Google. ML Kit manda a Google dati di diagnostica e di utilizzo: informazioni sul dispositivo (produttore, modello, versione di Android), sull'app (nome del pacchetto e versione), un identificativo per ogni installazione che non serve a identificare te o il telefono, dati sulle prestazioni come i tempi di risposta, la dimensione delle richieste e delle risposte, le lingue configurate, codici di errore e tipi di evento (per esempio l'avvio e il download del modello). Secondo Google non comprendono il contenuto dei tuoi messaggi, delle foto o delle risposte, viaggiano su connessioni cifrate e non vengono passati a terzi. Google descrive questi dati su https://developers.google.com/ml-kit/android-data-disclosure. Noi non li riceviamo.
- **Quando.** ML Kit non parte quando apri Monetine. Parte quando apri la scelta dell'AI, nella guida al primo avvio ("Collega l'AI") o nelle impostazioni ("Provider e API key"), perché Monetine chiede ad Android se il telefono supporta Gemini Nano, per mostrarlo per primo; e mentre usi Gemini Nano. Quindi può mandare questa diagnostica anche se poi scegli un altro provider. Se inserisci le spese a mano e non apri mai quella scelta, ML Kit non manda niente.

## Segnalare una risposta dell'AI

Se una risposta o un consiglio dell'AI è offensivo, sbagliato o rischioso, puoi segnalarlo senza uscire dall'app: tieni premuta la risposta in chat e scegli "Segnala risposta", oppure tocca "Segnala" nei Consigli dell'AI in Statistiche. Il foglio della segnalazione dice cosa parte, e niente lascia il telefono finché non tocchi "Invia".

Una segnalazione contiene solo:

- il testo segnalato così come lo vedi, fino a 8.000 caratteri. Può contenere cifre dei tuoi dati citate dall'AI, come importi, negozi o nomi dei conti;
- il motivo che scegli: offensiva, sbagliata, consiglio rischioso o altro;
- la tua nota, se la scrivi, fino a 1.000 caratteri.

Non contiene chiavi AI, conti, movimenti, provider, modello né identificativi del telefono. Le segnalazioni arrivano a un piccolo servizio nostro che gira su Cloudflare (Cloudflare, Inc., che lo ospita per noi) e restano lì per 365 giorni, poi si cancellano da sole. Il nostro servizio non salva il tuo indirizzo IP; Cloudflare lo tratta per consegnare la richiesta, secondo la sua informativa. Usiamo le segnalazioni solo per trovare e correggere risposte dell'AI sbagliate o inappropriate. Per far cancellare prima una segnalazione, scrivi a lorenzo.giannoccaro998@gmail.com indicando più o meno quando l'hai inviata e cosa diceva.

## Riconoscimento vocale

Per dettare, Monetine usa il servizio di riconoscimento vocale di sistema di Android, cioè quello impostato sul telefono (di solito quello di Google). Monetine chiede il permesso del microfono, ma non registra né salva l'audio: riceve solo il testo riconosciuto. A seconda del telefono e delle impostazioni, il servizio di sistema può elaborare la voce sul telefono o sui server del suo fornitore, secondo le condizioni di quel fornitore.

## Backup

**Backup automatico di Android.** Monetine permette il backup di Android. Se è attivo sul telefono, Android copia i dati dell'app (il database con movimenti, conti e saldi e le impostazioni) nel tuo account Google su Google Drive, e li porta sul telefono nuovo quando trasferisci i dati. Le chiavi dei provider AI sono escluse. Il backup è gestito da Google secondo le sue condizioni e noi non vi abbiamo accesso. Puoi disattivarlo dalle impostazioni di Android, nella sezione del backup.

**Backup ed export manuali.** In Impostazioni → Importa ed esporta puoi creare un backup completo (un file JSON con tutti i dati, senza le chiavi AI) o un file CSV dei movimenti. Li salvi dove scegli tu. I file non sono cifrati: conservali con cura. Ripristinare un backup sostituisce tutti i dati presenti.

## Widget, notifiche e condivisione

- I widget sulla schermata Home mostrano importi, saldi, titoli e categorie dei movimenti, visibili a chiunque guardi il telefono. Con "Nascondi importi nei widget" (Impostazioni → Promemoria, widget e scorciatoie) gli importi diventano "•••", mentre grafici, percentuali e titoli restano.
- Il promemoria serale è spento finché non lo attivi e non mostra importi.
- "Condividi" nella card dell'inflazione personale apre il menu di condivisione di Android con un testo di percentuali e prezzi. Parte solo se lo tocchi, verso l'app che scegli.

## Permessi

- **Microfono:** per dettare. Lo chiediamo la prima volta che premi il microfono.
- **Fotocamera e foto:** nessun permesso. Le foto si scelgono con il selettore di foto di Android, che dà all'app solo quelle che scegli; per scattarne una, Monetine apre l'app della fotocamera.
- **Notifiche:** solo per il promemoria serale, quando lo attivi.
- **Internet:** solo per collegarsi al provider AI che hai configurato, per inviare le segnalazioni che scegli di mandare e, se usi Gemini Nano, per la diagnostica di Google ML Kit e il download del modello.
- **Stato della rete e AICore:** aggiunti da Google ML Kit, usati solo con Gemini Nano: per sapere se il telefono è in linea e per raggiungere il modello sul telefono.
- **Dispositivi nelle vicinanze** (da Android 17): solo se colleghi Monetine a un server AI della tua rete, come Ollama sul tuo computer. Android lo chiede prima del primo collegamento; non serve ad altro.
- **Avvio del telefono e vibrazione:** per riprogrammare il promemoria dopo un riavvio e per il feedback aptico.

## Quanto restano i dati e come cancellarli

I dati restano sul telefono finché non li cancelli. Puoi eliminare singoli movimenti, conti e finanziamenti, annullare un import, o cancellare tutto disinstallando l'app o con "Cancella dati" nelle impostazioni di Android. Il backup su Google Drive segue le regole del backup di Android. Per i dati già inviati a un provider AI, rivolgiti al provider; per la diagnostica di Google ML Kit vale l'informativa di Google. Le segnalazioni delle risposte dell'AI restano 365 giorni sul nostro servizio, poi si cancellano; puoi chiederci di cancellarne una prima.

## I tuoi diritti

Il Regolamento europeo sulla protezione dei dati (GDPR) ti dà il diritto di accedere ai tuoi dati, correggerli, cancellarli, limitarne il trattamento, opporti e riceverli in un formato leggibile (portabilità). A parte le risposte dell'AI che ci segnali, noi non conserviamo i tuoi dati, quindi la maggior parte di questi diritti la eserciti direttamente nell'app: puoi vedere, modificare, esportare ed eliminare tutto. Per i dati inviati a un provider AI, scrivi al provider; per la diagnostica di Google ML Kit, a Google; per una segnalazione che ci hai mandato, scrivi a noi.

Per qualsiasi domanda su questa informativa scrivi a lorenzo.giannoccaro998@gmail.com. Puoi anche presentare un reclamo al Garante per la protezione dei dati personali (www.garanteprivacy.it).

## Minori

Monetine è pensata per persone maggiorenni.

## Modifiche

Se l'app cambia il modo in cui usa i dati, aggiorneremo questa pagina e la data in cima. Le modifiche importanti saranno segnalate anche nell'app.

## Contatti

Lorenzo Giannoccaro — lorenzo.giannoccaro998@gmail.com

# Progetto Flutter per l'esecuzione locale di Google Gemma

Questo progetto nasce come esercitazione pratica sull'integrazione di modelli di intelligenza artificiale in locale all'interno di un'applicazione Flutter, sfruttando funzioni asincrone e stream di dati per gestire l'interazione con l'IA.

Il modello utilizzato in questo progetto è:

gemma-2b-it-gpu-int4.bin


Attenzione: Per motivi di dimensioni, il file del modello non è incluso in questo repository. Per eseguire l'applicazione, scarica il modello corrispondente e inseriscilo manualmente nella cartella assets/models/

# Note tecniche sull'esecuzione

* ## Target hardware:
A causa delle elevate richieste di calcolo e della necessità di accelerazione hardware (GPU/NPU) per l'inferenza di modelli linguistici, l'applicazione è ottimizzata per l'esecuzione su dispositivi fisici tramite modalità debug.

* ## Limiti dell'emulatore:
L'esecuzione su emulatore Android (via Android Studio) non è supportata in modo affidabile, poiché gli emulatori non offrono il supporto necessario per l'accelerazione hardware richiesta dai modelli di linguaggio locali.

* ## Scelta del modello:
Il progetto utilizza una versione "2B" del modello Gemma. Questa scelta è dettata dall'esigenza di bilanciare le prestazioni con le risorse di memoria limitate tipiche dei dispositivi mobile, evitando il sovraccarico di sistema che versioni più pesanti (con un numero maggiore di parametri) comporterebbero.
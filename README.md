# Budget Famiglia (PWA)

Applicazione Web Progressiva (PWA) responsive per la registrazione delle spese giornaliere, l'analisi per categorie/tag e la gestione delle scadenze ricorrenti, con supporto offline e sincronizzazione cloud opzionale in tempo reale.

🌐 **Demo dal vivo:** [(https://budget-famiglia-pwa.netlify.app/)](https://budget-famiglia-pwa.netlify.app/)

---

## 🎯 Obiettivo del progetto

Trasformare un classico foglio di calcolo per il bilancio familiare in uno strumento rapido, accessibile sia da desktop che da smartphone Android, capace di semplificare l'inserimento quotidiano delle uscite e offrire una visione immediata dei flussi di spesa.

## ✨ Funzionalità principali

* **Interfaccia adattiva (Desktop & Mobile):** barra laterale fissa su PC e navigazione inferiore con pulsante rapido centrale su smartphone.
* **Installabile come app (PWA):** completa di `manifest.json`, icona vettoriale e Service Worker (`sw.js`) per il funzionamento offline.
* **Classificazione a doppia chiave:**
  * Gerarchia `#categoria:sotto-categoria` (es. `#casa:utenze`, `#trasporti:fissi`).
  * Tag di natura mutuamente esclusivi: `#fisso` / `#variabile`, `#essenziale` / `#discrezionale`, `#ricorrente` / `#una-tantum`.
* **Analisi interattiva:** riepilogo KPI in tempo reale e grafici dinamici (Chart.js) per distribuzione delle spese.
* **Scadenzario & Reminder:** gestione delle voci ricorrenti con badge di urgenza, registrazione rapida ("Segna Pagata") ed esportazione **`.ics`** per Google Calendar.
* **Esportazione dati:** download diretto in formato **CSV** compatibile con fogli di calcolo.
* **Sincronizzazione Cloud opzionale (Zero-Cost):** integrazione client-side con **Firebase Firestore** (piano gratuito Spark) per sincronizzare PC e smartphone in tempo reale senza esporre dati sensibili nel codice sorgente.

## 🛠️ Tecnologie utilizzate

* **Frontend:** HTML5, CSS3 (Tailwind CSS via CDN), JavaScript (Vanilla ES6+)
* **Data Visualization:** Chart.js
* **Offline & PWA:** Service Worker API, Web App Manifest, `localStorage`
* **Cloud Sync (opzionale):** Firebase Firestore (SDK compat)
* **Hosting & CI/CD:** GitHub + Netlify (deploy continuo su HTTPS)

## 🔐 Privacy e sicurezza

Nessun dato finanziario reale o chiave API è presente nel repository. La demo pubblica utilizza esclusivamente movimenti fittizi; la configurazione Firebase personale viene inserita dall'utente direttamente nell'interfaccia e salvata localmente nel browser.

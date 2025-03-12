Welcome to the TechDetectorPro wiki!
# Tech Detector Pro - Wiki

Benvenuto nella wiki ufficiale di Tech Detector Pro, l'estensione Chrome che analizza e identifica in tempo reale le tecnologie utilizzate dai siti web!

## Indice
- [Panoramica](#panoramica)
- [Installazione](#installazione)
- [Architettura](#architettura)
- [Algoritmi di rilevamento](#algoritmi-di-rilevamento)
- [Tecnologie rilevabili](#tecnologie-rilevabili)
- [Guida allo sviluppo](#guida-allo-sviluppo)
- [Contribuire al progetto](#contribuire-al-progetto)
- [FAQ](#faq)

## Panoramica

Tech Detector Pro è un'estensione per Google Chrome progettata per aiutare sviluppatori, professionisti IT, esperti di marketing e appassionati di tecnologia a scoprire quali soluzioni tecnologiche vengono utilizzate dai siti web che visitano.

L'estensione opera completamente lato client, senza inviare dati a server esterni, garantendo privacy e velocità di analisi. Una volta installata, è sufficiente un clic sull'icona dell'estensione per ottenere un elenco completo e categorizzato delle tecnologie utilizzate dalla pagina corrente.

## Installazione

### Utenti finali

#### Dal Chrome Web Store
1. Visita la [pagina dell'estensione su Chrome Web Store](#)
2. Clicca su "Aggiungi a Chrome"
3. Conferma l'installazione

#### Installazione manuale
1. Scarica l'ultima versione dalla [pagina Releases](https://github.com/tuoUsername/tech-detector-pro/releases)
2. Estrai il contenuto dell'archivio in una cartella
3. Apri Chrome e vai alla pagina `chrome://extensions/`
4. Abilita la "Modalità sviluppatore" (interruttore nell'angolo in alto a destra)
5. Clicca su "Carica estensione non pacchettizzata"
6. Seleziona la cartella estratta

### Sviluppatori

1. Clona il repository:
   ```bash
   git clone https://github.com/tuoUsername/tech-detector-pro.git
   ```
2. Installa le dipendenze Python:
   ```bash
   pip install Pillow
   ```
3. Genera l'estensione:
   ```bash
   python build_extension.py
   ```
4. Segui i passaggi 3-6 dell'installazione manuale sopra descritta

## Architettura

Tech Detector Pro è strutturato in modo modulare, con una chiara separazione tra l'interfaccia utente e la logica di rilevamento.

### Componenti principali

1. **manifest.json**
   - File di configurazione principale dell'estensione
   - Definisce permessi, icone e comportamento generale

2. **popup.html**
   - Interfaccia utente che appare quando si clicca sull'icona dell'estensione
   - Contiene la struttura HTML e gli stili CSS per la visualizzazione dei risultati

3. **popup.js**
   - Contiene due componenti principali:
     - **Logica dell'interfaccia**: gestisce l'interazione con l'utente e la visualizzazione dei risultati
     - **Motore di rilevamento**: analizza la pagina web per identificare le tecnologie utilizzate

### Diagramma di flusso

```
[Utente clicca sull'icona] → [popup.html viene caricato]
      ↓
[popup.js richiede l'esecuzione dello script di analisi nella tab attiva]
      ↓
[Script di analisi (detectTechnologies) viene eseguito nel contesto della pagina]
      ↓
[Vengono effettuati vari controlli sul DOM, meta tag, script, cookie, ecc.]
      ↓
[I risultati vengono raccolti e restituiti a popup.js]
      ↓
[popup.js elabora e visualizza i risultati categorizzati nell'interfaccia]
```

## Algoritmi di rilevamento

Il cuore di Tech Detector Pro è costituito dai suoi algoritmi di rilevamento, ciascuno specializzato nell'identificazione di specifiche categorie di tecnologie.

### Metodologie di rilevamento

Tech Detector Pro utilizza diverse tecniche per identificare le tecnologie:

1. **Analisi del DOM**
   - Ricerca di elementi, classi, ID e attributi caratteristici
   - Esempio: le classi `.wp-` e l'elemento `#wpadminbar` indicano WordPress

2. **Esame degli script**
   - Controllo dei percorsi degli script (src)
   - Analisi del contenuto degli script
   - Esempio: `<script src="jquery.min.js">` indica jQuery

3. **Verifica delle variabili globali**
   - Controllo della presenza di oggetti JavaScript globali specifici
   - Esempio: `window.React` indica React.js

4. **Analisi dei meta tag**
   - Ricerca di meta tag che rivelano tecnologie, come `<meta name="generator" content="WordPress">`

5. **Controllo dei cookie**
   - Alcuni cookie possono rivelare tecnologie, come `PHPSESSID` per PHP

6. **Analisi dell'HTML**
   - Ricerca di pattern caratteristici nel markup HTML
   - Esempio: `/wp-content/` indica WordPress

### Funzioni di rilevamento

Il file `popup.js` contiene diverse funzioni specializzate:

- `detectWebServer()`: rileva server web come Apache, Nginx, IIS
- `detectCacheTools()`: identifica strumenti di caching come Varnish, Redis
- `detectCDN()`: trova CDN come Cloudflare, Akamai
- `detectCMS()`: riconosce CMS come WordPress, Drupal
- `detectJSFrameworks()`: identifica framework JavaScript come React, Angular
- `detectJSLibraries()`: trova librerie JavaScript come jQuery, Lodash
- `detectProgrammingLanguages()`: riconosce linguaggi di programmazione e relativi framework
- `detectDatabases()`: identifica database come MySQL, MongoDB
- `detectCSSFrameworks()`: trova framework CSS come Bootstrap, Tailwind
- `detectAnalyticsAndMarketing()`: riconosce strumenti di analytics e marketing
- `detectPWAAndSecurity()`: identifica funzionalità PWA e impostazioni di sicurezza
- `detectStaticSiteGenerators()`: trova generatori di siti statici
- `detectPlatforms()`: identifica piattaforme di hosting
- `detectMiscTechnologies()`: trova altre tecnologie non categorizzate

## Tecnologie rilevabili

Tech Detector Pro è in grado di identificare un'ampia gamma di tecnologie, suddivise in categorie. Ecco un elenco dettagliato:

### Web Server
- **Apache**: riconosciuto tramite header, meta tag e pattern HTML
- **Nginx**: identificato tramite header, meta tag e pattern specifici
- **IIS**: rilevato tramite header Microsoft-IIS e pattern specifici
- **LiteSpeed**: riconosciuto tramite header e pattern HTML
- **Apache Tomcat**: identificato tramite contenuto HTML specifico
- **Jetty**: rilevato tramite pattern HTML specifici

### Cache Tool
- **Varnish**: riconosciuto tramite meta tag, cookie e header specifici
- **Redis**: identificato tramite pattern HTML specifici
- **Memcached**: rilevato tramite pattern HTML specifici
- **Cloudflare Cache**: riconosciuto tramite meta tag, cookie e script specifici

### CDN
- **Cloudflare**: identificato tramite script, meta tag e cookie
- **Akamai**: rilevato tramite script, cookie e pattern HTML
- **Fastly**: riconosciuto tramite meta tag, pattern HTML e cookie
- **Amazon CloudFront**: identificato tramite script e pattern HTML
- **jsDelivr**: rilevato tramite link e pattern HTML
- **CDNJS**: riconosciuto tramite script e link specifici
- **StackPath**: identificato tramite script e pattern HTML

### CMS
- **WordPress**: rilevato tramite meta tag, classi, ID e pattern URL
- **Drupal**: identificato tramite meta tag, variabili globali e pattern HTML
- **Joomla**: riconosciuto tramite meta tag, variabili globali e pattern URL
- **Magento**: rilevato tramite meta tag, variabili globali e script
- **Shopify**: identificato tramite variabili globali, link e meta tag
- **Ghost**: riconosciuto tramite meta tag e pattern HTML
- **Contentful**: rilevato tramite meta tag e pattern HTML
- **Strapi**: identificato tramite pattern HTML e meta tag

### E-commerce
- **WooCommerce**: rilevato tramite classi, pattern HTML (solo se WordPress è presente)
- **Magento**: identificato tramite meta tag e variabili globali
- **Shopify**: riconosciuto tramite variabili globali e pattern HTML

### JavaScript Framework
- **React**: rilevato tramite variabili globali, attributi data-react e script
- **Angular**: identificato tramite variabili globali, direttive ng- e script
- **Vue.js**: riconosciuto tramite variabili globali, attributi data-v e script
- **Svelte**: rilevato tramite attributi data-svelte e pattern HTML
- **Next.js**: identificato tramite ID, script e variabili specifiche
- **Gatsby**: riconosciuto tramite variabili globali, ID e meta tag
- **Nuxt.js**: rilevato tramite variabili globali, ID e script
- **Ember.js**: identificato tramite variabili globali e pattern HTML
- **Alpine.js**: riconosciuto tramite attributi x- e script

### JavaScript Library
- **jQuery**: rilevato tramite variabili globali e script
- **Lodash**: identificato tramite variabili globali e script
- **Underscore.js**: riconosciuto tramite variabili globali e script
- **Moment.js**: rilevato tramite variabili globali e script
- **D3.js**: identificato tramite variabili globali e script
- **Three.js**: riconosciuto tramite variabili globali e script
- **Chart.js**: rilevato tramite variabili globali e script
- **Socket.io**: identificato tramite variabili globali e script
- **Axios**: riconosciuto tramite variabili globali e script
- **Redux**: rilevato tramite variabili globali e script
- **core-js**: identificato tramite variabili globali e script
- **Goober**: riconosciuto tramite pattern HTML e script
- **LottieFiles**: rilevato tramite variabili globali, elementi e script

### CSS Framework
- **Bootstrap**: identificato tramite link, classi, elementi e script
- **Tailwind CSS**: rilevato tramite link, classi e pattern HTML
- **Bulma**: riconosciuto tramite link, classi e pattern HTML
- **Foundation**: identificato tramite link, classi e pattern HTML
- **Material Design**: rilevato tramite link, classi e pattern HTML
- **Semantic UI**: riconosciuto tramite link, classi e pattern HTML

### Database
- **MySQL**: rilevato tramite pattern HTML e meta tag
- **PostgreSQL**: identificato tramite pattern HTML e meta tag
- **MongoDB**: riconosciuto tramite pattern HTML e meta tag
- **SQLite**: rilevato tramite pattern HTML e meta tag
- **Oracle Database**: identificato tramite pattern HTML e meta tag
- **Microsoft SQL Server**: riconosciuto tramite pattern HTML e meta tag
- **Redis**: rilevato tramite pattern HTML e meta tag
- **Firebase**: identificato tramite script, pattern HTML e variabili globali

### Linguaggio di programmazione
- **PHP**: rilevato tramite meta tag, pattern HTML e cookie
- **Ruby**: identificato tramite meta tag, pattern HTML e cookie
- **Python**: riconosciuto tramite pattern HTML e cookie
- **Node.js**: rilevato tramite pattern HTML e script

### Framework Web
- **Laravel**: identificato tramite elementi, cookie e pattern HTML
- **Symfony**: riconosciuto tramite elementi, meta tag e pattern HTML
- **CodeIgniter**: rilevato tramite elementi e pattern HTML
- **Ruby on Rails**: identificato tramite meta tag, pattern HTML e cookie
- **Django**: riconosciuto tramite pattern HTML, cookie e meta tag
- **Flask**: rilevato tramite pattern HTML e cookie
- **Express.js**: identificato tramite pattern HTML e cookie

### Security
- **HSTS**: rilevato tramite meta tag e pattern HTML
- **CSP**: identificato tramite meta tag e pattern HTML
- **CORS**: riconosciuto tramite meta tag e pattern HTML

### PWA
- **Progressive Web App**: rilevato tramite manifest, meta tag e service worker

### Static Site Generator
- **Jekyll**: identificato tramite meta tag e pattern HTML
- **Hugo**: riconosciuto tramite meta tag e pattern HTML
- **Gatsby**: rilevato tramite variabili globali, ID e meta tag
- **Next.js**: identificato tramite ID, script e variabili specifiche

### PaaS
- **GitHub Pages**: rilevato tramite meta tag, pattern HTML e hostname
- **Amazon Web Services**: identificato tramite script, pattern HTML e cookie
- **Netlify**: riconosciuto tramite meta tag, pattern HTML e hostname
- **Vercel**: rilevato tramite meta tag, pattern HTML e hostname
- **Heroku**: identificato tramite hostname e pattern HTML
- **Firebase Hosting**: riconosciuto tramite hostname e pattern HTML

### Analytics
- **Google Analytics (Universal)**: rilevato tramite variabili globali, script e pattern UA-
- **Google Analytics 4**: identificato tramite variabili globali, script e pattern G-
- **Adobe Analytics**: riconosciuto tramite variabili globali, script e pattern HTML

### Tag Manager
- **Google Tag Manager**: rilevato tramite variabili globali, script e pattern GTM-

### Marketing
- **Facebook Pixel**: identificato tramite variabili globali e script
- **HubSpot**: riconosciuto tramite variabili globali e script
- **Optimizely**: rilevato tramite variabili globali e script

### Network Pubblicitario
- **Google AdSense**: identificato tramite variabili globali e script
- **Google Publisher Tag**: riconosciuto tramite variabili globali e script
- **DoubleClick Campaign Manager**: rilevato tramite variabili globali e script
- **Amazon Advertising**: identificato tramite script e pattern HTML
- **Prebid**: riconosciuto tramite variabili globali e script
- **Integral Ad Science**: rilevato tramite script e pattern HTML
- **Ad Lightning**: identificato tramite script e pattern HTML

### Font
- **Font Awesome**: rilevato tramite link, elementi e pattern HTML
- **Google Fonts**: identificato tramite link e pattern HTML

### Miscellanea
- **Open Graph**: riconosciuto tramite meta tag e pattern og:
- **ServiceNow**: rilevato tramite pattern HTML e script
- **Webpack**: identificato tramite variabili globali, pattern HTML e script

## Guida allo sviluppo

### Ambiente di sviluppo

Per sviluppare Tech Detector Pro, avrai bisogno di:

1. **Python 3.6+** con la libreria Pillow installata
2. **Google Chrome** per testare l'estensione
3. Un editor di codice (consigliato Visual Studio Code)

### Generazione dell'estensione

Il file `build_extension.py` è responsabile della generazione di tutti i file necessari per l'estensione:

```python
python build_extension.py
```

Questo script:
1. Crea la struttura delle directory necessaria
2. Genera le icone dell'estensione in diverse dimensioni
3. Crea il file manifest.json con la configurazione dell'estensione
4. Genera i file HTML e JavaScript necessari

### Modifica degli algoritmi di rilevamento

Per aggiungere il supporto per una nuova tecnologia:

1. Identifica la categoria appropriata (ad es. JavaScript Framework, CMS, ecc.)
2. Trova la funzione di rilevamento corrispondente in `popup.js` (ad es. `detectJSFrameworks()`)
3. Aggiungi il codice per rilevare la nuova tecnologia, utilizzando tecniche come:
   - Controllo di specifici elementi DOM
   - Verifica della presenza di variabili globali
   - Analisi di pattern nell'HTML
   - Controllo di meta tag o cookie specifici

Esempio di aggiunta di un nuovo framework JavaScript:

```javascript
// Nella funzione detectJSFrameworks()
// SolidJS
if (document.querySelector('[data-solid]') ||
    htmlContent.includes('solid-js') ||
    document.querySelector('script[src*="solid"]')) {
  
  let version = null;
  const solidVersionMatch = htmlContent.match(/solid-js@([\\d.]+)/i);
  if (solidVersionMatch) version = solidVersionMatch[1];
  
  technologies.push({
    name: 'SolidJS',
    version: version,
    type: 'Framework',
    category: 'JavaScript Framework'
  });
}
```

### Personalizzazione dell'interfaccia

Per modificare l'aspetto dell'interfaccia utente:

1. Modifica `popup.html` per cambiare la struttura HTML
2. Aggiorna gli stili CSS all'interno del tag `<style>` in `popup.html`
3. Modifica la parte iniziale di `popup.js` che gestisce la visualizzazione dei risultati

### Debug

Per il debug dell'estensione:

1. Carica l'estensione in Chrome in modalità sviluppatore
2. Fai clic con il tasto destro sull'icona dell'estensione e seleziona "Ispeziona popup"
3. Utilizza la console degli strumenti di sviluppo per visualizzare log e errori
4. Per debuggare lo script di rilevamento, puoi aggiungere `console.log()` nelle funzioni di rilevamento

## Contribuire al progetto

Siamo sempre alla ricerca di contributi per migliorare Tech Detector Pro! Ecco come puoi contribuire:

### Segnalazione di problemi

1. Vai alla pagina [Issues](https://github.com/tuoUsername/tech-detector-pro/issues)
2. Clicca su "New Issue"
3. Descrivi il problema in dettaglio, inclusi:
   - Passaggi per riprodurre il problema
   - Comportamento atteso vs. comportamento effettivo
   - Screenshot (se applicabile)
   - Versione del browser e dell'estensione

### Richieste di funzionalità

1. Vai alla pagina [Issues](https://github.com/tuoUsername/tech-detector-pro/issues)
2. Clicca su "New Issue"
3. Seleziona "Feature request"
4. Descrivi in dettaglio la nuova funzionalità che vorresti vedere implementata

### Invio di pull request

1. Fai un fork del repository
2. Crea un branch per la tua funzionalità o bugfix (`git checkout -b feature/NuovaFunzionalita`)
3. Commit delle tue modifiche (`git commit -m 'Aggiunta nuova funzionalità'`)
4. Push al branch (`git push origin feature/NuovaFunzionalita`)
5. Apri una Pull Request

### Linee guida per il codice

- Mantieni il codice pulito e ben commentato
- Segui le convenzioni di stile esistenti
- Scrivi test per le nuove funzionalità quando possibile
- Aggiorna la documentazione per riflettere le modifiche apportate

## FAQ

### Domande generali

**D: Tech Detector Pro invia i miei dati a server esterni?**  
R: No, l'estensione funziona completamente lato client. Non invia alcun dato al di fuori del tuo browser.

**D: L'estensione rallenta la navigazione?**  
R: No, l'analisi viene eseguita solo quando fai clic sull'icona dell'estensione, non durante la normale navigazione.

**D: Tech Detector Pro funziona su siti con HTTPS?**  
R: Sì, funziona sia su siti HTTP che HTTPS.

**D: Posso utilizzare Tech Detector Pro per scopi professionali?**  
R: Assolutamente! È uno strumento utile per sviluppatori, professionisti SEO, analisti di mercato e chiunque sia interessato alle tecnologie web.

### Risoluzione dei problemi

**D: L'estensione non rileva tutte le tecnologie che so essere presenti su un sito. Perché?**  
R: Alcune tecnologie potrebbero essere nascoste o implementate in modo non standard. Inoltre, i siti potrebbero caricare risorse in modo asincrono. Prova a ricaricare la pagina e a riaprire l'estensione.

**D: Vedo tecnologie duplicate nella lista. È normale?**  
R: Abbiamo implementato un sistema di deduplicazione, ma in alcuni casi specifici potrebbero apparire duplicati. Per favore, segnala questi casi aprendo un issue.

**D: L'estensione mostra un errore quando la apro. Cosa devo fare?**  
R: Prova a:
1. Ricaricare la pagina
2. Disabilitare e riabilitare l'estensione
3. Reinstallare l'estensione
Se il problema persiste, apri un issue su GitHub con i dettagli dell'errore.

### Sviluppo

**D: Come posso aggiungere il supporto per una nuova tecnologia?**  
R: Vedi la sezione "Modifica degli algoritmi di rilevamento" nella Guida allo sviluppo.

**D: Posso creare un'estensione simile per Firefox/Safari/ecc.?**  
R: Sì, il codice è open source e puoi adattarlo per altri browser. Le funzioni di rilevamento dovrebbero funzionare senza modifiche, ma l'interfaccia dell'estensione potrebbe richiedere adattamenti.

**D: Come posso testare i miei algoritmi di rilevamento?**  
R: La strategia migliore è creare pagine di test semplici che implementano solo la tecnologia che stai cercando di rilevare, e poi verificare che il tuo algoritmo la identifichi correttamente.

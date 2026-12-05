# Pulse — contesto del progetto

Time tracker automatico per Windows (lavoro in agenzia, più clienti). Rileva la finestra in primo piano, la associa a un progetto e registra il tempo. Lo usa una sola persona su due PC: il portatile è quello di lavoro, da dove arrivano i dati; il fisso serve allo sviluppo. Versione attuale: **2.0.19** (20/11/2026).

## Stack
- **Tauri 2** (Rust) + **React 19 / TypeScript / Vite 7**. Tre finestre WebView2: widget (`main`), Home (`home`, creata su richiesta) e notifiche (`toast`).
- **SQLite** (`rusqlite`, bundled) con migrazioni in `src-tauri/src/db/migrations` (0001…0008, applicate all'avvio).
- Plugin: updater, store (`settings.json`), dialog, opener, autostart, global-shortcut, single-instance, log.
- Altre librerie: `windows` 0.61 (Win32 + COM), `reqwest`/`rustls` (GitHub), `keyring` (token nel Gestore credenziali), `rust_xlsxwriter`, `jspdf`.
- I dati restano in `%LOCALAPPDATA%\app.pulse.desktop\` (`pulse.db`, `settings.json`, `logs\`), separati dall'installazione, quindi gli aggiornamenti non li toccano.

## Come funziona
- **Rilevamento** (`detector/`): ogni 2 s legge titolo e processo della finestra in primo piano. A questi aggiunge, quando disponibili:
  - il percorso della cartella in Esplora file (IShellWindows);
  - il percorso del documento aperto in Adobe/Office (COM via PowerShell, in sottofondo, con cache);
  - dall'estensione del browser: URL/dominio, PDF e contatto WhatsApp.

  Il testo così composto viene confrontato con nomi e alias dei progetti (`matcher.rs`, a parola intera; il termine più lungo vince e i termini dell'azienda perdono contro gli altri).
- **Cambio progetto:**
  - se il segmento in corso era rilevato in automatico, il cambio avviene da solo dopo circa 6 s;
  - se il progetto l'hai scelto a mano, compare un popup Sì/No solo dopo circa 40 s, e mai per il solo nome dell'azienda o per pagine di consultazione;
  - le finestre non riconosciute lasciano il progetto in corso;
  - i segmenti automatici sotto 60 s vengono assorbiti dal successivo.
- **Inattività e pause:** soglia di inattività configurabile, blocco inattività (Ctrl+Shift+L), pausa pranzo programmata per giorno con ripresa automatica, proposta di ripresa per il lavoro fatto mentre sei in pausa.
- **Home:**
  - Dashboard: un filtro unico, riepilogo con media mensile reale, timeline modificabile, peso dei progetti, storico mensile e giornaliero;
  - Progetti: alias, colori, ordine, spunta "Nel widget";
  - Impostazioni;
  - Esporta in PDF, Excel o CSV;
  - tema chiaro/scuro.
- **Widget:** pillola sempre in primo piano; con Ctrl + passaggio del mouse si espande; il selettore progetti ha la ricerca per nome e alias.
- **Compattazione:** lo storico più vecchio di 90 giorni viene compattato (titoli rimossi, segmenti uniti) senza cambiare i totali. Prima della prima compattazione viene fatto un backup automatico.
- **Sincronizzazione** (`sync/`): ogni PC pubblica un file JSON per giorno con le proprie sessioni nel repository privato **Kep007/pulse-sync** (`devices/<id>/…`) e importa quelle degli altri PC in `remote_entries`. Le letture passano dalla vista `all_entries`. Avviene all'avvio e ogni 15 minuti; il token GitHub è nel Gestore credenziali di Windows.
- **Studio del rilevamento** (`study.rs`): registro locale di ciò che Pulse rileva e di quando lo correggi. Al 31° giorno viene caricato su `pulse-sync/studies/<id>/` e compare un avviso rosso.

## Stato
- **Giro 1** (14/10–17/11, dati del portatile): 164 h registrate, 60 % riconosciute dal titolo; 124 "No" contro 39 "Sì". Da questi dati nasce la 2.0.19.
- **Giro 2** partito con la 2.0.19 (`study_round=2`): scade verso il **21/12/2026**. Quando arriva: scaricare il registro dal repository `pulse-sync` e confrontare il rapporto No/Sì con il giro 1.
- **Scartati per scelta dell'utente:** costi e ore fatturabili; "imparare il file→progetto dalle scelte manuali"; classificatore statistico (rimandato: non serve finché il tempo non riconosciuto è in app come Claude, CapCut e Meta).
- **Aperto:** attività da nomi dei task Asana tramite IA (da discutere); tema scuro del widget; l'estensione non è pubblicata negli store (caricamento manuale).

## Sviluppo e rilascio
- Sviluppo: `npm install`, poi `npm run dev`. Test Rust: `cd src-tauri && cargo test --lib`.
- Una build di release va fatta **solo con `npm run build`**: `cargo build --release` da solo produce un eseguibile che carica il server di sviluppo e resta con le finestre nascoste.
- Rilascio, che aggiorna in automatico tutti i PC:
  1. aggiornare la versione in `package.json`, `src-tauri/tauri.conf.json` e `src-tauri/Cargo.toml`, senza BOM (un BOM in `package.json` rompe Vite);
  2. `git commit`, poi `git push origin main` (repository pubblico **Kep007/Pulse**);
  3. firmare la build: `TAURI_SIGNING_PRIVATE_KEY="$(cat ~/.tauri/pulse-updater.key)" TAURI_SIGNING_PRIVATE_KEY_PASSWORD="" npm run build`;
  4. creare `latest.json` con `version`, `notes`, `pub_date` e `platforms.windows-x86_64` (`signature` = contenuto di `Pulse_X_x64-setup.exe.sig`, `url` = indirizzo dell'installer `.exe` della release);
  5. `gh release create vX -R Kep007/Pulse` con l'installer `.exe` e `.msi`, le rispettive `.sig` e `latest.json`. L'app controlla `releases/latest/download/latest.json` all'avvio.
- Le build di sviluppo non si aggiornano da sole, per evitare un ciclo di riavvii.
- **Chiavi da conservare** (non stanno nel repository):
  - `~/.tauri/pulse-updater.key`: firma degli aggiornamenti;
  - `~/.tauri/pulse-extension.pem`: identità dell'estensione `bbbcjbccdgokheffchfkgdllkneahgnd`, server locale sulla porta 47771.
- Estensione: cartella `extension/`, inclusa nell'installer come risorsa. Una nuova versione si rilascia così: aggiornare `manifest.json` e `update.xml`, poi caricarli sulla release **prerelease** `extension-updates`.
- Prove sull'interfaccia: UI Automation (InvokePattern) per aprire le finestre, oppure il debug remoto di WebView2 (`WEBVIEW2_ADDITIONAL_BROWSER_ARGUMENTS=--remote-debugging-port=9222`) per scorrere, leggere e fotografare le pagine. I clic e la tastiera simulati non arrivano a WebView2.

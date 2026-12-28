## 🔥 JÐWØ®LÐ ØS — Repository Nativo (jdwos-repo)

Repository ufficiale dedicato esclusivamente ai pacchetti core e alle configurazioni ottimizzate per il **JÐWØ®LÐ ØS (Arch Linux secondo Mr_Jack)**. NESSUN bloatware, NESSUNA compilazione ridondante.

### 🛡️ L'alternativa all'AUR è qui.

Benvenuto nel centro di distribuzione ufficiale dei pacchetti nativi del **JÐWØ®LÐ ØS**. 

## 🧠 Filosofia dell'Architettura

A differenza dei gestori tradizionali o della mole incontrollata di AUR, questo progetto NON punta a importare o duplicare l'intero parco software globale. L'intento è opposto: **il controllo selettivo e la sicurezza stagna**. 

## 🧩 Cosa trovi in questo Repository

* **JÐWØ®LÐ ØS System Tray Menù (jdwos-stm):** Un Menù per il Vassoio di Sistema ispirato a PortableApps scritto in PyQt6 (qwidget).
* **FastFetch Custom (jdwos-ff-stm):** Profili Custom per FastFetch (ff-help per visualizzarli).
* **CoreLib (jdwos-corelib):** Funzioni e Motore Grafico TrueColor 24bit per il JÐWØ®LÐ ØS.
* Ed altro ancora...

Niente database pesanti, niente rallentamenti, niente compilazioni infinite e nessun repository di terze parti da aggiungere, nessun helper AUR da installare (la logica è integrata nel core). Tutto ciò che serve come dipendenza viene prelevato direttamente dai repository ufficiali stabili di Arch Linux.

### 🚀 Istruzioni di Installazione/Rimozione e Consultazione

Non è necessario scaricare manualmente i file da questa pagina. Usa il Package Manager Unificato (**[jdwos](https://github.com/JDWorld/jdwos-pm)**):
```bash
# Elenca tutti i Pacchetti disponibili sul cloud con data di aggiornamento
jdwos list-cloud

# Cerca un Pacchetto Core per nome, descrizione o tag (es. inferno, kitty, player)
jdwos search kitty

# Visualizza la scheda tecnica completa, ad esempio:
jdwos info jdwos-ff-stm

# Installa il Pacchetto Core selezionato, ad esempio:
sudo jdwos install jdwos-ff-stm

# Rimozione Chirurgica del Pacchetto Core selezionato, ad esempio:
sudo jdwos remove jdwos-ff-stm
```

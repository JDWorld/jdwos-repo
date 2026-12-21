
## 📦 Repository Nativo **JÐWØ®LÐ ØS**

Questo repository ospita i pacchetti core e le configurazioni ottimizzate per il **JÐWØ®LÐ ØS (Arch Linux Framework)**. NESSUN bloatware, NESSUNA compilazione ridondante.

### L'alternativa all'AUR è qui.

Benvenuto nel centro di distribuzione ufficiale dei pacchetti per **JÐWØ®LÐ ØS**. 

Scarica i pacchetti atomici .jdw ufficiali esenti da AUR e Bloatware ed installali sul tuo Arch Linux (o based Arch Linux) con il **[JDWorld OS Package Manager Universale](https://github.com/JDWorld/jdwos-pm)**

## 🧠 Filosofia dell'Architettura

A differenza dei gestori tradizionali o della mole incontrollata di AUR, questo progetto NON punta a importare o duplicare l'intero parco software globale. L'intento è opposto: **il controllo selettivo e la sicurezza stagna**. 

* **No-Build Architecture:** Vengono estratti, testati e impacchettati esclusivamente i binari e gli script necessari alle macchine certificate (Quad-Core o superiori con GPU Kitty-compliant).
* **Iniezione jdw-package.info:** Ogni pacchetto è mappato nativamente con la tassonomia cromatica dell'Inferno Core, esponendo i metadata per essere interrogati istantaneamente via CLI.

## L'Apocalisse dell'AUR e la reazione della Ragione

Dopo l'attacco della supply chain che ha colpito l'AUR, ho preso l'unica decisione sensata, logica e responsabile: **fare tabula rasa**. Ho piallato ogni PC in rete, cambiato ogni password e ridotto l'architettura all'osso. 

Oggi il mio sistema gira su Arch Linux con:
* **956 pacchetti totali** (0 Bloatware)
* **0 pacchetti AUR** (Vade Retro!)
* **0 Flatpak, Snap o AppImage**

## Il formato nativo .jdw

Invece di piangere sulle ceneri di `makepkg`, con l'aiuto di Google AI ho dato vita a un'architettura di packaging proprietaria e modulare. Ogni estensione del mio menù in **[PyQt6](https://jdworld.github.io/jdworldos/jdw_pkg/jdwos-stm)** o per il progetto **JÐWØ®LÐ ØS**, viene compressa in un file `.jdw` che include:
1. `install.sh` - Gestione lineare dell'installazione
2. `remove.sh` - Rimozione atomica senza residui
3. `jdw-package.info` - La scheda tecnica in stile Arch Web

Niente database pesanti, niente rallentamenti, niente compilazioni infinite e nessun repository di terze parti da aggiungere (la logica è integrata nel core). Tutto ciò che serve come dipendenza viene prelevato direttamente dai repository ufficiali stabili di Arch Linux.

### 🛠️ Istruzioni di Installazione/Rimozione rapida

Grazie al nuovo **[JDWorld OS Package Manager Universale](https://github.com/JDWorld/jdwos-pm)**, puoi installare questo pacchetti direttamente dal cloud senza scaricare nulla a mano. Apri il terminale e digita:

```bash
sudo jdwos install nome-pacchetto
```

Scarica e installa (vecchio metodo), dopo aver scaricato il pacchetto .jdw che piu vi interessa, nel terminale scrivere:

```bash
sudo jdwos install nome-pacchetto.jdw
```

Per la rimozione chirurgica:
```bash
sudo jdwos remove nome-pacchetto
```

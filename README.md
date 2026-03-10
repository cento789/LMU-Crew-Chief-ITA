# 🏁 LMU Crew Chief - Ingegnere di Pista in Italiano

Un ingegnere di pista virtuale per **Le Mans Ultimate** che ti parla in italiano, simile a CrewChief v4.

## Funzionalità

- **🎙️ Voce italiana** - Sintesi vocale in italiano tramite Windows SAPI
- **⏱️ Tempi giro** - Report automatico dei tempi giro, settori e miglior giro
- **⛽ Carburante** - Calcolo consumo per giro, autonomia residua, avviso carburante basso
- **🏎️ Gomme** - Monitoraggio temperature e usura gomme
- **📊 Posizione** - Avvisi sorpassi, cambi posizione, gap davanti/dietro
- **🚩 Bandiere** - Avvisi bandiera gialla, blu, verde
- **🔧 Pit stop** - Segnalazione ingresso/uscita pit lane
- **👀 Spotter** - Avviso macchine affiancate (sinistra/destra)
- **📢 Sessione** - Info metà gara, ultimi giri, fine sessione

## Requisiti

- **Windows 10/11**
- **Le Mans Ultimate** installato e in esecuzione
- **Node.js 18+** (per lo sviluppo)
- **Plugin Shared Memory** per LMU (vedi sotto)

### Installazione voce italiana

Per le migliori prestazioni vocali, installa la voce italiana in Windows:
1. Vai in **Impostazioni > Ora e lingua > Lingua e area**
2. Aggiungi **Italiano (Italia)** se non presente
3. Vai in **Impostazioni > Ora e lingua > Voce**
4. Scarica la voce vocale italiana

### Plugin Shared Memory per LMU

Le Mans Ultimate deve esporre i dati di telemetria tramite shared memory. Questo di solito è già incluso nel gioco, ma se serve:

1. Assicurati che LMU sia aggiornato all'ultima versione
2. Verifica che nella cartella `Bin64/Plugins/` del gioco ci sia un file `.dll` per la shared memory
3. Il plugin rFactor 2 Shared Memory Map è compatibile con LMU

## Installazione

```bash
# Clona o scarica il progetto
cd racingAI

# Installa dipendenze
npm install

# Avvia l'applicazione
npm start
```

## Creazione .exe

```bash
# Build dell'eseguibile portabile
npm run build
```

L'eseguibile sarà in `dist/`.

## Utilizzo

1. **Avvia Le Mans Ultimate** e entra in una sessione (prove, qualifica o gara)
2. **Avvia LMU Crew Chief** cliccando "Avvia Ingegnere"
3. L'app si connetterà automaticamente alla shared memory di LMU
4. L'ingegnere inizierà a parlare durante la sessione!

### Controlli

| Pulsante | Funzione |
|----------|----------|
| ▶ Avvia Ingegnere | Connette a LMU e inizia il monitoraggio |
| ⏹ Ferma | Disconnette e ferma l'analisi |
| 🔊 Test Voce | Verifica che la sintesi vocale funzioni |
| ⛽ Report Carburante | Richiedi manualmente il report carburante |

### Messaggi vocali dell'ingegnere

L'ingegnere parla automaticamente in queste situazioni:

- **Completamento giro**: tempo giro e confronto con il migliore
- **Cambio posizione**: "Ottimo sorpasso! Sei in P3" / "Posizione persa"
- **Carburante**: report ogni 5 giri + avviso quando restano meno di 3 giri
- **Gomme**: avviso surriscaldamento e usura elevata
- **Bandiere**: gialla (con settore), blu, verde
- **Spotter**: "Macchina a destra!" / "Macchina a sinistra!"
- **Pit stop**: ingresso, sosta, uscita
- **Fine sessione**: ultimi 5 minuti, ultimo minuto, ultimi giri

## Architettura

```
src/
├── main.js              # Processo principale Electron
├── sharedMemory.js      # Lettore shared memory Windows (koffi FFI)
├── telemetryStructs.js  # Strutture dati rFactor 2 / LMU
├── crewChief.js         # Logica ingegnere di pista
├── voiceEngine.js       # Motore sintesi vocale italiano (SAPI)
└── ui/
    ├── index.html       # Dashboard
    ├── style.css        # Stile racing dark theme
    └── renderer.js      # Logica UI / aggiornamento dati
```

## Tecnologie

- **Electron** - Framework desktop cross-platform
- **koffi** - FFI per accesso alla shared memory Windows
- **Windows SAPI** - Sintesi vocale offline in italiano
- **rFactor 2 Shared Memory** - API telemetria LMU

## Note

- L'app legge i dati a 2Hz (2 volte al secondo) per un buon bilanciamento tra reattività e prestazioni
- I messaggi vocali hanno un sistema di priorità (critico > alto > normale > basso)
- I messaggi identici non vengono ripetuti entro 10 secondi
- La coda vocale è limitata a 5 messaggi per evitare accumulo

## Licenza

MIT

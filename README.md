# 📅 Probatio

**Probatio** è un calendario condiviso delle verifiche scolastiche. Gli studenti di una classe vedono quando ci sono verifiche, di che materia e di che tipo sono, e dopo la verifica possono lasciare un voto di feedback anonimo per calcolare la media della classe. Un assistente AI integrato risponde alle domande sul calendario (es. *"quando è la prossima verifica di arte?"*).

È un'app **single-file** (un solo `index.html`, senza build) pensata per essere ospitata su un hosting statico come GitHub Pages, Netlify o Vercel.

## ✨ Funzionalità

- **Calendario mensile** con indicatori colorati per tipo di verifica
- **Più classi**: selettore in alto, la classe scelta viene ricordata sul dispositivo
- **Tipi di verifica**: Scritto, Orale, Pratico, Altro (ognuno con il suo colore)
- **Verifiche con o senza voto**
- **Dettaglio giornata**: materia, tipo, descrizione/argomenti
- **Feedback sul voto**: disponibile dalle **13:00** del giorno della verifica, un solo voto per dispositivo, con media della classe in tempo reale
- **Modalità amministratore** (protetta da password): crea classi, aggiunge, modifica ed elimina verifiche
- **Probatio.AI**: chat che risponde in italiano usando solo le verifiche registrate per la classe
- Interfaccia responsive, ottima anche da smartphone

## 🧱 Stack

| Componente | Tecnologia |
|---|---|
| Frontend | HTML + CSS + JavaScript vanilla |
| Database | [Appwrite](https://appwrite.io) Cloud (SDK `appwrite@19.0.0` via jsDelivr) |
| AI | Groq (modello `openai/gpt-oss-20b`) tramite gateway Cloudflare Worker |
| Hosting | Qualsiasi hosting statico |

## 🗄️ Struttura del database (Appwrite)

Database con tre collezioni:

| Collezione | Campi principali |
|---|---|
| `classi` | `nome` |
| `verifiche` | `classeId`, `data` (AAAA-MM-GG), `tipo`, `materia`, `descrizione`, `conVoto` (booleano) |
| `voti` | `verificaId`, `voto` |

Gli ID dei documenti in `voti` sono generati con un hash deterministico (`verificaId` + ID del dispositivo), così ogni dispositivo può votare **una sola volta** per verifica.

I permessi delle collezioni vanno impostati in modo che i ruoli `Any` possano leggere e creare documenti dove serve (lettura su tutte, creazione su `voti`).

## ⚙️ Configurazione

Tutta la configurazione sta all'inizio dello script in `index.html`:

```js
window.APPWRITE_CONFIG = {
  endpoint: "https://fra.cloud.appwrite.io/v1",
  projectId: "<TUO_PROJECT_ID>",
  databaseId: "<TUO_DATABASE_ID>",
  collections: { classi: "classi", verifiche: "verifiche", voti: "voti" },
  adminPassword: "<PASSWORD_ADMIN>"
};

window.GROQ_CONFIG = {
  endpoint: "https://<tuo-gateway>.workers.dev/groq/openai/v1/chat/completions",
  model: "openai/gpt-oss-20b"
};
```

### Passaggi

1. Crea un progetto su Appwrite e aggiungi la piattaforma Web con il dominio dove ospiterai il sito.
2. Crea il database e le tre collezioni (`classi`, `verifiche`, `voti`) con i campi sopra.
3. Inserisci `projectId`, `databaseId` e una `adminPassword` nel file.
4. Configura il gateway Cloudflare Worker che inoltra le richieste a Groq tenendo la chiave API **fuori** dal sito (vedi repo `api-gateway`).
5. Pubblica `index.html` sul tuo hosting statico.

## 🚀 Avvio in locale

Non serve nessuna build. Basta servire la cartella con un server statico:

```bash
python3 -m http.server 8080
```

Poi apri `http://localhost:8080`. Ricorda di aggiungere `localhost` tra le piattaforme Web autorizzate in Appwrite.

## 👤 Uso

**Studenti**: scelgono la classe, sfogliano il calendario, cliccano un giorno per vedere le verifiche e, dopo le 13:00, lasciano il loro voto. Possono chiedere informazioni a Probatio.AI.

**Admin**: effettuano l'accesso dal pulsante in alto a destra con la password, poi possono creare classi e usare i pulsanti ➕ ✏️ 🗑️ per gestire le verifiche.

## 🔐 Note di sicurezza

- La password admin è controllata **lato client** ed è visibile nel sorgente: va bene per uso informale tra compagni, ma non protegge davvero i dati. Per una protezione reale servono permessi Appwrite per utente/team o una funzione server-side.
- La chiave Groq **non** è nel sito: passa dal gateway Cloudflare.
- Il voto è limitato a uno per dispositivo (tramite `localStorage`), quindi può essere aggirato cancellando i dati del browser.

## 📁 Struttura del progetto

```
.
├── index.html   # tutta l'app (HTML, CSS, JS)
└── README.md
```

## 📄 Licenza

Progetto personale di [Pietro352](https://github.com/Pietro352). Aggiungi qui la licenza che preferisci (es. MIT).

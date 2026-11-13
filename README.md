# 🔎 Lostly

**Lostly** è un'applicazione web per segnalare, cercare e ritrovare gli oggetti smarriti in scuole, aziende, palestre e altri luoghi.

Hai perso qualcosa? Hai trovato qualcosa? Lo scrivi su Lostly, e il sistema aiuta chi ha perso e chi ha trovato a incontrarsi.

---

## 💡 Perché esiste Lostly

Quando perdiamo un oggetto, di solito non sappiamo dove cercarlo. Chiediamo nei gruppi WhatsApp, alle persone che erano con noi, agli uffici. Chi trova un oggetto, invece, non ha un modo semplice per far sapere al proprietario che l'ha trovato.

Lostly mette tutte le segnalazioni **in un unico posto**. Così è più facile ritrovare gli oggetti e restituirli.

## 👥 A chi serve

- Studenti, insegnanti e personale scolastico
- Lavoratori e dipendenti
- Clienti delle palestre
- Chi frequenta luoghi pubblici o privati dove è facile perdere o trovare qualcosa

## ✨ Cosa si può fare

| Funzione | Cosa significa |
|---|---|
| **Registrazione e accesso** | Ogni persona ha il suo account |
| **Segnalare un oggetto smarrito** | Descrizione, categoria, luogo, data e foto |
| **Segnalare un oggetto ritrovato** | Stessi dati, per far sapere che qualcuno l'ha trovato |
| **Cercare** | Si cerca tra gli oggetti smarriti e ritrovati |
| **Vedere i dettagli** | Si apre la scheda completa di un oggetto |
| **Segnalare una possibile corrispondenza** | "Credo che questo oggetto ritrovato sia il mio" |
| **Ricevere notifiche** | Il sistema avvisa quando c'è una possibile corrispondenza |
| **Contattare l'altro utente** | Ci si mette d'accordo per la restituzione |
| **Aggiornare lo stato** | Per esempio da "smarrito" a "restituito" |
| **Gestire le proprie segnalazioni** | Si possono modificare o controllare quelle già inserite |
| **Area amministratore** | L'amministratore gestisce utenti e segnalazioni |

## 🧑‍💻 Chi usa Lostly

- **Utente**: si registra, pubblica segnalazioni, cerca oggetti, segnala corrispondenze e contatta gli altri utenti.
- **Amministratore**: può fare tutto quello che fa un utente e in più gestisce utenti e segnalazioni.

## 🛠️ Tecnologie usate

- **C#** e **ASP.NET Core MVC** per la parte server
- **HTML**, **CSS** e **JavaScript** per le pagine
- **MySQL** per il database
- **GitHub** per il codice

## 🚀 Come far partire il progetto

1. **Scarica il progetto**
  
   git clone <INDIRIZZO-DEL-REPOSITORY>
   cd Lostly
 
2. **Installa i programmi che servono**
   - .NET SDK (la versione usata dal progetto)
   - MySQL Server
3. **Crea il database** in MySQL e importa lo script del database `<NOME-FILE-SQL>`.
4. **Imposta la connessione** al database nel file `appsettings.json`:
  
   "ConnectionStrings": {
     "DefaultConnection": "server=localhost;database=<NOME-DB>;user=<UTENTE>;password=<PASSWORD>"
   }

5. **Avvia l'applicazione**
  
   dotnet run

6. **Apri il browser** all'indirizzo che compare nel terminale (di solito `https://localhost:xxxx`).

## 📐 Documentazione

Nel progetto trovate anche i diagrammi UML (casi d'uso e classi), scritti in LaTeX con `tikz-uml`.

## 🔁 Come funziona, in breve

1. Marco perde le cuffie in palestra e le segnala come **smarrite**.
2. Giulia le trova e le segnala come **ritrovate**.
3. Una delle due persone vede la possibile **corrispondenza** e la segnala.
4. Il sistema manda una **notifica** all'altra persona.
5. Si **contattano** per la restituzione.
6. Lo stato dell'oggetto passa a **restituito**. ✅

## 🆚 Cosa c'era prima

Prima di Lostly si usavano i gruppi WhatsApp e le bacheche fisiche. Esistono anche altri servizi, come iLost, Foundrop e Lost and Found Software. Lostly punta a essere semplice e pensato per ambienti come scuole, aziende e palestre.

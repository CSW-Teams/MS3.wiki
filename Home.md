# Glossario

### Assegnazione Turno
Un'Assegnazione Turno è un'associazione tra un Turno e degli insiemi di utenti allocati e di riserva.

Se la mansione del turno prevede la reperibilità, le riserve sono considerate come reperibili.

### Medici
Un medico è un membro del personale di un Ospedale, e dunque un Utente di MS3. Pu`appartenere a uno solo dei seguenti ruoli:

Strutturato: Medico assunto con una sua specializzazione fissa nel tempo
Specializzando: Studente di medicina con una sua rotazione che cambia periodicamente. La rotazione può assumere gli stessi valori di una specializzazione.
Alcuni turni possono richiedere un determinato numero di medici per ogni ruolo, discriminando in base alle specializzazioni/rotazioni.

### Attori
Utente: L’utente interessato all’assegnazione dei turni lavorativi.
Configuratore: si occupa della valorizzazione di tutti i parametri del sistema, della registrazione degli utenti e servizi, della definizione dei turni;
Pianificatore: Utente che si occupa della generazione della pianificazione. Setterà data inizio e fine della prossima pianificazione. Colui che ora si occupa di gestire i fogli excel. Colui che può modificare manualmente l’inserimento di un turno.

### Vincoli
Un vincolo è una condizione imposta su qualche parametro di una pianificazione o assegnazione turno il cui mancato rispetto può rendere tale pianificazione malformata o impedire l'assegnazione turno.

Vincolo Stringente: La sua frattura in un qualsiasi momento, contesto o maniera rende la pianificazione su cui è applicato illegale.
Vincolo non Stringente: Come i vincoli Stringenti, con la differenza che se è stato richiesto di forzare la generazione della pianificazione / l'assegnazione del turno allora la sua frattura non rende la pianificazione illegale / non impedisce l'assegnazione del turno.

### Servizio
Un servizio è un ambito di prestazione sanitaria che il reparto o l'ospedale offre ai pazienti.

Insieme alla mansione, definisce cosa deve fare un utente allocato in un turno.

Esempio: Oncologia, Pediatria, Chirurgia Pediatrica, ...

### Desiderata
Detta anche preferenza.
Sono i giorni in cui un medico non vorrebbe lavorare, ma se costretto lavora.

 - Quando esprimere i desiderate : entro il 10 del mese precedente
 - Limite desiderate 7 giorni al mese (con al massimo 2 week end di desiderata al mese che pesano di più)
 - Desiderata può essere : tutta la giornata (no guardia pomeridiana, no guardia notturna), no guardia giorno , no guardia notte (raffinare le possibilità di scelta)
 - Una vacanza desiderata ha un peso: es compleanno e week end
 - Ferie : non più di due settimane consecutive (30 giorni di ferie per tutti all'anno escluse le domeniche)

### Mansioni
Una Mansione è svolta all'interno di un turno da un utente allocato a fini dell'erogazione di un servizio da parte del reparto/ospedale.

Mansione dei turni:

- Mansione reparto : cura delle persone in degenza
- Mansione ambulatorio : prestazione mediche
- Mansione guardie : una presenza che sorveglia e assiste in caso di immediata necessità o emergenza.
- Mansione sala operatoria: presenza in sala operatoria, può durare anche oltre gli orari definiti da un turno

Esempio:
Reparto : ONCOLOGIA-PEDIATRICA

Il configuratore in base al servizio definisce le mansioni svolgibili durante l'erogazione di quel servizio.

Alcune Mansioni prevedono l'attivazione della reperibilità. Un utente reperibile per un'assegnazione turno non deve recarsi in ospedale per svolgere il turno, tuttavia può essere chiamato a farlo in caso un utente allocato manchi al suo dovere, dunque deve trovarsi nei pressi dell'ospedale per rispondere alla reperibilità entro un intervallo di tempo massimo consentito. Al momento, solo la Guardia È nota come mansione che prevede la reperibilità.





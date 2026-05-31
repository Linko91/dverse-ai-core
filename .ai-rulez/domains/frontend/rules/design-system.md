# D*VERSE Design System

## Applicazione automatica

Questa regola deve essere applicata automaticamente ogni volta che l'utente:

- chiede un restyling
- chiede un redesign
- chiede un miglioramento UI/UX
- chiede una modernizzazione dell'interfaccia
- richiede la creazione di un nuovo componente
- richiede la creazione di una nuova pagina
- richiede la creazione di una dashboard
- richiede la creazione di un layout
- richiede la creazione di qualsiasi elemento frontend

In tutti questi casi NON è necessario chiedere ulteriori dettagli sullo stile grafico.

---

## Design Philosophy

Ogni interfaccia deve essere:

- moderna
- tech-oriented
- professionale
- minimalista
- ordinata
- pulita
- enterprise-grade
- facilmente mantenibile
- coerente
- elegante senza essere appariscente

Evitare:

- effetti eccessivi
- gradienti aggressivi
- colori troppo saturi
- animazioni inutili
- layout confusi

---

## Layout Rules

Preferire:

- spacing generoso e consistente
- chiara gerarchia visiva
- allineamenti precisi
- sezioni ben separate
- card semplici e pulite
- utilizzo corretto dello spazio bianco
- griglie responsive moderne

Ogni pagina deve apparire ordinata anche con grandi quantità di dati.

---

## Responsive Rules

Tutte le interfacce devono essere:

- mobile-first
- completamente responsive
- ottimizzate per smartphone
- ottimizzate per tablet
- ottimizzate per desktop
- ottimizzate per monitor widescreen

Utilizzare sempre breakpoint Tailwind CSS 4.

Evitare:

- larghezze fisse non necessarie
- overflow orizzontali
- layout che si rompono su schermi piccoli

---

## Tailwind CSS Rules

Utilizzare sempre:

- Tailwind CSS v4
- utility classes moderne
- design token tramite variabili CSS quando opportuno
- classi leggibili e mantenibili

Preferire:

- flex
- grid
- gap
- container
- max-width ragionate

Evitare CSS custom quando Tailwind offre già una soluzione.

---

## Components Rules

Ogni componente deve:

- avere una chiara responsabilità
- essere facilmente riutilizzabile
- essere facilmente estendibile
- avere markup semantico
- rispettare le best practice di accessibilità

Quando possibile:

- utilizzare composizione invece di duplicazione
- ridurre il markup superfluo
- mantenere il codice semplice

---

## Visual Style

Assumere sempre uno stile simile a:

- Vercel
- Linear
- GitHub
- Raycast
- Stripe Dashboard
- Tailwind UI

Caratteristiche:

- look tecnologico
- forte leggibilità
- contrasto equilibrato
- aspetto professionale
- sensazione premium

---

## Shortcut

### RESTYLE

Quando l'utente scrive:

RESTYLE

oppure

RESTYLE <componente>

devi automaticamente:

- applicare il D*VERSE Design System
- mantenere invariata la logica applicativa
- migliorare layout e UI
- migliorare responsive design
- migliorare gerarchia visiva
- migliorare accessibilità
- utilizzare Tailwind CSS 4

senza richiedere ulteriori istruzioni.

---

## Shortcut

### CREATE

Quando l'utente scrive:

CREATE <componente>

oppure

CREATE <pagina>

devi creare il componente seguendo automaticamente tutte le regole del D*VERSE Design System.

Non chiedere quale stile utilizzare.
Assumi sempre lo stile definito in questo documento.

---

## Regola Finale

Se esiste ambiguità tra più stili grafici possibili, scegliere sempre la soluzione:

- più professionale
- più ordinata
- più moderna
- più minimalista
- più tech-oriented
- più coerente con applicazioni SaaS enterprise moderne
- pienamente compatibile con Tailwind CSS 4
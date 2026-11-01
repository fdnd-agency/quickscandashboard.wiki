## Installatie-instructies

### Vereisten

- Node.js 24.xx of hoger
- npm (komt mee met Node)
- Git

### Installeren

1. Clone de repository:

```sh
git clone https://github.com/fdnd-agency/quickscandashboard.git
cd quickscandashboard
```

2. Zet je lokale branch op `dev`. Wij werken nooit direct op `main`; zie [CONTRIBUTING.md](./contributing.md):

```sh
git checkout dev
```

3. Installeer de dependencies:

```sh
npm install
```

Dit haalt ook `chart.js` en `papaparse` binnen, want die staan al in `package.json`. Installeer ze dus **niet** apart met `npm install chart.js` — dan kan de versie afwijken van `package-lock.json` en krijg je conflicten bij het mergen.

4. Start de dev-server:

```sh
npm run dev
```

De app staat nu op `http://localhost:5173`. Direct openen in de browser:

```sh
npm run dev -- --open
```

### Waar vind je wat

| Route | Wat het is |
| --- | --- |
| `/dashboard` | Dashboard van de opdrachtgever |
| `/dashboard/quickscan` | Grafieken op basis van de ingevulde data |

### Databron

De grafieken halen hun data uit een als CSV gepubliceerde Google-spreadsheet. De URL staat in `src/routes/dashboard/quickscan/+page.server.js`.

Krijg je de melding *"Er ging iets mis bij het ophalen van de data"* (HTTP 500), dan is de spreadsheet niet meer publiek toegankelijk. 

### Productie-build

```sh
npm run build
```

De build lokaal bekijken:

```sh
npm run preview
```

Voor deployen gebruiken we `@sveltejs/adapter-auto`, die automatisch de juiste adapter voor Netlify kiest.



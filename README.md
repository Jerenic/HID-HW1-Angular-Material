# ActiveTogether

Eine moderne Angular-Anwendung für Kursanmeldungen und Verwaltung von Sportkursen.

This project was generated using [Angular CLI](https://github.com/angular/angular-cli) version 20.2.0.

## Features

- Angular Material: Vollständige Integration von Material Design Komponenten
- Form-Validierung: Umfassende Validierung mit Fehleranzeigen
- CSS Grid Layout: Responsive Tabellen mit Desktop/Mobile-Optimierung
- User-Registrierung: Sign-Up mit Newsletter-Anmeldung
- Kursverwaltung: Anmeldung zu verschiedenen Sportkursen

## Technologien

- Angular 20
- Angular Material
- TypeScript
- SCSS
- CSS Grid
- json-server (Backend)

## Development server

To start a local development server, run:

```bash
npm start
```

Or use the Angular CLI directly:

```bash
ng serve
```

Once the server is running, open your browser and navigate to `http://localhost:4200/`. The application will automatically reload whenever you modify any of the source files.

**Important:** You also need to start the backend server:

```bash
npm run server
```

This starts the json-server on port 5000.

## Installation

```bash
# Dependencies installieren
npm install
```

## Building

To build the project run:

```bash
ng build
```

Or:

```bash
npm run build
```

This will compile your project and store the build artifacts in the `dist/` directory. By default, the production build optimizes your application for performance and speed.

## Code scaffolding

Angular CLI includes powerful code scaffolding tools. To generate a new component, run:

```bash
ng generate component component-name
```

For a complete list of available schematics (such as `components`, `directives`, or `pipes`), run:

```bash
ng generate --help
```

## Running unit tests

To execute unit tests with the [Karma](https://karma-runner.github.io) test runner, use the following command:

```bash
ng test
```

Or:

```bash
npm test
```

## Additional Resources

For more information on using the Angular CLI, including detailed command references, visit the [Angular CLI Overview and Command Reference](https://angular.dev/tools/cli) page.

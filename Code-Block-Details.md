# Details

## Code Block
Het code-block webcomponent is een interactieve code-editor die gebruik maakt van de Monaco Editor. Hiermee kan code worden geschreven met syntax highlighting, code-uitvoeringsmogelijkheden en een optionele sandbox-modus voor het selecteren van verschillende programmeertalen. 

Informatie over de installatie van het component is te vinden op de [Getting Started](./Getting-Started#code-block) pagina.

## Attributen

`language`

Geeft de programmeertaal voor syntax highlighting op (bijv. "javascript", "python"). [Meer informatie over languages.](https://github.com/Windesheim-HBO-ICT/Deeltaken/wiki/Language-Definition)

`sandbox`

Schakelt de sandbox-modus in, zodat gebruikers verschillende talen voor het codeblok kunnen selecteren.

`read-only`

Maakt het code-block alleen-lezen, waardoor het bewerken en uitvoeren van code wordt uitgeschakeld.


```html
<!-- voorbeeld van toegepaste attribute opties -->
<code-block language="javascript" sandbox read-only>console.log("Hello, world!");</code-block>
```

## Toasters
![image](https://github.com/Windesheim-HBO-ICT/Deeltaken/assets/42808385/46ff54d1-3c24-4963-bed2-119509401471)
![image](https://github.com/Windesheim-HBO-ICT/Deeltaken/assets/42808385/2c25c1ce-3312-4a77-85f2-2a73e30d3f5d)

Het `code-block` component kan verschillende toaster foutmeldingen weergeven. Hieronder volgt een lijst van mogelijke foutmeldingen.

<hr>

`Code-Block is unable to connect with the Code-Runner server. Please refer to our documentation for more information.`

#### Mogelijke Oorzaken:
- Netwerkproblemen.
- Server onbereikbaar.
- Verkeerde URL.

`Code-Block could not send your code to the Code-Runner server. Please refer to our documentation for more information.`

#### Mogelijke Oorzaken:
- Netwerkproblemen.
- Server onbereikbaar.
- CORS-probleem.
- Timeout.
- Onverwachte serverfout.

## Methodes
Het code-block bevat een aantal interne methods die samen het component vormen. Hieronder een korte uitleg per methode.

### `constructor()`
Initialiseert het `CodeBlock` element en defined de url's voor de Monaco Editor imports.

### `connectedCallback()`
Wordt aangeroepen wanneer het element aan het document wordt toegevoegd. Start de initialisatie van de component.

### `init()`
Voert de initialisatie van de component uit door eigenschappen in te stellen, de component te renderen, Monaco Editor bronnen te laden en de code runner te initialiseren.

### `initProperties()`
Initialiseert eigenschappen zoals `sandbox`, `disabled` en `language`. Verwerkt de innerHTML van het component om HTML-entities om te zetten in gewone tekst, dit wordt gebruikt om `code` als input mee te geven in de `innerHTML` van het `element`.

### `activateSandbox()`
Activeert de sandbox-modus, wat de mogelijkheid biedt om een programmeertaal te selecteren via een dropdown-menu.

### `createLanguageDropdown()`
Maakt en vult een dropdown-menu met beschikbare programmeertalen door een API-aanroep te doen naar een server.

### `render()`
Rendert de HTML-structuur en styling van de component in de shadow DOM.

### `createRunButton(absolute)`
Maakt de HTML voor een "Run" knop, die wordt gebruikt om de code in de editor uit te voeren.

### `initializeCodeRunner()`
Initialiseert de code runner door event listeners toe te voegen aan de "Run" en "Clear" knoppen en de code naar een server te sturen voor uitvoering.

### `setResults(result)`
Stelt de uitvoer van de code runner in en toont het resultaat in de UI.

### `loadMonacoResources()`
Laadt de vereiste bronnen voor de Monaco Editor in de juiste volgorde om ervoor te zorgen dat de editor correct functioneert.

### `initializeMonacoEditor()`
Initialiseert de Monaco Editor met de juiste instellingen en eigenschappen zoals taal, thema en read-only status.

### `showToaster(message, type)`
Toont een toaster melding in de UI met een specifiek bericht en type ('danger', 'warning', 'success' of 'info')

### `createToasterDismissButton()`
Maakt de HTML voor een knop om de toaster melding te sluiten.

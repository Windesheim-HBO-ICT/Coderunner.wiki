De Code Runner leest het bestand `language.json` bij het opstarten, dit bestand bevat alle taal definities. Elke definitie is een taal die gebruikt kan worden door de Code Runner.
## JSON structure

Een language definition bevat de volgende parameters:

```json
{
	// De naam van de taal
        "language": "string",
	// De afkorting van de taal
        "shorthand": "string",
	// De naam van de LXU Docker image
	"image": "string",
	// OPTIONEEL - Zet deze boolean op true als de image niet van een container registry komt
	"local": boolean
},
```

## Overschrijven

Het is mogelijk om de `language.json` te overschrijven bij het starten van de Code Runner Docker container. Dit kan worden gedaan door het volgende commando te gebruiken om de Code Runner te starten (In plaats van het standaard commando):

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock -v ABSOLUUT_PAD_NAAR_ LANGUAGES_JSON:/languages.json --rm -p 8080:8080 ghcr.io/windesheim-hbo-ct/coderunner
```

Er is hier een tweede *volume* toegevoegd namelijk het *languages.json* bestand. Het deel voor de *:* is de absolute locatie op het host systeem van het *languages.json* bestand. Dus vervang `ABSOLUUT_PAD_NAAR_LANGUAGES_JSON` met het absolute pad naar het languages.json bestand dat je wilt gebruiken.
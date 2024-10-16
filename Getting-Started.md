# Gebruik

## Code Runner

Om de Code Runner in te schakelen is enkel het volgende commando nodig:

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock -p 8080:8080 --rm -d ghcr.io/windesheim-hbo-ict/Coderunner
```

<details>
<summary><h3>Uitleg docker run commando</h3></summary>

Het docker run commando zorgt ervoor dat de Code Runner kan functioneren zoals de bedoeling is. Echter zijn een paar dingen van belang bij dit commando:


| Parameter                                      | Uitleg                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `Docker run`                                   | Duidt op het willen starten van een docker container.                                                                                                                                                                                                                                                                                                                                                                    |
| `-v /var/run/docker.sock:/var/run/docker.sock` | Het *-v* parameter zorgt ervoor dat het bestand dat voor de *:* wordt geplaatst op de locatie die achter de *:* staat. Dit *docker.sock* bestand zorgt voor de communicatie met de Docker engine. Door dit bestand te verbinden met de Code Runner container kan de Code Runner de host Docker engine aansturen. Dit wordt gebruikt om nieuwe containers op te halen en op te starten (Zie: `Language Execution Units`). |
| `-p 8080:8080`                                 | Het parameter *-p* legt een verbinding tussen een port van de host en een port van de container. Hier wordt dus port 8080 van de host gekoppeld met 8080 van de container. Omdat de API van de Code Runner op 8080 draait zorgt dit ervoor dat deze van buiten de container aan te spreken is op `localhost:8080`.                                                                                                        |
| `--rm`                                         | Het parameter *--rm* zorgt ervoor dat de Docker container verwijderd wordt als deze klaar is met draaien. Na het draaien van de Code Runner hoeft de container niet meer te bestaan dus zal deze automatisch worden verwijderd.                                                                                                                                                                                          |
| `-d`                                           | Het parameter *-d* zorgt ervoor dat de container *detached* wordt gestart. Dit betekend dat de container in de achtergrond draait en dus zal blijven draaien ook als de huidige terminal sessie stopt.                                                                                                                                                                                                                   |
| `ghcr.io/windesheim-hbo-ict/coderunner`        | Dit is de naam van de image die gedraaid moet worden. De Code Runner bevindt zich op de [Github Container Registry](https://ghcr.io/windesheim-hbo-ict/Coderunner) dus zal deze van daar worden gedownload om vervolgens gestart te worden.                                                                                                                                                                              |

</details>

## Code Block
![image](https://github.com/Windesheim-HBO-ICT/Coderunner/assets/42808385/66ff002f-f786-43c0-950e-0667c1303449)

Het `code-block` webcomponent is een interactieve code-editor die gebruik maakt van de Monaco Editor. Hiermee kan code worden geschreven met syntax highlighting, code-uitvoeringsmogelijkheden en een optionele sandbox-modus voor het selecteren van verschillende programmeertalen.

Wanneer de `code-block` code wordt uitgevoerd, wordt het gestuurd naar de lokale instantie van de `Code Runner`; die de code vervolgens uitvoerd. Meer informatie over het component is te vinden op de [Code Block Details](./Code-Block-Details) pagina.

### Installatie
Om de `code-block` webcomponent te gebruiken voeg je de volgende code toe aan je project:

```html
<script src="https://cdn.jsdelivr.net/gh/windesheim-hbo-ict/Coderunner@latest/CodeBlock/codeBlock.js"></script>
<code-block sandbox language="javascript">console.log("Hello, world!");</code-block>
```

De Monaco Editor dependencies worden automatisch geïmporteerd.

# Development

## Code Runner

### GO API

Om de GO API te activeren is het volgende commando nodig:

```bash
cd ./CodeRunner
go run .
```

### Docker

Om de docker container zelf te bouwen en uit te voeren is het volgende commando nodig:

```bash
cd ./CodeRunner/
docker build -t coderunner .
docker run -v /var/run/docker.sock:/var/run/docker.sock -p 8080:8080 coderunner
```

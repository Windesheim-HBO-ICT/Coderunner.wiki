The Code Runner reads the `language.json` file on startup, this file contains all language definitions. These definitions are used to run the different languages from inside the GO application. This implementation is not ideal because all languages need to be installed in the CLI of the Docker container.

## JSON structure

A language definition consitst of the following structure:

```json
{
	// The name of the language
    "language": "string",
	// The shorthand name of the language
    "shorthand": "string",
	// The name of the file that the code needs to be placed in
    "fileName": "string",
	// The command to run in the CLI to run the code-file
    "runCommand": "string"
},
```

## POST `/run`

Dit endpoint verwacht een JSON body gevuld met de volgende eigenschappen:

```json
{
  // The language the code needs to be run in 
  "language": "string",
  // The code that needs to be run
  "code": "string"
}
```

Het antwoord van dit endpoint zal de output zijn van de code.
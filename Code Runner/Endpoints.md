## POST `/run`

This endpoint receives a JSON object with the following properties:

```json
{
  // The language the code needs to be run in 
  "language": "string",
  // The code that needs to be run
  "code": "string"
}
```

And returns the text output of the code execution.
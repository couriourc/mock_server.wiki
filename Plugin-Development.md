This project supports dynamic plugin injection and includes pre-configured handling for CORS, Swagger for displaying API documentation, and a logger for API records. These are implemented using [@elysiajs/cors](https://elysiajs.com/plugins/cors), [@elysiajs/swagger](https://elysiajs.com/plugins/swagger), and [@grotto/logysia](https://github.com/tristanisham/logysia).

By the way, I really like @elysiajs/swagger—it's visually appealing, concise, and convenient!

## Example

```txt
plugins
| swagger
|--package.json
|--[main].ts // alias main by ur field of package.json

```
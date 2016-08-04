Measurement API supports token based authentication.

## Authenticate using Bearer authentication
You may want to use the Authentication header as follows:  
`Authorization : Bearer <token>`

## Authentication using `api_token` parameter
Tokens could be given using `api_token` parameter regardless of request method.  
E.g. `http://measurement-api.dev/v1/device?api_token=<token>`
Measurement API supports token based authentication.

## Authenticate using Bearer authentication
You may want to use the Authentication header as follows:  
`Authorization : Bearer <token>`

## Authentication using `api_token` parameter
Tokens could be given using `api_token` parameter. Both `POST` and `GET` methods are accepted.  
E.g. `http://measurement-api.dev/v1/device?api_token=<token>`
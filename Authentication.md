## API Key

The Embedily API uses API keys for authentication. You can manage your API keys in the Embedily [API tokens page](https://embedily.com/user/api-tokens). Please do not share API keys publicly, or embed them in client-side code.

To authenticate a request, send your API Key as a bearer token in the request header.

## Authentication Example
`curl "https://embedily.com/api/videos" -X GET -H "Authorization: Bearer ${EMBEDILY_API_KEY}"`

**Security Scheme Type**: API Key

**Header parameter name**: Authorization

## Granted abilities

Embedily allows you to assign "abilities" to tokens. These tokens may be granted abilities/scopes which specify which actions the tokens are allowed to perform.

![Image](https://user-images.githubusercontent.com/15586492/128596652-c2110c23-f824-43bb-a09f-a474f25635ab.png)


## API Key

The Embedily API uses API keys for authentication. You can manage your API keys in the Embedily [API tokens page](https://embedily.com/user/api-tokens). Please do not share API keys publicly, or embed them in client-side code.

To authenticate a request, send your API Key as a bearer token in the request header.

## Authentication Example
`curl "https://embedily.com/api/videos" -X GET -H "Authorization: Bearer ${EMBEDILY_API_KEY}"`

**Security Scheme Type**: API Key

**Header parameter name**: Authorization
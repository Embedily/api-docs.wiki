## Videos

## Get Videos

Get a list of all Videos in your account.

Request type:

`GET | HEAD`

Ability needed:

`READ`

Request Url:

`http://embedily.com/api/videos`

**Parameters:**  No parameters

### Request sample

#### Curl
`curl --location --request GET 'http://embedily.test/api/videos' --header 'Authorization: Bearer Clq1oJSKgsnx0J27GtQpRbOXIK2wbC3vM0vJjBQ6'`

## Get Video

Get information about a Video.

Request type:

`GET | HEAD`

Ability needed:

`READ`

Request Url:

`http://embedily.com/api/videos/{uuid}`

**Parameters:** `uuid` (example: 7802fcc5-b7b7-4d51-9de3-358401303bf3)

### Request sample

#### Curl
`curl --location --request GET 'http://embedily.test/api/videos/3e7dec4f-75c2-4dc0-83c6-7854d9168fbb' --header 'Authorization: Bearer Clq1oJSKgsnx0J27GtQpRbOXIK2wbC3vM0vJjBQ6'`

## Create Video
Create a new Video. The `video_url` attribute is required.

Request type:

`POST`

Ability needed:

`CREATE`

Request Url:

`http://embedily.com/api/videos`

**Parameters:** 

- `video_url` (example: https://www.youtube.com/watch?v=H1HdZFgR-aZ) | required
- `title` | optional
- `description` | optional
- `poster_url` | optional

### Request sample

#### Curl
`curl --location --request POST 'http://embedily.com/api/videos?video_url=https://www.youtube.com/watch?v=bGwFg2AF9P8' --header 'Authorization: Bearer Clq1oJSKgsnx0J27GtQpRbOXIK2wbC3vM0vJjBQ6'`


## Update Video

Update information for a Video. All attributes are optional. If not set, the attributes will retain their original values.

Request type:

`PATCH`

Ability needed:

`UPDATE`

Request Url:

`http://embedily.com/api/videos/{uuid}`

**Parameters:** 

- `video_url` (example: https://www.youtube.com/watch?v=H1HdZFgR-aZ) | optional
- `title` | optional
- `description` | optional
- `poster_url` | optional
- `visibility` | optional

**visibility** parameter allowed values:
- The value `1` update the video visibility to be publicly accessible.
- The value `2` update the video visibility to be private and only you can see it.

### Request sample

#### Curl
`curl --location --request PATCH 'http://embedily.test/api/videos/3e7dec4f-75c2-4dc0-83c6-7854d9168fbb?description=New title&title=New description&visibility=2' --header 'Authorization: Bearer Clq1oJSKgsnx0J27GtQpRbOXIK2wbC3vM0vJjBQ6'`

## Delete Video

Delete a Video.

Request type:

`DELETE`

Ability needed:

`DELETE`

Request Url:

`http://embedily.com/api/videos/{uuid}`

**Parameters:** `uuid` (example: 7802fcc5-b7b7-4d51-9de3-358401303bf3)

### Request sample

#### Curl
`curl --location --request DELETE 'http://embedily.test/api/videos/3e7dec4f-75c2-4dc0-83c6-7854d9168fbb' --header 'Authorization: Bearer Clq1oJSKgsnx0J27GtQpRbOXIK2wbC3vM0vJjBQ6'`


# API docs

## Get highscore
List the current highscore entries

### URI
```
./
```

### Method
*GET*

### GET parameters:
- `appName`: Application name
- `mode`: Highscore mode
	- `online`: Online highscore
	- `local`: Local highscore
		Requires `userUUID` to be set
- `userUUID`: User UUID (Optional)
	Highscore relative to best rank of specified user
	`baseRank` is ignored, if `userUUID` is set
	Required, if value of `mode` is set to `local`
- `baseRank`: Base rank, starts at 1 (Optional)
	Ignored, if `userUUID` is set
- `entries`: Number of highscore entries (Optional)
	Limited by `limits.maxHighscoreSize`

### Get parameters examples:

#### Get online highscore for user:
```
?mode=online&appName=com.example.app&uuid=fc6f2410-e89f-4249-ab39-68260d3f9384
```

#### Get stored local highscore for user
```
?mode=local&appName=com.example.app&uuid=fc6f2410-e89f-4249-ab39-68260d3f9384
```

#### Get top 100
```
?mode=online&appName=com.example.app&baseRank=1&entries=100
```

### Response body
- `highscores`
	- `score`: Player score
	- `tries`: Number of tries
	- `level`: Level
	- `name`: Username of the highscore entry
- `baseRank`: Base rank, minimum value is 1
- `id`: Hash of response
	Requires app secret to validate

### Response body example:
```json
{
	"highscores":
	[
		{
			"score": 1000,
			"tries": 10,
			"level": 10,
			"name": "BigETI"
		}
	],
	"baseRank": 1,
	"id": "251E8E8D8209EF15859DF26B46F437349470E887AADF14E08A397A23078033F67701FE52A0B1050C0F8070D487B6CB861FA1EBCC68211ECFA8197BEED1094C67"
}
```
If your app knows the app secret used, then this response can be validated.

## Post highscore

### URI
```
./
```

### Method
*POST*

### Request body
- `appName`: Application name
- `userUUID`: Specified user to store highscore entries
	If user UUID is not known, set the value of `userUUID` to an empty string
- `highscores`: Highscore
	- `highscores` : Highscore entries
		- `score`: Player score
		- `tries`: Number of tries
		- `level`: Level
		- `name`: Username of the highscore entry
	- `baseRank`: Base rank, minimum value should be 1
	- `id`: Hash of request
		Requires app secret to generate

### Request body example:
```json
{
	"appName": "com.example.app",
	"userUUID": "fc6f2410-e89f-4249-ab39-68260d3f9384",
	"highscores":
	{
		"highscores":
		[
			{
				"score": 1000,
				"tries": 10,
				"level": 10,
				"name": "BigETI"
			}
		],
		"baseRank": 1,
		"id": "251E8E8D8209EF15859DF26B46F437349470E887AADF14E08A397A23078033F67701FE52A0B1050C0F8070D487B6CB861FA1EBCC68211ECFA8197BEED1094C67"
	}
}
```

### Response body
- `userUUID`: Issued user
	If value of `userUUID` doesn't match with the stored user UUID, update stored user UUID with the value of `userUUID`

#### Response body example:
```json
{
	"userUUID": "fc6f2410-e89f-4249-ab39-68260d3f9384"
}
```

## Get message of the day

### URI
```
./motd.php
```

### Method
*GET*

### GET parameters:
- `appName`: Application name

### GET parameters example
```
?appName=com.example.app
```

### Response body
- `motd`: Message of the day

#### Response body example:
```json
{
	"motd": "This is an example message of the day."
}
```

## Set message of the day

### URI
```
./motd.php
```

### Request body
- `appName`: Application name
- `motd`: Message of the day
	- `motd`: Message of the day
	- `id`: Hash of request

### Request body example
```json
{
	"appName": "com.example.app",
	"motd":
	{
		"motd": "This is an example message of the day.",
		"id": "616B28CA271D2266E49403BFD864A1C1076134F2FC81B86DF0918F4995D49B40FBBB711EA511D81DAE05D1A3BDECD4D835D7FB8E65EB558BCE8883F29AE6C746"
	}
}
```

### Response body
- `motd`: Accepted message of the day
	- `motd`: Accepted message of the day
	- `id`: Hash of response

### Example response body
```json
{
	"motd":
	{
		"motd": "This is an example message of the day.",
		"id": "616B28CA271D2266E49403BFD864A1C1076134F2FC81B86DF0918F4995D49B40FBBB711EA511D81DAE05D1A3BDECD4D835D7FB8E65EB558BCE8883F29AE6C746"
	}
}
```

## Error response

#### Response body
- `errorID`
	- Error ID
- `error`
	- Verbose error message

### Response example
```json
{
	"errorID": "example.error",
	"error": "An example error."
}
```
The recieved HTTP response code signals an error.

## Security notes
It is highly recommended to encrypt both endpoints.
# Highscore backend installation

## Database and database management system (DBMS)
This software uses either MySQL or MariaDB to store and retrieve data.
If you want to obfuscate table names, open **setup.sql** and change the table names accordingly. Add alias (key) and obfuscated name (value) in **config.json** into `database.tables` accordingly.
Execute **setup.sql** on the target DBMS with sufficient privileges.
Now there should be a ready to use database in your DBMS.

## Register application and add application privileges
Insert an entry into the `apps` table and insert privileges into the `appPrivileges` table, which should be associated with the newly created app entry.

## config.json
This software requires a `config.json` at `./includes/config.json`
You can copy `./includes/config.example.json` to `./includes/config.json` and work from there.

### Members
- `database`: Database data
	- `auth`: DBMS authentication
		- `host`: Hostname or IP address of DBMS
		- `port`: DBMS port
		- `username`: DBMS username
		- `passwd`: DBMS password
	- `tables`: Obfuscated table names
		alias => obfuscated table name
	- `highscoreFields`: Highscore fields
		- `field`: Field name
		- `sortCriteria`: Sort criteria
			0: Ascending
			1: Descending
		- `isNumeric`: Is field numeric
	- `hashOrder`: Hash order
- `limits`: Limits
	- `maxInfractionPoints`: Maximal infraction points
	- `rateLimit`: Rate limit
	- `rateLimitTime`: Rate limit time
	- `maxHighscoreSize`: Maximal highscore size at response
- `globalSecrets`: Global secrets
	- `appSecret`: Temporary application secret for unspecified applications
- `globalAppPrivileges`: Global application privileges
	privilege => value
### Example
```json
{
	"database": {
		"auth": {
			"host": "examplehost.com",
			"port": 3306,
			"username": "example_username",
			"passwd": "example_password",
			"dbname": "example_database"
		},
		"tables": {
			"example_table": "rrmaT1dle2frus0Tgp9nmq8cTVfMDLsvjcRVU5RmD7iWWl10RpMFbrsGYiyxJzg8"
		},
		"highscoreFields": [
			{
				"field": "score",
				"sortCriteria": 1,
				"isNumeric": true
			},
			{
				"field": "name",
				"sortCriteria": 0,
				"isNumeric": false
			}
		],
		"hashOrder": [
			"name",
			"score"
		]
	},
	"limits": {
		"maxInfractionPoints": 10,
		"rateLimit": 10,
		"rateLimitTime": 2,
		"maxHighscoreSize": 100
	},
	"globalSecrets": {
		"appSecret": "OiId3Vk2zIs4ly0giR12joMMOnwcGXVk0uPB2dZ0lWdVyPS8PZ37AjOD7Xj9WyWp"
	},
	"globalAppPrivileges": {
		"highscores.read": 1,
		"highscores.write": 0,
		"motd.read": 1,
		"motd.write": 0
	}
}
```
## Security notes

### config.json
It is highly recommended to disable remote read access for `./includes/config.json`.
In `./includes/.htaccess` add
```xml
<Files "config.json">
Order Allow,Deny
Deny from all
</Files>
```
The represented authentication values and secrets are just examples and should not be used at production.
It is recommended to obfuscate table names.
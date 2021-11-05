The Deployment of this bot includes the need for three additional software to be installed.

You will need:
- A server hosting the node.js application
- A mariadb for storing event signups (which is accessable from the node.js application)
- A google sheets api application which has access to a google sheets you (or someone else) created

## Setting up the .env
Follow the `.env.sample` and input your informations.
|.env entry|Description|
|----------|-----------|
|DB_HOST|The IP to connect to the mariadb|
|DB_USER|The user to connect to the mariadb|
|DB_PASSWORD|The password to connect to the mariadb|
|DB_PORT|The port to connect to the mariadb|
|DB_DATABASE|The database the bot will use in the mariadb|
|clientId|The Bots application ID (used for registering slash commands)|
|DISCORD_TOKEN|The secret token for connecting to the Discord Api|
|GOOGLESHEETSID|The google sheets id the information will be written to|
|GOOGLESHEETSRANGE|The range used to write, update and read data from the google sheets. An example might be `Table!A2:H`|

## Setting up the google sheets key file
Under `/src/assets` a `keys.json` file needs to be created to access the google sheets api.
This key can be created automated by the google sheets api online and should follow this syntax:
```json
{
  "type": "service_account",
  "project_id": "your_project_id",
  "private_key_id": "your_private_key_id",
  "private_key": "your_private_key",
  "client_email": "your_sheets_api_email",
  "client_id": "your_client_id",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/your_sheets_api_email"
}
```

## Hosting the service
To host this service use your own custom node.js provider (such as PM2) and execute the `npm run start` command. Make sure you executed `npm i` and `npm run build` before running the start command once.

## Running the Development build
The `npm run dev` command is a nodemon application that will build and run your application on the fly.

### Additional commands
`npm run clean` - deletes the `/dist` folder
`npm run lint` - runs the TSLinter on this project
`npm run tsc` - build the project into the `/dist` folder
`npm run dev:start` - executes `npm run build` and `npm run start`
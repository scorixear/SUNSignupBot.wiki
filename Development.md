Extending the bot functionalities is based on OOP typescript programming.
Make sure to follow all TSLint rules configured and only use typescript throughout the project.

# General Entrypoint
The `index.ts` file represents the general entry point into the program. It sets up the global variables, hands over discord.js events like `interactionCreate`. It catches unhandled Exceptions and Rejections aswell as initializing the sql connection, the express service and the discord login.

Finally we setup an Interval every minute to potentially remove messages from events that were due 6 hours or more.

## General Handler System
To classificate functions we follow the Handler system. Every in it self capsulated code can be expressed as a handler. Handlers are classes that get initialized by its constructor. Consider setting global variables to give access to these handlers in other files.
These handlers are created with the following scopes:
|Name|Description|Dependencies from other handlers|
|----|-----------|------------|
|DateHandler|Handles Date translation. It provides functions for translating string dates into CET/CEST time and UTC timestamps| _none_|
|DiscordHandler|Creates the Discord Client and its intents and partials|_none_|
|GoogleSheetsHandler|Allows writing, reading, appending and updating data from a google sheet table| _none_|
|config.ts|Special handler that reads in the config.json file and provides it as object variables| _none_|
|InteractionHandler|Registers and handles interactions from commands, buttons and selectMenus.| config.ts |
|LanguageHandler|Reads in the `/assets/en_EN.json` file and provides the strings as object variables |_none_|
|MessageHandler|Provides functions for sending and creating Message Embeds|_none_|
|SqlHandler|Provides functions for writing, reading and updating the sql database | _none_|
|ExpressHandler|Handles REST API requests| SqlHandler, GoogleSheetsHandler|

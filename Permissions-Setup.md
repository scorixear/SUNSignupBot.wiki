Discord restricts multiple actions by their restrictions.
The Discord Bot user itself follows the Permissions Integer `2147576896` which translates into:
- View Channels
- Send Messages
- Manage Messages
- Embed Links
- Read Message History
- Add Reactions
- Use Slash Commands

Your discord application needs to allow:
- Presence Intent
- Server Members Intent

Authorizing slash command creation needs to be done for your server with the `applications.commands` scope.

After that make sure you update the `signupRoles` array in the `/src/config.json` file to the role names you want to allow to use the `/signup`, `/deletesignup` and `/unavailable` command.
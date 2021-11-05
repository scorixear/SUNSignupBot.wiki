Signing up and signing out can be achieved by clicking on the `Sign up` and `Sign out` buttons of an event.
Signing up fullfills here three functionalities:
- Registering as a new user
- Signing up for an event
- Editing user information

#### Registering as a new user
If you as the user did not sign up for an event yet, the bot needs to collect some informations about your ingame account.
Informations are:
- Ingame username
- First Weapon
- Second Weapon
- Ingame guild
- Level
- Gearscore

`username`, `Level` and `Gearscore` are collected by you typing in the informations. Since tracking messages requires the bot actively listen for message the timeout is set to 50 seconds. If you missed the timespan, the bot will inform you about this and you need to restart the registering process by signing up again.

#### Signing up for an event
After entering your informations when registering or if you already registered yourself you will receive a Confirmation message that sums up every information this bot has collected about you. You can confirm these informations or edit them by clicking on the provided buttons `Confirm` or `Edit`.
After confirming your informations, you successfully signed up for the event and you can see your name in the event message itself. You should have also received a confirmation message about you signing up.

#### Editing informations
After successfully registering or signing up you can edit your informations by clicking on `Edit`. You will receive a selection message for the informations you want to edit. You need to react to that message with the given number. You can edit a single information or edit everything all together. This is also tied to a timeout of 50 seconds. If you miss this timer, you will need to sign up again.

### Signing out
Signing out is done by clicking on `Sign out` on the event message. You will receive a confirmation message and will also be added to the unavailable list for this event.

### Marking yourself as unavailable
If you are unavailable for that event, consider clicking on `Unavailable`. If you sign up for an event, you will be removed from the unavailable list. If you sign out from that event again, you will be put on the unavailable list again.

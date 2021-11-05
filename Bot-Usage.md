To use the bot you need to go through the [Deployment](https://github.com/scorixear/SUNSignupBot/wiki/Deployment-Setup) process and making sure the [Permission Setup](https://github.com/scorixear/SUNSignupBot/wiki/Permissions-Setup) was correctly executed.

After starting the Bot it will have deployed four commands for usage with the /command syntax.
There is no Bot-Channel setup implemented so you might want to restrict the Bots access to specific channels.

The `/help` command is a good entry point to retrieve information about Command usages in discord.
This command is also the only command that has **no** permission restrictions.
With `/help command` you can retrieve usage and examples for using a specific command.


The `/signup` command is the main entry point for creating an Event. Provide a `channel`, `event_name`, `event_date`, `event_time` and `event_description` and the event will be posted as a Message into the provided channel.

|Command Parameter|Parameter Format| Description|
|-----|-----|-----|
|channel| #\<channel name\>|The Channel to post the message. The Bot needs to have write and edit permission to the provided channel.|
|event_name|\<Text\>|The Event Name which will be posted as the title of the event.|
|event_date|<DD.MM.YYYY>|The date needs to be provided in Days.Month.Year format.|
|event_time|\<HH:MM\>|The time is set in CET or CEST. It depends on the Date for the event.|

The `/deletesignup` command deletes an event and its included message. Command arguments are `event_name`, `event_date` and `event_time`.
Parameter formats follow the `signup` command.

The `/unavailable` command returns a List of discord users who assigned themself as unavailable. Command arguments are `event_name`, `event_date` and `event_time`.
Parameter formats follow the `signup` command. Players can assign them unavailable via the Unavailable button or by signing out of the event.

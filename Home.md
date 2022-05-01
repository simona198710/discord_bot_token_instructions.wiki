# Creating a bot

Creating a bot user in discord is really easy!

1. First, go to [Discord's Developer Portal](https://discord.com/developers/applications) and click "New Application":

   ![The "new application" button can be found in the top right of the developer portal page](https://i.imgur.com/hQ8AxNn.png)

2. Now give your bot a name, read the linked terms of service, and click create.

   ![New application form, with a box to input the bot's name](https://i.imgur.com/qmObZGn.png)

   On the new screen you will be able to change your bot profile image, bot description and several other details.

   ![The "general information" page of a discord bot user shows a selection box for the app icon and a name and description form](https://i.imgur.com/5mrEjbm.png)

3. Finally, to create the bot user itself (rather than merely the application flow), click "Bot" on the left sidebar. Then click "Add Bot", and after reading the confirmation prompt, "Yes, do it!".

   ![The "bot" button is under "settings" on the left sidebar, and the "add bot" button can be found in the "Build-A-Bot" panel](https://i.imgur.com/fXPj4zS.png)
   ![The confirmation popup warns that this action is irrevocable, and presents a choice between "Nevermind" and "Yes, do it!" to continue with the action](https://i.imgur.com/Z4cIBkO.png)

# Fetching your bot's token

Once you've already created a bot, you can access the bot's page on the developer portal, and under the "Bot" tab again, use the "Click to Reveal Token" button under your bot username – alternatively, simply click "Copy" and the token will be copied to your clipboard directly. Note that **this token should be kept private**, and must be regenerated if it is leaked. Do not upload it to Github.

![After adding the bot successfully, the bot page will now show a section for the token, with "copy" and "regenerate" buttons](https://i.imgur.com/D3xcdzZ.png)

# Disable public bot
To prevent other servers to joining your bot you need to make sure public bot is disabled.
Don't keep this enabled unless told to.

# Enable intents
For the permission system to work properly, make sure members intent is enabled, else the bot will show an error message on startup.
Some bots will also need Message Content Intent, please enable this if requested, its right below the members intent.
![Right below where you got the token](https://i.imgur.com/KgmQ5yd.png)
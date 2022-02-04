# Creating a Bot Account

In order to work with the Discord API in general, we must first create a Discord Bot account.

Creating a Bot account is a pretty straightforward process.

1. Make sure you’re logged on to the [Discord website](https://discord.com/).
2. Navigate to the [application page](https://discord.com/developers/applications).
3. Click on the “New Application” button. 

![new application](https://user-images.githubusercontent.com/19473034/138142022-a49cb62a-21bb-4dfd-bb6c-844dc3485a7a.png)

4. Give the application a name and click “Create”.

![create application](https://user-images.githubusercontent.com/19473034/138142388-df9e1901-009a-48b8-b707-a20bf5ca51b9.png)

5. Create a Bot User by navigating to the “Bot” tab and clicking “Add Bot”.
- Click “Yes, do it!” to continue.

![add bot](https://user-images.githubusercontent.com/19473034/138142502-0b730e45-b8d9-4f91-98df-2a20cf50ea61.png)

6. Make sure that Public Bot is ticked if you want others to invite your bot.
- You should also make sure that Require OAuth2 Code Grant is unchecked unless you are developing a service that needs it. If you’re unsure, then leave it unchecked.

![bot](https://user-images.githubusercontent.com/19473034/138142556-1d533fa2-2ef1-42e0-9dad-0ed2cf68b9c9.png) 

7. Now you will need to save two important number sequences. The `token` in the **Bot** page, and the `Application ID` in the **General Information** page. These will go to your `.env` file, which should be similar to our [example .env](https://github.com/aquelemiguel/parrot/blob/main/.env.example).

***

⚠ It should be worth noting that this token is essentially your bot’s password. You should never share this to someone else. In doing so, someone can log in to your bot and do malicious things, such as leaving servers, ban all members inside a server, or pinging everyone maliciously.

⚠ The possibilities are endless, so do not share this token.

⚠ If you accidentally leaked your token, click the “Regenerate” button as soon as possible. This revokes your old token and re-generates a new one. Now you need to use the new token to login.

***

And that’s it. You now have a bot account and you can login with that token.

# Inviting Your Bot

Congratulations, you’ve created a Bot User but it’s not actually in any server.

If you want to invite your bot you must create an invite URL for it.

## Automatically

The faster approach is simply replace `<ApplicationID>` in the following URL with your application ID.

`https://discord.com/api/oauth2/authorize?client_id=<ApplicationID>&permissions=275191524416&scope=bot%20applications.commands`

Otherwise, you have the manual process below. ⬇️

## Manually

1. Make sure you’re logged on to the [Discord website](https://discord.com/).
2. Navigate to the [application page](https://discord.com/developers/applications).
3. Click on your bot’s page.

4. Go to the “OAuth2” tab.

![oauth2](https://user-images.githubusercontent.com/19473034/138142792-85c39c7f-27c1-4eea-b5f6-9541379993cb.png)

5. Tick the “bot” checkbox under “scopes”.

![scopes](https://user-images.githubusercontent.com/19473034/150203362-b960f24b-a618-43de-a425-7a8f187c5c47.png)

6. Tick the permissions required that are visible below for your bot to function under “Bot Permissions”.
- Bot owners must have 2FA enabled for certain actions and permissions when added in servers that have Server-Wide 2FA enabled. Check the [2FA support page](https://support.discord.com/hc/en-us/articles/219576828-Setting-up-Two-Factor-Authentication) for more information.

![permissions](https://user-images.githubusercontent.com/19473034/152219257-94660c0b-b864-4b89-92bf-aba1d01612eb.png)

7. Now the resulting URL can be used to add your bot to a server. Copy and paste the URL into your browser, choose a server to invite the bot to, and click “Authorize”.

***

⚠ _**Important!**_ The person adding the bot needs “Manage Server” permissions to do so.

***
Based on [discord-py's docs](https://discordpy.readthedocs.io/en/stable/discord.html)
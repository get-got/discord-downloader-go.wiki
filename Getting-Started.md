## ⚠️ **WARNING!**

**Discord does not allow Automated User Accounts (Self-Bots/User-Bots)**

[Read more in Discord Trust & Safety Team's Official Statement...](https://support.discordapp.com/hc/en-us/articles/115002192352-Automated-user-accounts-self-bots-)

While this project works for user logins, I do not recommend it as you risk account termination. If you can, [use a proper Discord Bot user for this program.](https://discord.com/developers/applications)

> _NOTE: This only applies to real User Accounts, not Bot users. This program currently works for either._

Now that that's out of the way...

---

## How to Run

Depending on your purpose for this program, there are various ways you can run it.

- [Simply run the executable file for your platform. _(optionally, process managers like **pm2** work well for this)_](https://github.com/get-got/discord-downloader-go/releases/latest)

- [Run the executable via command prompt. _(`discord-downloader-go.exe settings2` or similar to run multiple instances sharing a database with separate settings files)_](https://github.com/get-got/discord-downloader-go/releases/latest)

- [Run in Docker.](https://hub.docker.com/r/getgot/discord-downloader-go) _(Google it)._
  - Mount your settings.json to ``/root/settings.json``
  - Mount a folder named "database" to ``/root/database``
  - Mount your save folders or the parent of your save folders within ``/root/``
    - _i.e. ``X:\My Folder`` to ``/root/My Folder``_
- Install Golang and compile/run the source code yourself. _(Google it)_

You can either create a `settings.json` following the examples & variables listed below, or have the program create a default file (if it is missing when you run the program, it will make one, and ask you if you want to enter in basic info for the new file).

_Confused? Try looking at [the step-by-step list.](#getting-started-step-by-step)_

- [Ensure you follow proper JSON syntax to avoid any unexpected errors.](https://www.w3schools.com/js/js_json_syntax.asp)
- [Having issues? Try this JSON Validator to ensure it's correctly formatted.](https://jsonformatter.curiousconcept.com/)

---

## Getting Started Step-by-Step

1. Download & put executable within it's own folder.
2. Configure Main Settings (or run once to have settings generated). [_(SEE BELOW)_](#-list-of-settings)
3. Enter your login credentials in the `"credentials"` section. [_(SEE BELOW)_](#-list-of-settings)
4. Put your Discord User ID as in the `"admins"` list of the settings. [_(SEE BELOW)_](#-list-of-settings)
5. Put a Discord Channel ID for a private channel you have access to into the `"adminChannels"`. [_(SEE BELOW)_](#-list-of-settings)
6. Put your desired Discord Channel IDs into th6e `"channels"` section. [_(SEE BELOW)_](#-list-of-settings)
   - I know it can be confusing if you don't have experience with programming or JSON in general, but this was the ideal setup for extensive configuration like this. Just be careful with comma & quote placement and you should be fine. [See examples below for help.](#-settings-examples)

---

## Finding Login Credentials (updated Nov 2023)

- If using a **DISCORD BOT APPLICATION ...** enter the token into the `"token"` setting. Remove the lines for `"username"` and `"password"` or leave blank (`""`). **To create a Bot User,** go to [discord.com/developers/applications](https://discord.com/developers/applications) and create a `New Application`. Once created, go to `Bot` and create. The token can be found on the `Bot` page. To invite to your server(s), go to `OAuth2` and check `"bot"`, copy the url, paste into browser and follow prompts for adding to server(s).
---
- If using a **DISCORD USER ACCOUNT (Self-Bot) WITHOUT 2-FACTOR AUTHENTICATION ...** fill out the `"username"` and `"password"` settings. Remove the line for `"token"` or leave blank (`""`).
---
- If using a **DISCORD USER ACCOUNT (Self-Bot) WITH 2-FACTOR AUTHENTICATION ...** enter the token into the `"token"` setting. Remove the lines for `"username"` and `"password"` or leave blank (`""`). Your account token can be found by `opening the browser console / dev tools / inspect element` > `Network` tab > `filter for "country-code"` and reload the page if nothing appears. Assuming there is an item that looks like the below screenshot, click it and `find "Authorization" within the "Request Headers" section` of the Headers tab. The random text is your token. It will often start with "Nz".
> If this returns nothing, there are many other files in the Network tab containing the token. Filter the Request Headers for "Nz" and look through different discord.com files in the Network list.

<img src="https://i.imgur.com/2BdaJSH.png"> <img src="https://i.imgur.com/i9DItcH.png">

---

## Setting Up Permissions in Discord

- In order to perform basic downloading functions, the bot will need `Read Message` permissions in the server(s) of your designated channel(s).
- In order to respond to commands, the bot will need `Send Message` permissions in the server(s) of your designated channel(s). If executing commands via an Admin Channel, the bot will only need `Send Message` permissions for that channel, and that permission will not be required for the source channel.
- In order to process history commands, the bot will need `Read Message History` permissions in the server(s) of your designated channel(s).

### Bot Intents for Discord Application Bots

### NECESSARY FOR GENUINE DISCORD BOTS!!!

- Go to the Discord Application management page, choose your application, go to the `Bot` category, and ensure `Message Content Intent` is enabled.

<img src="https://i.imgur.com/2GcyA2B.png"/>


> You should also enable `Presence Intent` and `Server Member Intent` to ensure full functionality, but the bot will not function properly whatsoever without `Message Content Intent` enabled.

---

## How to Find Discord IDs

**ENABLE DISCORD DEVELOPER MODE** - _Discord User Settings > App Settings > Advanced > Developer Mode_

You should now be able to **right click** on anything and copy the Discord ID!

---

## Tutorial Video (v1.6.3; Jan 2022)

[![Tutorial Video](http://img.youtube.com/vi/06UUXDQ80f8/0.jpg)](http://www.youtube.com/watch?v=06UUXDQ80f8)
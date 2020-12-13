# Before using this tool

In order for the targets to be able to receive artifacts and notifications you will have to perform some setup:

### Setting up GitHub

* Go to https://github.com/settings/tokens and generate a new Token with `repo`
  scope.
* Add the token as Environment variable (either though scripts, process builders or the system itself)
* Pass the git configuration to the tool. For the command line, these flags are starting with --g. For Gradle check 
  the `configuration` property in the task.

You only need one GitHub API-token for all projects you want to upload with this tool. **Remember that API-tokens should
be treated like passwords!**

### Setting up Ore

* Go to your profile on https://ore.spongepowered.org/ and click the small key next to your name.
* Create a token with the `create_version` permission.
* Now from the right side copy the Key (looks like two UUIDs with a dot in between) and add it as Environment variable (
  either through scripts, process builders or the system itself)
* Pass the ore configuration to the tool. For the command line, these flags are starting with --o. For Gradle check
  the `configuration` property in the task.

You only need one Ore API-token for all projects you want to upload with this tool. **Remember that API-tokens should be
treated like passwords!**

### Setting up Discord

For Discord integration you can use a bot (if you own the bot and have the API token) or create a custom WebHook 
Integration. Because WebHooks are way simpler to set up, I'll only describe those here:

* In you Guild, go to `Settings`->`Integrations` and click `Create WebHook`
* Give your WebHook a fancy name and icon, choose a channel for the notifications to be posted into
* After clicking the button to copy the URL and add it as an Environment variable (either through scripts, process
  builders or the system itself).
* Pass the discord configuration to the tool. For the command line, these flags are starting with --d. For Gradle check
  the `configuration` property in the task.

If you can't right-click a server or channel to `Copy ID`, go into your Discord settings and enable `Developer Mode`
in `Appearance`.

If you're using WebHooks, you'll need one for each channel to post into.
You only need one Bot API-token for all notifications you want to send with this tool.
**Remember that the WebHook URLs and API-tokens should be treated like passwords!**
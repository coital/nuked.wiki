# v6.06
- Fixed Nuked not correctly working on non-Windows machines.
- Blacktea is now more efficient.
- Fixed Nuked console not correctly working on non-Windows machines.
# v6.05
- Fixed auto detection of Discord tokens.
- Added new colors to the splash.
- Fixed setup not using `log`.
- Added colors to login setup.
# v6.04
- Added a new command: `blacktea`.
- Added a new command: `meme`.
- Nuked can automatically detect Discord tokens.
- Commands now send former [embeds as texts](https://github.com/coital/nuked/blob/main/modules/util.py#L234).
- Added an option to remove the "Loading cog.." message.
# v6.02 & 6.03
- Nuked can now automatically update to the latest version - change "Auto Update" in config.json.
- Nuked now checks for updates on exit & launch.
- Added a new command: `massdm`.
- Fixed an issue with line spacing.
- Fixed an issue with Nuked not correctly displaying the Python 3.10 message.
- You can now log in with credentials.

# v6.01
- Re-implemented automatic checking for updates.
- Fixed an issue where the version wasn't updated on the client, causing an infinite "A new version is available" loop.
- Fixed an issue with the status command where the `playing` type would not work correctly.
- Fixed issues where some commands would not delete the summoning message.
- Added a new command: `logout`.
- Improved features using the `rich` module.
- Added [MOTD](https://github.com/coital/nuked/tree/main/motd) on the splash.

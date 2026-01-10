# Installation Steps
1.  Open a terminal/powershell.
2.  Install [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
    * MacOS/Linux:
        ```bash
        curl -LsSf https://astral.sh/uv/install.sh | sh
        ```
    * Windows Powershell:
        ```pwsh
        powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
        ```
        (Windows users may require a reboot after this step)
        (Reopen the terminal after this step)
3.  Run `uv tool update-shell`
        (Reopen the terminal after this step)
3.  Run `uv tool install trakt-scrobbler`
    * Check out the [Variations](#variations) section for extra modifications to the installation.
    * You will now have the [`trakts` command](https://github.com/iamkroot/trakt-scrobbler/wiki/trakts-CLI-Reference) available!
4.  Run `trakts init`
    * You will be prompted to select the players to be monitored, and authorize the app to access the Trakt.tv API on your behalf. Follow the steps on screen to finish the process.
    * It is *okay* if you mess up at this step. It is completely safe to re-run the command if you need to restart from the top.

## Next Steps
1. [Players Setup](https://github.com/iamkroot/trakt-scrobbler/wiki/Players-Setup) (Mandatory!)
2. [Read FAQ](https://github.com/iamkroot/trakt-scrobbler/wiki/FAQs) (Recommended)
3. [`trakts` Command Usage](https://github.com/iamkroot/trakt-scrobbler/wiki/trakts-CLI-Reference) (So you don't keep re-running `trakts init` every time you need to change the whitelist (there's a [better way](https://github.com/iamkroot/trakt-scrobbler/wiki/trakts-CLI-Reference#whitelist)!), among other things)

## Updating
The scrobbler keeps getting updated with bug fixes and new features. Make sure to regularly (once a month should be enough) run the update command to fetch the latest changes. See [How to update](https://github.com/iamkroot/trakt-scrobbler/wiki/FAQs#how-to-update).

# Variations
In the following commands, replace `install` with `install --reinstall'` if you have already installed the scrobbler and want to upgrade.

## Installing other versions

* To install a beta (non-stable) version: `uv tool install --prerelease allow trakt-scrobbler`

* To install an unreleased version, directly from the master branch: `uv tool install https://github.com/iamkroot/trakt-scrobbler.git@master`

## SOCKS Proxy support
In step 5, use `uv tool install "trakt-scrobbler[socks]"`. See [Configuration Reference](https://github.com/iamkroot/trakt-scrobbler/wiki/Configuration#proxies) section to see how to set up the proxy.

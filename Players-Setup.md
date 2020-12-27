# Enabling monitors
If you missed setting the monitored players option when you ran `trakts init`, or if you want to switch to another player, you can run use the [`trakts config`](https://github.com/iamkroot/trakt-scrobbler/wiki/trakts-CLI-Reference#set) command for it:
```bash
$ trakts config set players.monitored mpv vlc mpc-be
User config updated with 'players.monitored = ['mpv', 'vlc', 'mpc-be']'
```
Player | Monitor Name
---|---
VLC|vlc
Plex|plex
MPV|mpv
MPC-HC|mpc-hc
MPC-BE|mpc-be

# VLC
Enable the Lua Web Interface from advanced options. **Don't forget to specify the password in Lua options.**

![VLC Web Interface](https://wiki.videolan.org/images/thumb/VLC_2.0_Activate_HTTP.png/450px-VLC_2.0_Activate_HTTP.png)

Detailed instructions can be found [here](https://github.com/azrafe7/vlc4youtube/blob/55946aaea09375cfa4dc0dbae0428ad13eb9e046/instructions/how-to-enable-vlc-web-interface.md).

# Plex
No server side set up is required, as the app uses the existing API. Do note that since this is a polling based approach, it will be inferior to Webhooks. So if you are a premium user of Plex, it is recommended to use that directly. This app is mainly useful for those users who don't need most of the features of Plex Pass.

**User Filter:** By default, there is no filtering of activity. However, if you have multiple users on plex, scrobbling from all of them can pollute your Trakt history. You can configure the scrobbler to track activity for only a single plex user.

Run: `trakts config set players.plex.scrobble_user <USERNAME>` 
	(replace `<USERNAME>` with whatever Plex shows as name of the user in the UI)

# MPV
Enable the [JSON IPC](https://mpv.io/manual/master/#json-ipc), **either** via .conf file or as a command line option:
*   **mpv.conf** (Recommended): Add `input-ipc-server=<path>` to the top of the [`mpv.conf` file](https://mpv.io/manual/master/#configuration-files). (Linux/Mac: `~/.config/mpv/mpv.conf`, Windows: `C:\users\<USERNAME>\AppData\Roaming\mpv\mpv.conf`)
*   **Command line** (If you are using a wrapper over mpv): `mpv file.mkv --input-ipc-server=/tmp/mpvsocket` (linux) and `mpv file.mkv --input-ipc-server=\\.\pipe\mpvsocket` (windows). Note that in this case, the scrobbler won't be able to autodetect the path, so you need to manually add that using `trakts config set players.mpv.ipc_path <PATH>`

# MPC-BE/MPC-HC
Enable the web interface from Options.

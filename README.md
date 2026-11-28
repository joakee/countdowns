# `countdowns`

Super simple little GTK application implemented with PyGObject to create and track countdowns to whatever you want to count down to!


## Syncing Across Devices

Syncing is not implemented directly in the application, but since the countdowns are stored in a single JSON file in
`~/.local/share/countdowns/`, you can simply use [Syncthing](https://github.com/syncthing/syncthing) to sync your
countdowns across multiple devices by adding said directory as a shared folder between your devices.

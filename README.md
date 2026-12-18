<p align="center">
  <img src="/app/icons/108x108/harbour-sailfishconnect.png" />
</p>

<p align="center">
   <a href="https://github.com/R1tschY/harbour-sailfishconnect/actions?query=workflow%3A%22SailfishConnect+build%22">
      <img src="https://img.shields.io/github/workflow/status/R1tschY/harbour-sailfishconnect/SailfishConnect%20build.svg?style=flat&logo=github" />
   </a>
   <a href="https://openrepos.net/content/r1tschy/sailfish-connect">
      <img src="https://img.shields.io/badge/dynamic/json.svg?color=yellow&label=OpenRepos&query=%24.downloads&url=https%3A%2F%2Fopenrepos.net%2Fapi%2Fv1%2Fapps%2F10437&suffix=+downloads&style=flat&cacheSeconds=3600" />
   </a>
</p>

# Sailfish Connect

*[KDE Connect](https://community.kde.org/KDEConnect) for Sailfish OS*

## Screenshots

![Screenshot 1](/doc/Screenshot_1.png)
![Screenshot 2](/doc/Screenshot_2.png)
![Screenshot 3](/doc/Screenshot_3.png)

## Install

* Openrepos: https://openrepos.net/content/r1tschy/sailfish-connect
* Harbour: *in the future* (when app is stable)

Some plugins need a device-side permission or service (contacts database,
oFono for SMS): see [doc/device-setup.md](doc/device-setup.md).

## KDE Connect Clients

* [KDE Connect KDE](https://github.com/KDE/kdeconnect-kde): Desktop client mainly written for KDE
* [KDE Connect Android](https://f-droid.org/packages/org.kde.kdeconnect_tp)
* [GSConnect](https://extensions.gnome.org/extension/1319/gsconnect/): Desktop client written for GNOME Shell

## Features

### Plugins

Name | Status | Description
-----|--------|------------
Battery | :heavy_check_mark: | :battery: Share battery status with your computer.
Clipboard | :heavy_check_mark: | :clipboard: Share clipboard text content.
Mpris | :heavy_check_mark: | :play_or_pause_button: Control multimedia player from your computer.
Ping | :heavy_check_mark: | :wave: Check connection with a ping.
MousePad | :heavy_check_mark: | :computer_mouse: Create mouse input from your phone.
Share | :heavy_check_mark: | Send and receive files, text and URLs.
Telephony | :heavy_check_mark: | :telephone_receiver: Share call status (incoming or active) with your computer.
RemoteKeyboard | :heavy_check_mark: | :keyboard: Create keyboard input from your phone.
SendNotifications | :construction: | Share notifications of your phone.
RunCommand | :heavy_check_mark: | Run user-defined commands on your computer.
RemoteCommands | :heavy_check_mark: | Let user-defined commands run on your phone.
RemoteSystemVolume | :heavy_check_mark: | :sound: Control system volume of your computer.
SMS | :o: | :speech_balloon: Send SMS messages and read SMS history from your computer.
Contacts | :o: | :busts_in_silhouette: Share contacts with your computer.
Sftp | :o: | :open_file_folder: Provide access to local files from your computer.
FindThisDevice | :o: | :vibration_mode: Make finding your phone easier.
SystemVolume | :o: | :sound: Share control of system volume of your phone.
ReceiseNotifications | :o: | Receive notifications of your computer.
MprisReceiver | :o: | :play_or_pause_button: Share multimedia player control with your computer.
Presenter | :o: | Use device to control presentation
ConnectivityReport | :o: | Share connectivity report

### Core
* Pairing
* Plugin management
* Use background daemon
* Downloads/Uploads (Payload)

### UI
* Device list
* Pairing
* Plugin management
* SSL key hash view
* Device view
* Show progress of file transfers
* Run in background as service (by default off; activate in settings page)

### Backend
* :heavy_check_mark: LAN
* :x: Bluetooth

## Contribute

* Translations: [Transifex](https://explore.transifex.com/r1tschy/sailfish-connect/)
* Code: You are welcome to make pull request in Github :wink:

## Known Issues

* LAN: A connection through USB-Ethernet and developer mode is not possible.
* LAN: Nothing is encrypted. The SFTP password and the pairing packets travel
  in clear text on the local network.
* Presenter: the pointer overlay of the desktop client is a full screen
  translucent window; on some NVIDIA setups each appearance makes the screen
  flicker black for a moment. This comes from the desktop side.

## Credits

Sailfish Connect uses libraries of the [KDE Connect desktop client](https://invent.kde.org/network/kdeconnect-kde).

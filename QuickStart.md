## Teamserver installation

Download the latest version in release: [XiebroC2](https://github.com/INotGreen/XiebroC2/releases)

First generate the default profile.json file

```bash
Teamserver.exe
```

Echo the success of generating profile.json

```bash
The original profile.json was successfully generated!
```

Display parameters

```bash
Teamserver.exe -h
```

Modify TeamServerIP in the profile.json file to your vps address

```json
{
"TeamServerIP": "192.168.1.250",
"TeamServerPort": "8880",
"Password": "123456",
"StagerPort": "4050",
"Telegram_Token": "",
"Telegram_chat_ID": "",
"Fork": false,
"Route": "www",
"Process64": "C:\\windows\\system32\\notepad.exe",
"Process86": "C:\\Windows\\SysWOW64\\notepad.exe",
"WebServers": [],
"listeners": [],
"rdiShellcode32": "",
"rdiShellcode64": "0x64.."
}
```

## Start:

```bash
Teamserver_win.exe -c profile.json
```

Control side (currently only supports windows)

## Add listener

Attack->listener->Add, select payload, currently only TCP and websocket protocols are supported, and they are all long connections, the advantage is fast echo speed

## Online demonstration

[demo](

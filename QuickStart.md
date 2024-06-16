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

## Windows

[demo](https://private-user-images.githubusercontent.com/89376703/305162512-771c2e88-afd8-493d-a575-7e10149837dd.mp4)

## MacOS

If you need to run the client on MacOS, you need to install Wine. Wine converts Windows system calls into POSIX standard system calls by providing a [compatibility layer](https://zh.wikipedia.org/wiki/compatibility layer). This is equivalent to the JVM virtual machine in Java, but unlike the virtual machine, Wine is an API call conversion at the operating system layer, and there is no virtual layer, so the running efficiency is much higher than the virtual machine method.

This time we will use Homebrew to install Wine. Homebrew is the most popular package manager under macOS. If you haven't installed Homebrew yet, please visit [Homebrew official website](https://brew.sh/) for more details, or install it directly in the terminal using the following command:

```
$ /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Next, we use Homebrew to install Wine:

```
$ sudo spctl --master-disable # Allow installation of software from unknown sources
$ brew tap gcenx/wine
$ brew cask install --no-quarantine wine-crossover
```

```
$ chmod +x XiebroC2MAc
$ WINEDEBUG=-all wine XiebroC2MAc
```

demo

[demo](https://private-user-images.githubusercontent.com/89376703/340112431-83fda5b2-eb02-4327-88ff-78d92d5e872b.mp4)



If you encounter the problem of Chinese garbled characters, the solution to the problem is here [Wine solves Chinese garbled characters](https://eliu.github.io/2021/03/19/Play-Windows-Classic-Games-on-macOS/)

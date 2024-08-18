## Teamserver 安装

下载 release 中最新版本：[XiebroC2](https://github.com/INotGreen/XiebroC2/releases)

首先生成默认的 profile.json 文件

```bash
Teamserver.exe -g
```

echo 生成 profile.json 成功

```bash
The original profile.json was successfully generated!
```

显示参数

```bash
Teamserver.exe -h
```

将profile.json文件中的TeamServerIP修改为你的vps地址

```json
{
  "Banner": "3.2",
  "TeamServerIP": "192.168.1.4",
  "TeamServerPort": "8880",
  "Password": "123456",
  "StagerPort": "4050",
  "Telegram_Token": "",
  "Telegram_chat_ID": "",
  "Fork": true,
  "Route": "www",
  "AesKey": "QWERt_CSDMAHUATW",
  "Process64": "C:\\windows\\system32\\notepad.exe",
  "Process86": "C:\\Windows\\SysWOW64\\notepad.exe",
  "WebServers": [],
  "listeners": [],
  "rdiShellcode32": "",
  "rdiShellcode64": ""
}
```

## 开始：

```bash
Teamserver.exe -c profile.json
```

控制端（目前只支持windows）

## 添加监听器

攻击->监听器->添加，选择payload，

## Windows

[demo](https://private-user-images.githubusercontent.com/89376703/305162512-771c2e88-afd8-493d-a575-7e10149837dd.mp4)


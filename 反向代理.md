## 使用

ReverseProxy->Socks5

需要在vps上打开8000和6722端口（端口不限），8000是反向反向链接端口，6722是Socks5端口，[开启反向代理服务](https://github.com/INotGreen/XiebroC2/blob/main/Image/image-20240317225040142.png)

### proxychains

```bash
vim /etc/proxychains4.conf
socks5 192.168.31.81 6722
```

### proxifier

[显示代理成功（此处192.168.31.81是地址） vps)](https://github.com/INotGreen/XiebroC2/blob/main/Image/image-20240317225244712.png)

[反向代理](https://private-user-images.githubusercontent.com/89376703/340113321-efe48833-3045-480b-8112-0da1997a978c.mp4)

xiebroC2 has a built-in reverse proxy function to build multiple proxy chains in the intranet

## Use

ReverseProxy->Socks5

You need to open ports 8000 and 6722 on the vps (ports are not limited), 8000 is the reverse backlink port, 6722 is the Socks5 port, [Open reverse proxy service](https://github.com/INotGreen/XiebroC2/blob/main/Image/image-20240317225040142.png)

### proxychains

```bash
vim /etc/proxychains4.conf
socks5 192.168.31.81 6722
```

### proxifier

[Show proxy success (here 192.168.31.81 is the address of vps)](https://github.com/INotGreen/XiebroC2/blob/main/Image/image-20240317225244712.png)



 [ReverseProxy](https://private-user-images.githubusercontent.com/89376703/340113321-efe48833-3045-480b-8112-0da1997a978c.mp4)


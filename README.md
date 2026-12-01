# Remote access to a Debian desktop behind NAT

[Русский](README.ru.md)

Reach the shell and current X11 desktop of a Debian 13 workstation behind NAT from your laptop. The workstation opens an SSH tunnel to your VPS. No router port mapping is needed.

**[Step-by-step setup](docs/setup.md)**

| Machine | Configuration files |
|---|---|
| Workstation | [SSH tunnel and x11vnc services, SSH client settings](workstation/) |
| VPS | [OpenSSH settings and tunnel account permissions](vps/) |
| Laptop | [SSH client settings for access through the VPS](laptop/) |

Graphical access requires the user to be logged into an Xorg session on the workstation.

**Verified on Debian 13:** SSH login through the VPS, TCP forwarding, manual reconnection and tunnel account restrictions. Automatic recovery after a link loss, cold boot and X11 screen delivery still require a workstation test.

[Engineering walkthrough on Habr](https://habr.com/ru/companies/cloud4y/articles/1084574/) · [MIT](LICENSE)

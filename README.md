# Remote access to a Debian desktop behind NAT

[Русский](README.ru.md)

The workstation opens an outbound SSH connection to your VPS. From your laptop you can reach its shell and the existing X11 desktop through the VPS. The router needs no port mapping. Based on [our engineering walkthrough on Habr](https://habr.com/ru/companies/cloud4y/articles/1084574/).

## Machines and ports

| Machine | Files | Listeners used here |
|---|---|---|
| Debian 13 workstation behind NAT | [workstation/](workstation/) | SSH on 22 locally reachable from the workstation, x11vnc on 127.0.0.1:5900 |
| Debian 13 VPS with a public address | [vps/](vps/) | Public SSH port (443 in the example), reverse forward on 127.0.0.1:44443 |
| Laptop with an OpenSSH client and VNC viewer | [laptop/](laptop/) | 127.0.0.1:5900 while connected |

Copy the relevant directory to each machine. Commands that refer to these files assume the repository root as the working directory. Examples use ordinary Linux login names. The address 203.0.113.10 is reserved for documentation.

## 1. Prepare keys and access

You need console or administrative access to the VPS and local access to the workstation (at the keyboard or over a trusted LAN). On a fresh Debian VPS, use the provider console to install OpenSSH if needed. Note the actual public SSH port.

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo ss -ltnp
```

**Laptop key.** Use an existing personal SSH key. If you have none, run the following on the laptop, accept the suggested location and set a passphrase. Transfer only the public line from the .pub file.

```bash
ssh-keygen -t ed25519
```

Log in as the ordinary VPS operator (vpsadmin in the example) via console and as the desktop user on the workstation via console or LAN. If the VPS has only root, create the ordinary login from the console first (e.g. `sudo adduser vpsadmin`). In **each of these two accounts**, run the commands below without sudo. In the editor append the laptop public key as one complete line, once, preserving existing entries. The separate tunnel account is configured later.

```bash
install -d -m 700 ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
sensible-editor ~/.ssh/authorized_keys
```

From the laptop, verify key-based access to the ordinary VPS account before continuing. Substitute your address, login and actual port (22 in this example). Verify the host fingerprint against the trusted VPS console. Use -i if your laptop key is stored in a custom location.

```bash
ssh -o PreferredAuthentications=publickey -p 22 vpsadmin@203.0.113.10
```

On the workstation, log in as the desktop user. Install the packages and start the local SSH server. Create a separate key for the unattended tunnel. Use a new filename and keep the private key on this machine.

```bash
sudo apt update
sudo apt install openssh-server autossh x11vnc
sudo systemctl enable --now ssh
install -d -m 700 ~/.ssh
ssh-keygen -t ed25519 -N '' -f ~/.ssh/cloud4u-tunnel
```

Transfer only the public file `cloud4u-tunnel.pub` to the VPS operator. On the VPS create a new dedicated account called `tunnel`. Keep the public key ready for step 2. Install it after the account restrictions are active.

```bash
sudo adduser --disabled-password --gecos "" tunnel
sudo install -d -m 700 -o tunnel -g tunnel /home/tunnel/.ssh
```

## 2. Configure the VPS

Keep the existing administrator session open. Use a working SSH port on the VPS. The article uses 443/TCP. If 22 or another allowed port already works, enter it in both client examples. Only use 443 if it is available, reachable through the host and provider firewall, and actually served by SSH. An HTTPS listener cannot share this socket directly. With ssh.socket activation, verify the actual listening socket.

Install the global keepalive settings and the account-specific policy. In the main sshd_config, verify the global Debian Include for sshd_config.d is active. Append the two lines below together, once, at the end of the main file. Match all ends any preceding user-specific condition. If an earlier matching rule already sets the same option for tunnel, its value takes precedence. Resolve such conflicts and check the effective values before installing the key.

```bash
sudo install -m 644 vps/10-cloud4u-alive.conf /etc/ssh/sshd_config.d/10-cloud4u-alive.conf
sudo install -m 644 vps/tunnel-user.conf /etc/ssh/cloud4u-tunnel-user.conf
sudoedit /etc/ssh/sshd_config
```

```text
Match all
    Include /etc/ssh/cloud4u-tunnel-user.conf
```

```bash
sudo /usr/sbin/sshd -t
sudo /usr/sbin/sshd -T -C user=tunnel,host=localhost,addr=127.0.0.1 |
  grep -E '^(authenticationmethods|maxsessions|allowtcpforwarding|permitlisten|gatewayports|allowstreamlocalforwarding|clientaliveinterval|clientalivecountmax) '
```

Expect publickey, maxsessions 0, remote TCP forwarding only, permitlisten 127.0.0.1:44443, gatewayports no, stream-local forwarding no, and keepalive values 30 and 3. For policies conditional on a source address, run the check with the real connection attributes as well. After checks pass, reload SSH and verify normal administrator access from a second terminal. Use a separate operator account for this login.

```bash
sudo systemctl reload ssh
```

After checking the new admin session, install the transferred public key. Run this in the directory containing the public key. This writes the new tunnel account’s first authorized_keys file.

```bash
sudo install -m 600 -o tunnel -g tunnel cloud4u-tunnel.pub /home/tunnel/.ssh/authorized_keys
```

## 3. Start the SSH tunnel

On the workstation merge [the SSH entry](workstation/ssh-config.example) into the desktop user’s ~/.ssh/config, before a general Host * block. Preserve existing entries. Substitute the VPS address and SSH port. The unit reads this user’s configuration and key.

Pin the VPS host key before starting the unattended service. Obtain the public host key from /etc/ssh/ssh_host_ed25519_key.pub via the trusted VPS console and record it in the desktop user’s ~/.ssh/known_hosts. For port 443 the entry has the form below. For the default port 22 use the plain hostname or IP. Replace the entire sample key with the real public key.

```text
[203.0.113.10]:443 ssh-ed25519 BASE64_PUBLIC_HOST_KEY
```

First run the client in the foreground. It should remain connected without an interactive shell. On the VPS confirm a listener on 127.0.0.1:44443 using the operator account. Stop the foreground client with Ctrl+C before starting the service so the port is available.

```bash
ssh -NT c4u-relay-tunnel
```

```bash
ss -ltn 'sport = :44443'
```

On the workstation install and start the unit from the desktop user’s shell. On the VPS check the listener again.

```bash
sudo install -m 644 workstation/reverse-ssh@.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now "reverse-ssh@$(id -un).service"
```

## 4. Share the current X11 desktop

In a terminal **inside the workstation graphical session**, check the session type. It must be x11. Sign in to an Xorg session if needed. This setup uses the desktop of the logged-in user. After a cold boot the SSH tunnel can come up before graphical login. The login screen and a Wayland desktop are outside the scope of this configuration.

```bash
echo "$XDG_SESSION_TYPE"
install -d -m 700 ~/.vnc
x11vnc -storepasswd
chmod 600 ~/.vnc/passwd
sudo install -m 644 workstation/x11vnc@.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now "x11vnc@$(id -un).service"
ss -ltn 'sport = :5900'
```

Accept the default password file ~/.vnc/passwd. Expect the IPv4 listener at 127.0.0.1:5900. If it is absent, inspect the unit journal and verify the desktop user can access the X display.

The ss output confirms only the listener. With -find, x11vnc may wait until a viewer connects to locate the display. In the workstation’s graphical terminal, run the following as the user named in the service instance and leave that window open.

```bash
echo "$DISPLAY"
x11vnc -finddpy
printf '%s\n' Cloud4U-X11-check
```

## 5. Connect from the laptop

Merge [the two host entries](laptop/ssh-config.example) into ~/.ssh/config before Host *. Replace vpsadmin, desktopuser, the VPS address and port. Check for conflicting host aliases. If the laptop key is in a non-default path, specify IdentityFile in the relevant host block. Keep the interactive SSH session open. Verify both host fingerprints on first connection against the known VPS and workstation keys. On each machine its fingerprint is available with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`.

```bash
ssh home
```

In a second laptop terminal start TigerVNC Viewer (Debian package tigervnc-viewer). Double colon specifies a TCP port in this viewer.

```bash
xtigervncviewer 127.0.0.1::5900
```

Enter the VNC password. The check passes when the viewer shows the terminal left open on the workstation with the text Cloud4U-X11-check. If laptop port 5900 is in use, change only the left-hand endpoint in LocalForward to 127.0.0.1:5901 and use ::5901 in the viewer.

## Verification and troubleshooting

1. **Tunnel.** Check the reverse listener on the VPS, then open ssh home. A running service alone does not demonstrate that the workstation SSH server answers.
2. **Account policy.** From the workstation run the command below after confirming the tunnel works. The VPS must refuse the session channel. An authentication or host-key error is inconclusive. The test uses the same key and skips the forward already held by the service.
3. **Desktop.** Verify the screen in an X11 session. Check the local listener and the journal if VNC fails while SSH works.
4. **Recovery.** During a maintenance window on your own workstation, interrupt and restore the outbound link. Check that the VPS listener returns without starting the client manually, then open a fresh SSH and VNC session. After a reboot, check SSH before graphical login if the network and home directory are available. Then log in to Xorg, open a fresh marker window and confirm it appears in the viewer. Existing sessions may disconnect.

```bash
ssh -o ClearAllForwardings=yes c4u-relay-tunnel true
journalctl -b -u "reverse-ssh@$(id -un).service"
journalctl -b -u "x11vnc@$(id -un).service"
```

| Symptom | First check |
|---|---|
| Host key verification failed | known_hosts for the desktop user, matching the actual address and port |
| Remote port forwarding failed | Old session still holds 44443 or the bind address differs from PermitListen |
| SSH works, viewer fails | LocalForward on the laptop, active X11 login, password file and listener on the workstation |
| Connection unavailable after a link loss | Check the client and server keepalives. Detection, port release and retries take time |

## Scope and differences from the article

The tunnel account is restricted by sshd for all its keys. MaxSessions 0 prevents shell, command and subsystem sessions while preserving forwarding. The allowed TCP listening address is explicit on both sides. The client uses a dedicated key and verifies the VPS host key. The service instance name selects the local user. x11vnc uses a fixed IPv4 loopback port to match the client. These templates use the existing public SSH port of your choice. Firewall, root login policy and fail2ban remain operator settings for the entire VPS.

During preparation we exercised OpenSSH on Debian 13 in a loopback setup with test keys, local ports and a TCP test endpoint in place of VNC. We confirmed jump-host login, data delivery, manual reconnection, denial of command execution and of a different reverse port. Actual autossh/systemd recovery across a network outage, reboot and X11 screen delivery still require a workstation test.

[OpenSSH server settings](https://manpages.debian.org/trixie/openssh-server/sshd_config.5.en.html) · [x11vnc](https://manpages.debian.org/trixie/x11vnc/x11vnc.1.en.html) · [TigerVNC Viewer](https://manpages.debian.org/trixie/tigervnc-viewer/xtigervncviewer.1.en.html) · [MIT license](LICENSE)

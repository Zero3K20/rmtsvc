rmtsvc
==========
![Build](https://img.shields.io/badge/build-passing-brightgreen.svg)
![Environment](https://img.shields.io/badge/Windows-XP,%20Vista,%207,%208,%2010-yellow.svg)
![License](https://img.shields.io/github/license/hsluoyz/rmtsvc.svg)

rmtsvc is the abbreviation for **ReMoTe SerViCe**. It is a web-based remote desktop &amp; control service for Windows. [yycnet](http://bbs.pediy.com/member.php?u=106711) open-sourced the 2.5.2 code of rmtsvc at http://bbs.pediy.com/showthread.php?t=184683. The current version is **v3.0**.

rmtsvc supports **Windows XP and later (including Win7, Win8 and Win10)**. You can use your web browser to remotely control a Windows machine, including **remote desktop, command execution, process monitoring**, etc.

## Build

* Open `rmtsvc.sln` and build using **Visual Studio 2019** (or later), you should get the binary: `rmtsvc.exe`.

## Run

1. Put `example\rmtsvc.ini` in the same folder with `rmtsvc.exe`.
2. Double-click `rmtsvc.exe` to start it (a console window will appear). Alternatively, run `rmtsvc.exe -h` to start it with the console window hidden.
3. Launch your web browser to `http://127.0.0.1:777`, username is `abc`, password is `123`, log on the portal and do your stuff.

## Trusted HTTPS certificate

To use a Let's Encrypt certificate for `zero3k-local.privatedns.org`:

1. Point the hostname's public DNS A record to your public IP address and keep
   it updated if the IP changes. Remove any incorrect AAAA record. Let's
   Encrypt must be able to reach this machine over the internet; a private DNS
   record or LAN-only address is not sufficient for HTTP-01 validation.
2. Allow and forward public TCP port 80 to the rmtsvc machine's TCP port 80.
   The temporary ACME listener must be able to bind port 80 during issuance
   and renewal, so no other local service may occupy it. Allow and forward TCP
   port 443 as well for HTTPS access. The machine also needs outbound HTTPS
   access to Let's Encrypt.
3. In `rmtsvc.ini` next to `rmtsvc.exe`, replace the existing `webs` line
   and add the `acme` line:

   ```ini
   webs port=443 ssl_enabled=true
   acme domain=zero3k-local.privatedns.org,zero3k.privatedns.org
   ```

   Keep your `user` configuration, but replace the example credentials before
   exposing the service. Limit access with a firewall or VPN where possible:
   this service provides remote control of the machine.
4. Restart rmtsvc and open either hostname over HTTPS. The certificate covers
   both names, not an IP address or another local name. Check the certificate
   in the browser; do not bypass certificate warnings.

Both names must independently resolve to this machine and pass HTTP-01
validation; the issued certificate covers both names. rmtsvc saves the
certificate and keys next to the executable and attempts
renewal before expiry; keep the two `rmtsvc_acme*.key` files private and
ensure the program can write to that directory. If issuance fails, it can
fall back to a self-signed certificate. Check the `[ACME]` and `[websvr]`
messages, DNS, firewall and port forwarding, then restart after correcting
the problem. `sets log=rmtsvc.log loglevel=INFO` enables a log file.

Do not use `staging=true` for a browser-trusted certificate. When switching
from staging or changing the domain list, stop rmtsvc and move the old
`rmtsvc_acme.crt` and `rmtsvc_acme.key` out of the executable directory
before restarting: the existing certificate check only checks expiry. Keep
the account key private. If public port 80 cannot be routed to this machine,
HTTP-01 cannot work with this setup; a separately configured reverse proxy
or certificate service with DNS validation is needed instead.

## Auto-start at login

To have rmtsvc start automatically when you log in to Windows, run:

```
rmtsvc.exe -i
```

This adds a startup registry entry (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`) so rmtsvc launches hidden (no console window) on login. To remove the startup entry, run:

```
rmtsvc.exe -u
```

## Download

If you don't want to build the binary by yourself, the prebuilt binaries can always be found here:
https://github.com/Zero3K20/rmtsvc/releases

## License

rmtsvc is published under [**The MIT License (MIT)**](http://opensource.org/licenses/MIT).

## Contact

* hsluoyz@gmail.com

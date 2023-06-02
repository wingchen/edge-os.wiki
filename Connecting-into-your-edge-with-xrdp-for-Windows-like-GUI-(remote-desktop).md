EdgeOS connects to edges via `SSH` protocol. This also means that whatever we can do with `SSH`, we can most likely achieve with EdgeOS too. This includes connecting to edges with remote desktop protocol, after you do tunnel the ports with ssh.

## XRDP

Since most of the robotics or edge projects are done on dabien-based OS like ubuntu. Let's use an ubuntu edge as an example here.

For an ubuntu box to support something like remote desktop, you will need to install xrdp first. Use the following command to install xrdp:

```
sudo apt install xrdp
```

After installation, you can check if xrdp is running with:

```
sudo systemctl status xrdp
```

Once your xrdp is running successfully, you are ready to connect in from remote.

## Tunneling ports

Next, connect to your edge like it's shown at [Connecting into your edge via SSH](https://github.com/wingchen/edge-os/wiki/Connecting-into-your-edge-via-SSH). You will see an UI like this below.

1. fill in the user name for ssh connection
2. fill in the port you wish to tunnel to, the default port for xrdp is `3389`
3. copy and run the command on your terminal

![tunneling_1](https://github.com/wingchen/edge-os/assets/798321/c96c77bd-5f89-4083-ad1f-931715122666)

```
ssh -L 3389:localhost:3389 wingchen@5ldj0v.edgeos.sailoi.com -p 15153
```

Your local port `3389` is connected to your edge port `3389`. You are ready to use a remote desktop software for connections.

## Connect it via Connect on Linux

I usually use [GNOME connections](https://gitlab.gnome.org/GNOME/connections) here. Please feel free to use anything you prefer.

Connect to `localhost:3389` in your remote desktop client:
![tunneling_2](https://github.com/wingchen/edge-os/assets/798321/4fecd998-8bf0-48e6-8fc9-449c57dc7624)

If all good, you will see the UI soon after.
![tunneling_3](https://github.com/wingchen/edge-os/assets/798321/2344b9e1-a55a-40d9-9ebc-a42b018d2ef8)

**NOTE: You might need to use a different user to log into remote desktop UI in some systems. Some systems simply do not like tunneling and doing rdp at the same time with the same user.**
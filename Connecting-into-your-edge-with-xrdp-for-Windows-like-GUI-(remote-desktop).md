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



## Connect it via Connect on Linux

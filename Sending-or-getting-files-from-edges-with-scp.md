Since `scp` is based on the Secure Shell (SSH) protocol. We can easily transfer files or folder with EdgeOS once the ssh is connected.

First please refer to [Connecting into your edge via SSH](https://github.com/wingchen/edge-os/wiki/Connecting-into-your-edge-via-SSH) to trigger the ssh connection.

![scp](https://github.com/wingchen/edge-os/assets/798321/5c037ec3-5e57-459b-8133-5774057c6dec)

## Copy the local files/folders to a remote edge

Once the connection is established, copy and modify the scp command below. Let's say that you are to transfer a local folder to a remote edge device:

```
scp -rp -P 2663 /your/source/path wingchen@nykwmx.edgeos.sailoi.com:/your/destination/path
```

1. Replace the source folder with the folder you are to transfer, exp: `/your/source/path` -> `_build/prod/release/edge_os_cloud`.
2. Replace the destination folder with the folder you want to place at, exp: `/your/destination/path` -> `/opt/edgeos/`

The command could end up looking like this:

```
scp -rp -P 2663 _build/prod/release/edge_os_cloud wingchen@nykwmx.edgeos.sailoi.com:/opt/edgeos/
```

Run it in your terminal, it will copy the entire local folder `_build/prod/release/edge_os_cloud` to `/opt/edgeos/`. The full path after transfer will look like `/opt/edgeos/edge_os_cloud`.

## Download files/folders from a remote edge to local

To download files/folders from a remote edge to your local computer is as easy swapping the order of the connection to the edge device in the command.

For example, let's say that you would like to download the log folder at a remote edge to your local computer. You can use something like:

```
scp -rp -P 2663 wingchen@nykwmx.edgeos.sailoi.com:/var/logs/edge_os_logs /home/wingchen/
```

For more information, please refer to `scp` docs. The folder `edge_os_logs` will be copied down to `/home/wingchen/edge_os_logs` after the command.

Please note that, just like SSH, you can use the same port/server url combination for 1 `scp` command. The port/server url combination resource cannot be shared.
To be honest, you don't really need to do this part yourself. 

Since the [cloud url on the edge side](https://github.com/wingchen/edge-os/blob/main/cloud/lib/edge_os_cloud_web/controllers/install_controller.ex#L82) is configured automatically with the EdgeOS cloud env var `PHX_HOST` from the server side, you can simply follow [Getting an edge connected to your team, or updating a connected edge](https://github.com/wingchen/edge-os/wiki/Getting-an-edge-connected-to-your-team,-or-updating-a-connected-edge) and use the binaries released in [https://github.com/wingchen/edge-os/releases](https://github.com/wingchen/edge-os/releases) in your environments.

## But updated my edge code and I want to use it!

Alright, in this case, there are 2 ways you can do to use the binaries you built yourself:

1. Swapping out binaries in edges directly
2. Update the path edge downloads the daemon code

### Swapping out binaries in edges directly

If you already get an edge hooked up to your cloud, you can simply swap out existing binary you built yourself at `/opt/edge-os-edge/edgeos_edge`, and do `sudo systemctl restart edgeos`.

If there is nothing wrong with your code, the edge daemon will function as expected from your code.

### Update the path edge downloads the daemon code

The path to download the edge binaries are [also specified from the cloud code](https://github.com/wingchen/edge-os/blob/main/cloud/lib/edge_os_cloud_web/controllers/install_controller.ex#L53). 

If you want your users to download from your build, you can simply update the code from the cloud, and make a new release.
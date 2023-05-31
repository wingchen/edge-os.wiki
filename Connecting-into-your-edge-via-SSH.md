Ssh-ing into the edge is done via the `Edges` part of the menu:

![ssh-1](https://github.com/wingchen/edge-os/assets/798321/9d9b2a90-25ab-4601-beb2-7c701901a367)

## Start ssh connections

As long as the edge is connected to EdgeOS, you are able to use the `>_` button to start the connection:

![ssh-2](https://github.com/wingchen/edge-os/assets/798321/83d51817-1586-488b-94c8-35d170bdce2f)

## Trigger ssh connections

As soon as the ssh connection is triggered, EdgeOS will try to establish a 2 way TCP connection between the edge's port 22 and a cloud server port in EdgeOS. The port numbers and server names are decided randomly at the moment, and the combination can only be used once for security reasons. The same combination allows only 1 ssh connection.

As soon as the 2 way connection is established, the UI below is presented for connection details:

![ssh-3](https://github.com/wingchen/edge-os/assets/798321/a8aa0443-3d96-4745-93fb-2331320df763)

You can optionally input your user name in the text field, EdgeOS will fill in your user name so you only need to copy and paste the ssh command into your terminal to ssh in. 

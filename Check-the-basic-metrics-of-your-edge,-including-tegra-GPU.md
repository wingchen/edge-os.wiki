# Edge Metrics

EdgeOS daemon uploads basic system metrics to the cloud very 20 mins. This helps trouble-shooting resource leak issues if you are running some long-running services on you edge.

To get to the metrics of your edge:

1. Go to the `Edges` part on the menu.
2. Use the metrics button to go view the metrics.

![metrics_1](https://github.com/wingchen/edge-os/assets/798321/f4c245a7-4c3a-4b6b-b8d3-9f66ae4c84b0)

You will find CPU, Memory, Disk, Temperature, and Process Count metrics over time in the given range on UI.

![metrics_2](https://github.com/wingchen/edge-os/assets/798321/69f54d13-0b92-4618-8d3f-3ab4db7beecf)

# GPU Metrics

EdgeOS logs your GPU usage too. However, the only system it supports now is NVIDIA Tegra, like TK1, TX1, TX2, AGX, or Orin.

Once you are using any of the systems above, not only you will find the GPU session populated in the metrics UI, the GPU temperature is also presented in the Temperature session.

![metrics_3](https://github.com/wingchen/edge-os/assets/798321/9bc58092-ef0b-4d19-a534-b814246c6a5c)
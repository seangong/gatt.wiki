这是 gatt 库的分片判断问题，不是是真正的坏包。
在 /gatt/linux/hci.g 中，代码没有区分 HCI ACL 首片和续片，就要求 a.b 至少包含 4 字节 L2CAP Header。续片本来不带这个 Header，最后一片只有 3 字节是合法情况；当前代码会错误丢弃它，进而导致上层 L2CAP 重组一直等待。

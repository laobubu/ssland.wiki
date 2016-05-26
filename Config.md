使用文本编辑器修改配置文件 config.py

多数的配置项都有注释，以下为一些额外的备注：

## SS_EXEC 和 SS_CONF

`SS_EXEC` 为 Shadowsocks 的启动命令。

例如你的启动命令为 `sudo ssserver -c /etc/ss.conf -d start`，那么就使用 `["sudo", "ssserver", "-c", "/etc/ss.conf"]`。注意里面不包含 `-d start` 这两个参数，因为 SSLand 在启动的时候会自己添上它的。

`SS_CONF` 为 Shadowsocks 的配置文件路径。

请确保这个配置文件可以被 SSLand 程序修改，而且是启动 Shadowsocks 时使用的配置文件。在启动 SSLand 之前，此文件必须存在。以下为一个例子，在 8051 端口开启了一个 Shadowsocks，密码为 `password` ：

```json
{
    "server": "0.0.0.0",
    "port_password": {
        "8051": "password"
    },
    "timeout": 300,
    "method": "aes-256-cfb",
    "workers": 4,
    "fast_open": true
}
```

## 安全问题

将 `USER_SALT` 字符串内容修改得独一无二。此字符串用于用户密码的哈希计算。

将 `WEB_PORT` 修改为其他端口，不管怎样都不建议使用默认的 8080 端口。

修改用户端口的生成方式 `user_port`。用户端口号使用此公式生成。

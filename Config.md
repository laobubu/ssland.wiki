## 向导

在 Linux 服务器上，可以使用向导程序 `./install.sh` 进行下列配置：

1. 安装必要的依赖。如果没有 Shadowsocks 则会安装一个 Python 版的 Shadowsocks。
2. （如果是第一次使用）配置一些基础选项，创建 SSLand 管理员账户，并保存。
3. 开启或关闭用于流量统计的 cronjob。
4. 开启或关闭 SSLand Web 服务器程序的自动启动功能。
5. 更新 Shadowsocks 配置，重新启动 Web 服务器程序。

## 配置文件 config.py

使用文本编辑器修改内容即可。多数的配置项都有注释，以下为一些额外的备注：

### SS_EXEC 和 SS_CONF

`SS_EXEC` 为 Shadowsocks 的启动命令。

例如你的启动命令为 `sudo ssserver -c /etc/ss.conf -d start`，那么就使用 `["sudo", "ssserver", "-c", "/etc/ss.conf"]`。注意里面不包含 `-d start` 这两个参数，因为 SSLand 在启动的时候会自己添上它的。

`SS_CONF` 为 Shadowsocks 的配置文件路径。请确保这个配置文件是启动 Shadowsocks 时使用的。

SSLand 如果没有找到配置文件，会自动创建一个，并默认使用 `aes-256-cfb` 加密方式。

以下为一个例子，使用 `aes-256-cfb` 加密方式，在 8051 端口开启了一个 Shadowsocks，密码为 `password` ：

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

### 其他注意点

将 `USER_SALT` 字符串内容修改得独一无二。此字符串用于用户密码的哈希计算。向导程序会自动生成。

将 `WEB_PORT` 修改为其他端口，不管怎样都不建议使用默认的 8080 端口。向导程序会询问用户。

修改用户端口的生成方式 `user_port`。用户端口号使用此公式生成。可以将其从 lambda 表达式改写为一个较复杂的函数。

如果当初采用的是 `git clone` 的方式下载的 SSLand，此时应创建一个提交。执行命令 `git commit -am "Config"` 即可。日后要更新 SSLand 时直接运行 `git pull` 即可。

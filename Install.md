## 最简单安装方式

假定你使用的是管理员权限运行以下指令。如果当前不是管理员账号，可以试着在每一个指令前面加上 `sudo `，例如 `sudo ls`。

### 第一步

确保服务器上已经安装 Python（≥2.7 或者 3.x）、pip。大多数 Linux 发行版都已经自带。

如果不确定是否已经安装，可以试着运行 `python -V` 和 `pip -V` 指令，若都显示出了版本号则表示已安装。

稍后的脚本会使用 pip 下载并安装 Python 版本的 Shadowsocks，因此如果有其他版本的服务端程序，请先停止（并删除）。

### 第二步

下载 SSLand 程序。*这个步骤不需要管理员权限。*

如果你已安装 git，可以运行以下指令。如果没有，则可以下载并解压[程序源码压缩包]。
```bash
git clone https://github.com/laobubu/ssland.git
```

[程序源码压缩包]: https://github.com/laobubu/ssland/archive/universal.zip

### 第三步

创建并编辑文件 `/etc/shadowsocks.json`，设置服务器的 IP 地址、加密方式等信息。

```json
{
    "server": "你的服务器IP地址",
    "port_password": {},
    "timeout": 300,
    "method": "aes-256-cfb"
}
```

### 第四步

使用 `cd 你的SSLand文件夹路径` 指令，进入程序所在文件夹，然后执行第一次运行时，需要的配置操作：

```
./tools/setup.sh
```

当询问是否创建管理员用户时，输入 `y` 并设置管理员用户的信息。

### 第五步

（可选）添加开机启动项，启动脚本为 `(cd 你的SSLand文件夹路径 && ./ssland.py -d start)`

记得设置 PATH 环境变量，以避免遇到 SSLand 自动启动了，而 Shadowsocks 没有启动的情况。

## 其他注意点

### Root Privilege

程序也可以在非 root 情况下安装，在开始运行 `setup.sh` 之前，只需要先：

1. 使用特权运行一次 `pip install -r requirements.txt`
2. 修改 `tools/common.sh`， 删除第四行（含有 `[ ! $EUID = 0 ]` 的那一行）
3. 确保当前账号有权限读取（不必写入） Shadowsocks 配置文件

### Upgrading

如果采用的是 `git clone` 的方式下载的 SSLand，日后要更新 SSLand 时直接运行以下脚本即可：

```bash
git pull
sudo pip install -r requirements.txt
```

如果是通过复制文件的方式下载的，则需要比对 `config.py` 是否发生了变化，手动修改之后，将其他文件覆盖。

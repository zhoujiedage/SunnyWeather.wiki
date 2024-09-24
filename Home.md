Welcome to the SunnyWeather wiki!
昨天晚上在新装的电脑上配置了AndroidStudio的环境分享几个关键的点：
# 1.科学上网服务器配置；
在 Linux 上搭建代理服务器，以支持 Windows 上的系统代理功能，你可以使用 Shadowsocks 作为代理软件。Shadowsocks是一个轻量级的代理工具，用于科学上网。以下是一个基本的步骤：
①. **安装 Shadowsocks:**
   使用适合你 Linux 发行版的包管理器来安装 Shadowsocks。以下是一些常见的包管理器命令：

   - **Ubuntu/Debian:**
     ```bash
     sudo apt-get update
     sudo apt-get install shadowsocks-libev
     ```
   or
   - **CentOS:**
     ```bash
     sudo yum install epel-release
     sudo yum install shadowsocks-libev
     ```
②. **编辑配置文件:**
   Shadowsocks 的配置文件通常在 `/etc/shadowsocks-libev/config.json`。

   ```bash
   sudo nano /etc/shadowsocks-libev/config.json
   ```

或者找到这个配置文件，用图形文本编辑器更改
sudo chmod -R 777 /etc/shadowsocks-libev/config.json
③. **配置 Shadowsocks:**
   修改配置文件以匹配你的需求。以下是一个简单而又成功的配置示例：

   ```json
   {
    "server": ["::","0.0.0.0"],
    "mode": "tcp_and_udp",
    "server_port": 8888,
    "local_port": 1080,
    "password": "88888888",
    "timeout": 86400,
    "method": "chacha20-ietf-poly1305"
}

   ```
然后把权限改回去
sudo chmod -R 600 /etc/shadowsocks-libev/config.json
sudo systemctl restart shadowsocks-libev
sudo systemctl stop shadowsocks-libev
要检查 Shadowsocks 是否设置为开机自启动，您需要查看系统的服务管理器配置（例如 systemd 在大多数现代 Linux 发行版中使用）。以下是检查和配置 Shadowsocks 开机自启动的方法：
使用 systemd 检查 Shadowsocks 开机自启动状态
	1. 检查 Shadowsocks 服务状态：

bash
复制代码
sudo systemctl status shadowsocks-libev

如果 Shadowsocks 已设置为开机自启动，您会看到 enabled 状态。
	2. 启用 Shadowsocks 开机自启动（如果尚未启用）：

bash
复制代码
sudo systemctl enable shadowsocks-libev
	3. 禁用 Shadowsocks 开机自启动（如果您不希望其开机自启动）：

bash
复制代码
sudo systemctl disable shadowsocks-libev
如果使用的是 UFW 防火墙，你可以运行以下命令开启必要的端口：
sudo ufw allow 8888/tcp
sudo ufw allow 8888/udp
不过有一些云服务运营商UFW 防火墙是关闭的，一般会有一套自己的防火墙规则，需要在云服务器的控制台添加相应的端口协议即可。
# 2.本地AndroidStudio代理模式的配置；
[vlog](https://youtu.be/75q3L9tKjuM)
# 3.clone项目以及本地仓库的构建，项目的更新以及提交步骤事项关键点。
当您要向共享的代码库提交代码时，在多人协作的情况下，建议您先拉取（pull）最新的代码到本地，然后再进行修改和提交。这样可以确保您的本地代码与远程代码库保持同步，避免可能出现的代码冲突。

以下是您可以遵循的一般步骤：

1. **拉取最新代码（pull）**：在提交自己的代码之前，先执行`git pull`命令从远程代码库拉取最新的代码到本地。这样可以将其他团队成员提交的代码同步到您的本地仓库。

   ```bash
   git pull origin main
   ```

   或者，如果您在特定的分支上工作，可以将`main`替换为您所在的分支名称。

2. **提交您的代码**：在本地完成您的修改后，使用`git add`将修改添加到暂存区，然后使用`git commit`提交您的修改。

   ```bash
   git add .
   git commit -m "Your commit message"
   ```

3. **推送您的代码（push）**：在提交代码之后，使用`git push`命令将您的修改推送到远程代码库。

   ```bash
   git push origin main
   ```

   同样，如果您在特定的分支上工作，需要将`main`替换为您所在的分支名称。

通过遵循这些步骤，您可以确保在多人协作的情况下有效地管理代码，并保持团队代码库的同步和协作。

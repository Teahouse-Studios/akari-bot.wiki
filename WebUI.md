WebUI 是可通过浏览器访问的机器人后台管理系统。

## 安装
此服务目前已预置在机器人项目中，无须额外安装。详见[自搭建指南#WebUI](https://github.com/Teahouse-Studios/akari-bot/wiki/%E8%87%AA%E6%90%AD%E5%BB%BA%E6%8C%87%E5%8D%97#WebUI)。

## 访问
在启动小可之后，你可以通过浏览器访问 `http://localhost:6485`（默认）来访问 WebUI。

### 自定义端口
在配置文件 `bot_web.toml` 修改 `web_port` 配置项来自定义端口号，设为 0 则禁用服务。

机器人默认监听的端口号为 6485，若此端口已被占用，将会尝试将端口号 +1 并重试，重试 100 次失败后将自动禁用。

### 忘记密码
前往 `assets/private/web` 目录，删除 `.password` 文件即可重置密码。

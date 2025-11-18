# Shadowsocks-libev 现代化一键安装脚本

这是一个用于在现代 Debian/Ubuntu 服务器（如 Ubuntu 20.04/22.04+）上一键安装和配置 `shadowsocks-libev` 的 Shell 脚本。

这个脚本是基于 Teddysun 的旧版 `shadowsocks-python` 脚本（[来自 https://github.com/sucong426/VPN] ）的理念，但为现代系统进行了完全重写。

## 脚本特性

* **使用现代组件:** 安装 `shadowsocks-libev` (C 语言实现)，而不是已停止维护的 `shadowsocks-python`。
* **使用系统包:** 通过 `apt` 包管理器安装，而不是从源码编译，更干净、更易于管理。
* **使用 Systemd:** 使用 `systemd` 作为服务管理器，取代了旧的 `init.d` 脚本，实现开机自启和稳定的服务管理。
* **配置防火墙:** 自动配置 `ufw` (Ubuntu 默认防火墙)，打开所需端口。
* **兼容性:** 专为 Ubuntu 20.04、Ubuntu 22.04 及更高版本设计。

## 使用方法

### 1. 下载脚本

```bash
# （这里假设你把脚本命名为 install-ss.sh）
wget -O install-ss.sh [你的脚本原始链接]

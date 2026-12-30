# HomeProxy

适用于 ImmortalWrt / OpenWrt（firewall4）的 LuCI 代理应用，基于 [sing-box](https://sing-box.sagernet.org/)，可同时作为透明代理客户端和代理服务端使用。

本仓库是 [immortalwrt/homeproxy](https://github.com/immortalwrt/homeproxy) 的 fork，在上游基础上增加了服务端指定出站节点等功能。

## 功能

- **客户端**：透明代理局域网和路由器自身的流量
  - 路由模式：大陆白名单（绕过中国大陆）、GFWList、仅代理中国大陆、全局、自定义路由
  - 代理模式：Redirect TCP、Redirect TCP + TProxy UDP、Redirect TCP + Tun UDP、Tun TCP/UDP
- **节点**：手动添加、导入分享链接、订阅（可定时更新）、URLTest 自动选择
- **服务端**：AnyTLS、HTTP、Hysteria、Hysteria2、Mixed、NaïveProxy、Shadowsocks、Socks、Trojan、Tuic、VLESS、VMess
- **访问控制**：按局域网设备、目标 IP 和域名列表控制是否代理

部分协议和选项取决于 sing-box 的编译选项，以及系统是否安装了相应的内核模块。

## 与上游的区别

- 每个服务端可以单独指定出站节点，不同的监听端口可走不同的节点
- 修复服务端的 UDP 回包被送进代理的问题
- 修复旧配置迁移时 DNS 规则的域名策略和返回码丢失的问题
- 修复勾选“禁用 TLS ALPN 认证”后服务端无法启动的问题

> [!NOTE]
> 以上改动已在本机通过模拟环境测试，尚未在路由器上完整验证。

## 安装

依赖：`sing-box`、`firewall4`、`kmod-nft-tproxy`、`ucode-mod-digest`。使用 Tun 模式还需要 `ip-full` 和 `kmod-tun`。

安装包可在 [Actions](https://github.com/netrivo/luci-app-homeproxy/actions) 页面的构建结果中下载（需要登录 GitHub）。传到路由器的 `/tmp` 后安装：

```sh
# 备份已有配置
cp /etc/config/homeproxy /root/homeproxy.bak

# 使用 opkg 的系统
opkg install /tmp/luci-app-homeproxy_*.ipk

# 使用 apk 的系统
apk add --allow-untrusted /tmp/luci-app-homeproxy_*.apk
```

安装后在 LuCI 的“服务 → HomeProxy”中配置。

本包与官方软件包同名，如果软件源中的版本号更高，升级时可能会被官方版本替换。

## 从外部接入并指定出站节点

让外部设备通过 DDNS 域名连回路由器，再按端口走不同的节点：

1. 确认宽带有公网 IPv4 或可入站的 IPv6，并另行配置 DDNS（本应用不包含 DDNS 功能）。
2. 在“节点设置”中添加节点。
3. 在“服务器设置”中启用服务，为每个端口添加一个服务端，勾选“启用”和“防火墙”，并选择“出站节点”。

   | 监听端口 | 出站节点 |
   |---|---|
   | 20001 | 节点 A |
   | 20002 | 节点 B |
   | 20003 | 跟随客户端设置（默认） |

4. 外部设备使用同一个 DDNS 域名，连接不同的端口。

指定出站节点后：

- 公网流量全部经该节点发出，不再按客户端的路由模式分流。
- 访问私有 IP 地址时直连，因此接入的设备可以访问家中内网。
- 节点不存在时拒绝连接，不会改走其他线路。
- 同一个 WireGuard 节点不要同时用于客户端和服务端。

> [!WARNING]
> 勾选“防火墙”会向公网开放端口。请务必设置认证：没有密码的 HTTP、Socks、Mixed 服务端会成为公开代理，任何人都可以借此访问你的内网。HTTP 和 Socks 不启用 TLS 时，密码以明文传输。

## 排查问题

日志可在 LuCI 的“服务状态”页查看，也可在路由器上查看：

| 文件 | 内容 |
|---|---|
| `/var/run/homeproxy/homeproxy.log` | 启动、配置生成和订阅更新 |
| `/var/run/homeproxy/sing-box-c.log` | 客户端 |
| `/var/run/homeproxy/sing-box-s.log` | 服务端 |

提交日志或配置前，请先删除其中的节点地址、密码和域名。

## 构建

在 OpenWrt 源码树中，将本仓库放到 `package/` 下：

```sh
make package/luci-app-homeproxy/compile V=s
```

也可以单独打包，需要 `fakeroot`、`po2lmo`，以及 `ipkg-build`（ipk）或 apk-tools v3（apk）：

```sh
fakeroot bash .github/build-ipk.sh ipk
```

代码结构和开发说明见 [CLAUDE.md](CLAUDE.md)。

## 分支

- `main`：本 fork 的版本，构建和使用以此为准
- `master`：与上游保持一致

## TODO

- Subscription page slow response with a large number of nodes
- Refactor nft rules
- Move ACL settings to a dedicated page
- Any other improvements

## 许可证

[GPL-2.0-only](LICENSE)，原项目版权归 ImmortalWrt.org 所有。

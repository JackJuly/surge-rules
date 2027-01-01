# Surge Rules

[URL 重写合集](modules/URL-Rewrite.sgmodule) 将 URL 拦截和跳转集中到一个可独立开关的模块中。安装这个模块即可使用重写功能。仓库另提供自定义 Proxy 域名、Apple、Claude 与 OpenAI 分流规则集。

## 安装 URL 重写合集

在 Surge 的模块管理中选择「从 URL 安装」，粘贴下面的地址并启用 **URL 重写合集**。

```text
https://raw.githubusercontent.com/JackJuly/surge-rules/main/modules/URL-Rewrite.sgmodule
```

Surge Mac 6.7 及以上也可以在终端运行以下命令，打开模块安装界面。

```sh
open 'surge:///install-module?url=https%3A%2F%2Fraw.githubusercontent.com%2FJackJuly%2Fsurge-rules%2Fmain%2Fmodules%2FURL-Rewrite.sgmodule'
```

### 从主配置迁移

1. 备份当前配置。若已启用旧版 `URL-Reject`、`HTTPS-Upgrade`、`Google-Redirect` 模块，先停用它们。
2. 在配置副本中移除已经迁入合集的 URL 重写行，保留其他自定义规则和后续配置段。如果所有重写都已迁入，可以连同空的 `[URL Rewrite]` 标题一起移除。模块地址无需写进 `[Rule]`。
3. 确认重写总开关和模块已开启。可用 `http://www.jd.com/` 检查 HTTP 升级。若浏览器自己先升级为 HTTPS，请在 Surge 的最近请求中核对实际命中情况。
4. 如果行为异常，关闭合集并恢复备份和原来的模块状态。模块中的重写优先于主配置中的重写。

| 类型 | 数量 | 行为 |
| --- | ---: | --- |
| 请求拦截 | 287 | 按 URL 匹配广告、统计等请求 |
| HTTP 升级 | 2 | 指定购物网站跳转到 HTTPS，保留路径和查询参数 |
| Google 跳转 | 1 | 指定地区域名跳转到 `www.google.com`，保留路径和查询参数 |
| 软件官网跳转 | 28 | 文件末尾保留为注释，默认关闭 |

模块仅包含 `[URL Rewrite]`。处理 HTTPS 需要请求经过 Surge 的 HTTP 引擎，且目标主机已在有效的 MITM 解密范围内。请按需限定解密范围。模块本身不添加解密主机、证书、脚本、节点或分流规则。

## 手动暂停 Claude（Surge Mac）

[ClaudePause](modules/ClaudePause.sgmodule) 是一个手动开关。**平时保持关闭，需要暂停时再启用。** 它内置了 [Claude.list](rules/Claude.list) 当前的 8 条域名后缀规则，安装后无需单独加载规则集，也无需修改主配置。

在 Surge 的模块管理中选择「从 URL 安装」，粘贴下方地址。若已安装同名本地版，请先停用旧版，只保留一个 `ClaudePause`。

```text
https://raw.githubusercontent.com/JackJuly/surge-rules/main/modules/ClaudePause.sgmodule
```

- **暂停访问**。在 `Personal` 分类中启用 `ClaudePause`。在规则模式下，[预匹配拒绝](https://manual.nssurge.com/policies/reject.html) 先于普通进程和域名规则生效。只要 Surge 能识别出目标域名，原本走代理的请求和虚拟机经 Surge 转发的请求也会被拦截。
- **恢复访问**。关闭模块并等待配置重载。若应用仍缓存了之前的 DNS 结果，稍后重试或重开应用。

模块不会主动断开已有连接，也不会在节点故障时自动开启。Surge 停止运行或流量绕过 Surge 时，模块无法拦截请求。

## 自定义 Proxy 域名

[Proxy.list](rules/Proxy.list) 仅含域名匹配条件，保留了 `DOMAIN` 精确匹配与 `DOMAIN-SUFFIX` 后缀匹配的区别。应用进程规则、IP 规则及其他订阅继续由主配置管理。

在已有的 `[Rule]` 里加入一行，最后的 `Proxy` 指向本机同名策略或策略组。

```ini
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/Proxy.list,Proxy,update-interval=86400
```

先放必须优先的拒绝规则、指定出口的进程规则和域名例外，再放这条引用。规则集里包括 `stripe.com` 后缀，如果某个子域名需要其他策略，记得把该例外放在前面。确认资源加载成功后，只移除主配置中已迁入清单、同样匹配到 `Proxy` 的域名行。其余 `RULE-SET` 引用照常保留。

## Apple 分流

在主配置的 `[Rule]` 中，用下面两行替换原有的 Apple、Siri、Podcasts 和 Apple News 同策略规则。保留先于 Apple 的进程和域名例外，按需把 `Apple` 换成本机已有的策略名。

```ini
DOMAIN,time.apple.com,DIRECT
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/Apple.list,Apple,update-interval=86400
```

- [Apple.list](rules/Apple.list) 共 1,616 条。`apple.com` 后缀已覆盖 Apple News 的两个主机名，也会覆盖 `time.apple.com`，所以时间同步直连必须写在上方。不要再重复加载以下三份上游文件。
- 合并保留了 Siri 设置扩展、Podcasts 的 macOS 进程路径，以及 `apple-relay.cloudflare.com`、`apple-relay.fastly-edge.com` 和 `cp4.cloudflare.com` 三个精确匹配。13 条 IPv4 和 IPv6 网段规则均带 `no-resolve`，不会为了检查 IP 单独触发 DNS 查询。
- 本表与上游全量版一样，也会匹配 `akadns.net`、`digicert.com` 等共享域名和 `trustd`、`Music`、`TV` 等进程，覆盖范围超出 Apple 自有域名。需要单独处理的请求应在引用前匹配。
- 此文件由本地规则和 blackmatrix7/ios_rule_script 的 [Apple.list](https://github.com/blackmatrix7/ios_rule_script/blob/0b6897dc17e0c513d25449c935a9694818e32f0c/rule/Surge/Apple/Apple.list)、[Apple_All.list](https://github.com/blackmatrix7/ios_rule_script/blob/0b6897dc17e0c513d25449c935a9694818e32f0c/rule/Surge/Apple/Apple_All.list)、[AppleNews.list](https://github.com/blackmatrix7/ios_rule_script/blob/0b6897dc17e0c513d25449c935a9694818e32f0c/rule/Surge/AppleNews/AppleNews.list) 合并去重。它是一次合并的快照，Surge 定期刷新本仓库的版本。该规则集沿用上游的 [GPL v2 许可](LICENSES/Apple-GPL-2.0.txt)。

## Claude 和 OpenAI 分流

[Claude.list](rules/Claude.list) 和 [OpenAI.list](rules/OpenAI.list) 分别包含 8 条和 4 条域名后缀规则。按需选用，把引用行放到主配置已有的 `[Rule]` 中，并将 `Claude`、`OpenAI` 换成本机已有的策略名。

```ini
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/Claude.list,Claude,update-interval=86400
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/OpenAI.list,OpenAI,update-interval=86400
```

具体例外应排在适用的规则集前，`FINAL` 放在最后。已有相同本地规则时，无需重复订阅。需要固定出口的关键规则可以继续保留在本机。域名清单不保证覆盖服务用到的所有第三方地址。

## 更新

主分支地址跟随 `main` 的内容。发布后，在 Surge 中刷新相应资源。`update-interval=86400` 仅指定远程规则集的检查间隔为 24 小时。模块更新单独管理。如需锁定某次审核过的版本，将地址中的 `main` 替换成对应的完整提交哈希。

[Surge 模块文档](https://manual.nssurge.com/profile/module.html) · [URL Rewrite](https://manual.nssurge.com/http/url-rewrite.html) · [RULE-SET](https://manual.nssurge.com/rules/ruleset.html) · [URL Scheme](https://manual.nssurge.com/tools/url-scheme.html)

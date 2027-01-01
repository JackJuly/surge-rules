# Surge Rules

[URL 重写合集](modules/URL-Rewrite.sgmodule) 将 URL 拦截和跳转集中到一个可独立开关的模块中。安装这个模块即可使用重写功能。仓库还提供两个可选的域名规则集。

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

## 可选域名分流

[Claude.list](rules/Claude.list) 和 [OpenAI.list](rules/OpenAI.list) 分别包含 8 条和 4 条域名后缀规则。按需选用，把引用行放到主配置已有的 `[Rule]` 中，并将 `Claude`、`OpenAI` 换成本机已有的策略名。

```ini
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/Claude.list,Claude,update-interval=86400
RULE-SET,https://raw.githubusercontent.com/JackJuly/surge-rules/main/rules/OpenAI.list,OpenAI,update-interval=86400
```

具体例外应排在适用的规则集前，`FINAL` 放在最后。已有相同本地规则时，无需重复订阅。需要固定出口的关键规则可以继续保留在本机。域名清单不保证覆盖服务用到的所有第三方地址。

## 更新

主分支地址跟随 `main` 的内容。发布后，在 Surge 中刷新相应资源。`update-interval=86400` 仅指定远程规则集的检查间隔为 24 小时。模块更新单独管理。如需锁定某次审核过的版本，将地址中的 `main` 替换成对应的完整提交哈希。

[Surge 模块文档](https://manual.nssurge.com/profile/module.html) · [URL Rewrite](https://manual.nssurge.com/http/url-rewrite.html) · [RULE-SET](https://manual.nssurge.com/rules/ruleset.html) · [URL Scheme](https://manual.nssurge.com/tools/url-scheme.html)

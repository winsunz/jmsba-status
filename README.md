# JustMySocks 入口状态与测速说明

[![JustMySocks 入口状态](https://status.jmsba.com/badge.svg)](https://jmsba.com/status/)

上面徽章是上海探针的实时结果：每 10 分钟检测一次 6 个官方入口，显示当前可用数与更新时间。点徽章看 [入口状态页](https://jmsba.com/status/)（含近 30 天可用率日历与事件记录），或到 [JMS吧首页](https://jmsba.com/) 测你自己网络下最快的入口。

JustMySocks 官网经常打不开，多半不是账号问题，而是入口域名被拦。官方入口一共 6 个，账号互通，哪个能打开用哪个：

| 入口 | 说明 |
| --- | --- |
| justmysocks.net | 主站，国内经常打不开 |
| justmysocks1.net | 镜像 1 |
| justmysocks2.net | 镜像 2 |
| justmysocks3.net | 镜像 3，国内通常可直连 |
| justmysocks5.net | 镜像 5 |
| justmysocks6.net | 镜像 6，国内通常可直连 |

（没有 4 号；同名的 .com 站点不是官方，不要在上面付款。）

不用一个个试：[JMS吧](https://jmsba.com/) 首页有入口实时测速（上海线路实测 + 测你自己的网络），测完直接进能打开的入口。入口说明详见 [官网打不开？镜像入口说明](https://jmsba.com/help/mirror/)。

## Clash 排障速查

- **导入订阅**：官网后台复制订阅链接，Clash Verge 里「订阅 → 新建」粘贴导入，先直导、别用第三方订阅转换（有泄露风险）。步骤见 [Clash / Mihomo 配置](https://jmsba.com/help/clash/)。
- **节点全红**：先关代理更新订阅，再换节点组测速；还红就检查订阅是否过期、流量是否用完。排查清单见 [连不上 / 节点全红排查](https://jmsba.com/help/troubleshoot/)。
- **订阅更新失败**：多半是更新时走了代理或入口被拦，关掉代理、换一个能打开的入口重新复制订阅链接再导入。

## 更多

- 套餐怎么选、优惠码与退款、付款续费：[老用户指南](https://jmsba.com/help/)
- 优惠码 `JMS9272283`：公开的 5.2% 循环出账折扣（非独家码），结账时填入并点 Validate Code 生效，说明见 [套餐选择](https://jmsba.com/help/plans/)
- 本站为非官方老用户指南，入口与价格以官网为准。

## 备用发布页

主站打不开时，下面任意一个都能看到同样的入口状态与测速：

- jmsba.pages.dev
- jmsba.netlify.app
- jmsba.codeberg.page
- jmsba.gitlab.io

## 引用实时徽章

把下面这行贴进你的仓库 README 或博客，就能显示 JustMySocks 入口实时可用数：

```markdown
[![JustMySocks 入口状态](https://status.jmsba.com/badge.svg)](https://jmsba.com/status/)
```

# Snowbae · Loon

[主配置原文](https://raw.githubusercontent.com/snowbae/loon-config/main/Snowbae-Loon.conf) · [修改记录](https://github.com/snowbae/loon-config/commits/main/Snowbae-Loon.conf)

这份公开配置定义了分流规则和策略组。节点、订阅凭据、证书及私钥留在设备上。请勿将从手机导出的完整配置提交到本仓库。

## 接入与更新

1. 先在设备上私下备份可用配置，保留原文件以便切回。
2. 在 Loon 中使用上面的主配置原文地址。已有带节点和证书的配置若支持修改来源，可直接更换来源。全新导入的配置需要在设备上单独配置节点和证书。
3. 选择「每隔 48 小时更新」，关闭「全覆盖更新」。确认来源指向本仓库，并检查节点数量、证书状态、策略组及分流后再切换。没有可用节点时请勿启用。
4. 自定义规则与策略组应在本仓库维护。只在手机修改这些项目，下次更新仍可能丢失。

## 分流

| 流量 | 首选 | 备用 |
| --- | --- | --- |
| YouTube、GitHub | vless-reality | 新加坡 |
| Telegram、开发工具 | vless-reality | 日本 |
| 通用代理 | vless-reality | 新加坡、香港 |
| 谷歌服务 | 新加坡 | 日本 |
| 海外 AI | 美国 | 可手选新加坡或日本 |
| 千问、豆包、DeepSeek、Kimi | 直连 | — |

首选节点的名称须匹配 `^vless-reality$`。地区组按节点名称筛选。使用前请检查组成员和当前选项。

## 上游资源

主配置基于 [奶思 fmz200](https://github.com/fmz200/wool_scripts/tree/main/Loon) 并引用 [Blackmatrix7](https://github.com/blackmatrix7/ios_rule_script/tree/master/rule/Loon) 的规则。Loon 按各资源的更新设置获取规则、插件和远程脚本。主配置的更新周期与这些资源各自的更新周期相互独立。

仓库保留自己的策略映射，不整份覆盖上游模板。新增规则源、插件或脚本需先审查再加入。使用第三方脚本或 HTTPS 解密前，请确认来源和匹配范围。

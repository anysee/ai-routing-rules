# AI 分流规则 · AI Routing Rules

将 OpenAI（ChatGPT、Codex、Sora）和 Anthropic（Claude、Claude Code）的相关连接交给指定策略组。适用于 Mihomo（Clash.Meta）及使用该内核的 Clash Verge Rev。

[规则文件](rule/ai.yaml) 使用 `payload` 格式，需要在主配置中以 `behavior: classical` 引用。

> **旧订阅迁移**
>
> 仓库和规则文件均已更名，旧路径已删除。请将规则提供者的 `url` 改为下方的新地址。若配置中指定了 `path`，可同步改成 `./rule/ai.yaml`。保留原来的 `ai` 标识和策略组，重新加载配置并刷新规则集。
>
> `https://raw.githubusercontent.com/anysee/ai-routing-rules/main/rule/ai.yaml`

## 匹配范围

Claude 部分参考 [Net.Coffee 分流清单](https://ip.net.coffee/claude/site.html)，默认将登录、身份验证、遥测和客服等共享服务交给与 AI 主站相同的策略组。其他应用访问这些域名时也会命中。如果希望这些连接使用同一个出口，请在策略组中选择固定节点。

规则集共 53 条，按以下顺序匹配。具体域名覆盖范围还取决于本机的 GeoSite 数据。

| 类型 | 数量 | 匹配内容 |
| --- | ---: | --- |
| 精确域名和域名后缀 | 44 | 主站、API、CDN、语音、认证、遥测和第三方组件 |
| 关键词 | 3 | `datadog`、`sentry`、`sift` |
| IP 网段和 ASN | 4 | Net.Coffee 列出的 `160.79.104.0/21`、`2607:6bc0::/32`、AS399358，以及 Anthropic 公布的 `153.61.224.0/22` |
| GeoSite | 2 | `anthropic` 和 `openai` |

IP 规则都带 `no-resolve`，仅在已知目标 IP 时匹配，不会为这些规则额外解析域名。ASN 的范围可能大于列出的三个网段。

系统校时仍按主配置中的其他规则处理。这里没有启用 Net.Coffee 列出的可选 `category-ntp` 兜底。

## 使用前

1. 在客户端选择 **规则模式（Rule）**。可同时开启 TUN。全局代理模式会跳过分流规则。
2. 将示例中的 `🤖 AI服务` 换成已有策略组名称。若订阅已占用 `ai`，请同时修改提供者名称和 `RULE-SET` 中的名称。
3. 确保 Mihomo 可以加载包含 `anthropic` 和 `openai` 的 GeoSite 数据以及 ASN 数据库。

## 使用方式

### 普通 Mihomo 主配置

将下面的片段合并到主配置中，保留原有提供者和规则。把 `RULE-SET` 放在需要优先执行的例外规则之后、通用分流和 `MATCH` 之前。

```yaml
rule-providers:
  ai:
    type: http
    behavior: classical
    format: yaml
    path: ./rule/ai.yaml
    url: https://raw.githubusercontent.com/anysee/ai-routing-rules/main/rule/ai.yaml
    interval: 86400

rules:
  - RULE-SET,ai,🤖 AI服务
  # 其他通用规则放在后面
```

### Clash Verge Rev 全局扩展配置与脚本

全局扩展会应用到多个订阅。请确保每个订阅都有对应的策略组。下面的脚本将 AI 规则放在首位，并去掉完全相同的重复项。如果需要优先执行例外规则，请调整插入位置。

全局扩展配置只写规则提供者。请勿在这里添加 `rules` 列表，以免整体替换订阅的原有规则。规则排序交给扩展脚本处理。更多细节见 [Clash Verge Rev 扩展配置文档](https://github.com/clash-verge-rev/clash-verge-rev.github.io/blob/main/docs/guide/extend.md) 和 [全局扩展脚本文档](https://github.com/clash-verge-rev/clash-verge-rev.github.io/blob/main/docs/guide/script.md)。

将以下 YAML 合并到**全局扩展配置**中。

```yaml
rule-providers:
  ai:
    type: http
    behavior: classical
    format: yaml
    url: https://raw.githubusercontent.com/anysee/ai-routing-rules/main/rule/ai.yaml
    interval: 86400
```

将以下 JavaScript 放入**全局扩展脚本**。如果已有 `main` 函数，将规则插入逻辑合并到现有函数中。

```javascript
const aiRule = "RULE-SET,ai,🤖 AI服务";

function main(config) {
  const rules = Array.isArray(config["rules"]) ? config["rules"] : [];
  config["rules"] = [aiRule].concat(rules.filter((rule) => rule !== aiRule));
  return config;
}
```

## 共享服务与登录验证

- 登录、语音和验证服务包括 Auth0、LiveKit、Arkose、`maps.googleapis.com` 及 Persona 的 `withpersona.com`、`frompersona.com`。
- 遥测与客服包括 Datadog、Sentry、Sift、Statsig、Intercom 和 `cdn.usefathom.com`。

如果登录时还需要让 hCaptcha 或 Cloudflare 验证走同一策略组，可将以下两条可选规则加入主配置的 `rules`，放在通用规则之前。其他网站使用相同验证服务时也会受影响。

```yaml
- DOMAIN-SUFFIX,hcaptcha.com,🤖 AI服务
- DOMAIN,challenges.cloudflare.com,🤖 AI服务
```

## 检查分流结果

刷新规则提供者 `ai` 后，在客户端的连接记录或日志中查看匹配规则和实际策略组。

| 目标 | 预期结果 |
| --- | --- |
| `api.anthropic.com`、`ws.chatgpt.com`、`oaistatsig.com` | 命中 `RuleSet(ai)` |
| `maps.googleapis.com`、`api.withpersona.com`、`cdn.usefathom.com` | 命中 `RuleSet(ai)` |
| `time.apple.com`、`ntp.aliyun.com` | 由其他规则处理 |

如果结果不符，检查运行模式、规则顺序、提供者更新时间和 GeoSite 加载日志。示例中的 `interval: 86400` 表示每 24 小时更新一次规则文件，GeoSite 和 ASN 数据由内核另行管理。

## 维护参考

- [Mihomo 路由规则与 no-resolve](https://wiki.metacubex.one/config/rules/)
- [Claude Code 网络要求](https://code.claude.com/docs/en/network-config#network-access-requirements) · [Anthropic 入站 IP 网段](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)
- [OpenAI 网络要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)
- MetaCubeX GeoSite 清单 · [Anthropic](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/anthropic.yaml) · [OpenAI](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/openai.yaml)

## 说明

本项目由社区维护，仅供学习与研究。请自行核对规则、代理能力及相关服务条款。使用本规则集无法保证服务可用性、连接质量或账户状态。

## 致谢

本项目参考了 Net.Coffee 的以下资料。

- [Claude Code 域名分流规则大全 - 域名列表配置](https://ip.net.coffee/claude/site.html)
- [Claude Code 稳定使用指南 - 减少风控 - 配置优化](https://ip.net.coffee/claude/claudecode.html)

感谢资料作者整理域名与配置背景。OpenAI、Anthropic、Claude 及相关商标归其各自权利人所有；本项目与上述公司和 Net.Coffee 均无关联。

## License

本项目采用 [MIT License](LICENSE)。

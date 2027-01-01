# AI 分流规则

将 OpenAI、ChatGPT、Sora、Anthropic、Claude 和 Claude Code 的相关连接交给指定策略组。适用于 Mihomo（Clash.Meta）及使用该内核的 Clash Verge Rev。

[规则文件](rule/claude/claude-code-routing.yaml) 使用 `payload` 格式，需要在主配置中以 `behavior: classical` 引用。已有订阅可沿用原链接，刷新规则集即可。

## 匹配范围

规则集按以下顺序匹配，共 39 条。任一条命中后，Mihomo 使用主配置中 `RULE-SET` 指定的策略组。

| 类型 | 数量 | 匹配内容 |
| --- | ---: | --- |
| 域名和域名后缀 | 33 | 核心服务、登录、静态资源及部分语音和 CDN 域名 |
| IP 网段和 ASN | 4 | Anthropic 公布的三个入站网段及 AS399358 |
| GeoSite | 2 | `anthropic` 和 `openai`，具体域名取决于本机数据库 |

- 去掉了 `openai`、`datadog`、`sentry` 和 `sift` 关键词匹配。共享服务只保留部分明确的主机或子域，例如 `anthropic.auth0.com` 和 `chatgpt.livekit.cloud`。GeoSite 仍可能包含第三方端点。
- 移除了 `category-ntp`。系统校时流量继续按主配置中的其他规则处理。本规则集不指定它直连或走代理。
- IP 规则都带 `no-resolve`，仅在已知目标 IP 时匹配，不会为这些规则额外解析域名。ASN 的范围可能大于列出的三个网段。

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
    path: ./rule/claude/claude-code-routing.yaml
    url: https://raw.githubusercontent.com/anysee/claude-code-routing/main/rule/claude/claude-code-routing.yaml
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
    url: https://raw.githubusercontent.com/anysee/claude-code-routing/main/rule/claude/claude-code-routing.yaml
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

## 登录与身份验证

hCaptcha、Cloudflare 验证、Persona、Google Maps 和 Intercom 也服务于其他网站，默认不为它们添加整站分流。如果遇到登录或验证失败，先查看连接日志。确认需要同一出口时，可按需将下列规则放到主配置的 `rules` 中，排在通用规则之前。

```yaml
# 仅启用实际需要的条目。其他网站访问相同域名时也会受影响。
- DOMAIN-SUFFIX,hcaptcha.com,🤖 AI服务
- DOMAIN,challenges.cloudflare.com,🤖 AI服务
- DOMAIN-SUFFIX,withpersona.com,🤖 AI服务
- DOMAIN-SUFFIX,frompersona.com,🤖 AI服务
```

## 检查分流结果

刷新规则提供者 `ai` 后，在客户端的连接记录或日志中查看匹配规则和实际策略组。

| 目标 | 预期结果 |
| --- | --- |
| `api.anthropic.com`、`ws.chatgpt.com`、`oaistatsig.com` | 命中 `RuleSet(ai)` |
| `time.apple.com`、`ntp.aliyun.com`、`maps.googleapis.com` | 由其他规则处理 |

如果结果不符，检查运行模式、规则顺序、提供者更新时间和 GeoSite 加载日志。示例中的 `interval: 86400` 表示每 24 小时更新一次规则文件，GeoSite 和 ASN 数据由内核另行管理。

## 维护参考

- [Mihomo 路由规则与 no-resolve](https://wiki.metacubex.one/config/rules/)
- [Claude Code 网络要求](https://code.claude.com/docs/en/network-config#network-access-requirements) · [Anthropic 入站 IP 网段](https://platform.claude.com/docs/en/api/ip-addresses#inbound-ip-addresses)
- [OpenAI 网络要求](https://help.openai.com/en/articles/9247338-network-recommendations-for-chatgpt-errors-on-web-and-apps)
- MetaCubeX GeoSite 清单 · [Anthropic](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/anthropic.yaml) · [OpenAI](https://github.com/MetaCubeX/meta-rules-dat/blob/meta/geo/geosite/openai.yaml)

## 说明

本项目由社区维护，仅供学习与研究。请自行核对规则、代理能力及相关服务条款。使用本规则集无法保证服务可用性、连接质量或账户状态。

## 致谢

早期版本参考了 Net.Coffee 的以下资料。

- [Claude Code 域名分流规则大全 - 域名列表配置](https://ip.net.coffee/claude/site.html)
- [Claude Code 稳定使用指南 - 减少风控 - 配置优化](https://ip.net.coffee/claude/claudecode.html)

感谢资料作者整理域名与配置背景。OpenAI、Anthropic、Claude 及相关商标归其各自权利人所有；本项目与上述公司和 Net.Coffee 均无关联。

## License

本项目采用 [MIT License](LICENSE)。

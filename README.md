# SubStore 客户端模板与规则

本仓库保存可公开的 SubStore 客户端模板、共享分流策略和规则产物，不保存节点、订阅 URL 或凭据。

## 客户端模板

- `templates/routing-policy.json`：所有客户端的唯一分流策略源；
- `templates/sing-box.json`：要求 sing-box `1.14.0` 及以上的运行时模板；
- `templates/egern.json`：Egern 原生 Profile 模板；
- `templates/sing-box-transform.js`：sing-box 渲染器；
- `templates/egern-transform.js`：Egern 渲染器；
- `templates/transform.test.cjs`：两个客户端的本地转换测试。

SubStore 通过 GitHub Raw 读取 JSON 模板和分流策略，每个客户端的 Script Operator 使用 `link` 模式读取自己的渲染器。修改模板只在本仓库维护，不向基础设施仓库复制第二份。

sing-box 渲染器支持 Script Operator 参数 `profile=no-adblock`。该 profile 复用同一份模板、节点、策略组和分流策略，只在渲染时移除 `geosite-adblock` 规则集；未传参数时保持默认去广告行为。

### 可选公司内网接入

sing-box 渲染器另有可选参数 `workAccessFile` 和 `intranet`。`workAccessFile` 引用调用方私有配置生成的 SubStore File；权威输入由调用方私有仓维护，地址/凭据不进本公开仓。提供该 File 时默认按普通模式渲染（等同 `intranet=off`），`intranet=on` 启用内网模式。`intranet=on` 但未提供 `workAccessFile` 时渲染失败；未提供 `workAccessFile` 时输出与旧版完全一致。普通模式和内网模式由同一渲染器生成，本仓库只保存通用生成逻辑和示例值。

私有 File 的字段契约（字段名固定，值由使用方填写）：

- `office_networks`：办公室物理网卡所在的 IPv4 网段；渲染成 Wi-Fi 与以太网两条分别匹配的 OR 条件。
- `company.ip_cidr`、`company.domain`、`company.domain_suffix`：公司内网 IPv4、域名和私有域名后缀；`company.dns`：公司 DNS 地址。
- `projects[]`：每项包含 `name`、`ip_cidr`、`domain`、`domain_suffix`、`dns`；项目 DNS 与路由固定使用 `mac`，不随公司出口 selector 切换。
- `tailscale`：sing-box `tailscale` endpoint 对象，至少包含 `type`、`tag`、`hostname`、`state_directory`、`system_interface`；`mac` 和 `backup` 的 `detour` 由渲染器设为它的 `tag`。
- `mac`、`backup`：两个 sing-box 出站对象，包含 `type`、`tag` 及各自协议字段；渲染器生成默认 `mac`、可切到 `backup` 的“公司远程出口” selector。

普通模式只在 DNS 规则最前加入公司私有 `domain_suffix` 的办公室本地解析规则和非办公室拒绝规则，其余公司域名保持公共解析。内网模式再生成 Tailscale endpoint、公司主备出口 selector、项目/公司 DNS 与业务路由，并把公司和项目的 IPv4 `ip_cidr` 从 TUN `route_exclude_address` 中精确扣除；TUN 自身网段保护和 MotionPro 网关等其余排除保持不变。

Egern 的 `auto_update.url` 由线上 SubStore File 的私有 Script Operator 参数 `autoUpdateUrl` 注入；本公开仓库只保存注入逻辑和测试占位值，不保存实际分享 URL。

共享分组采用“业务策略 → 稳定出口 → 协议节点”两级选择结构。业务策略完整保留；所有手动选择组（默认代理、业务分流、VPS 管理与漏网之鱼）都保留直连选项，默认选择不变；DMIT Pro、DMIT EB、ISIF JP、VIRCS 家宽和自建家宽在 sing-box 中均为手选 selector，DMIT Pro、DMIT EB 和 ISIF JP 默认 VLESS。Egern 的三个普通线路组也使用手动选择，VIRCS 家宽组使用 auto_test（60 秒间隔、100 ms 容差）。QQPW 家宽已移除。原“美国家宽”改名为“VIRCS家宽”。
`💬 LINUX DO` 位于 AI 分组下一位，覆盖 `linux.do` 及其子域，默认使用 `🚀 默认代理`。

`美国银行` 使用共享策略里的域名后缀，默认经 `🏠 AaITR-Verizo自建`，可选择 DMIT Pro、DMIT EB 或直连。域名参考 [bank-us.list](https://github.com/HenryChiao/the_clash_ruleset/blob/main/The_Location_rule-set/Bank_rule-set/bank-us.list) 和 [FDIC BankFind](https://banks.data.fdic.gov/bankfind-suite/bankfind.html)，并覆盖 [Discover 网上银行](https://www.discover.com/online-banking/)。

`🏠 AaITR-Verizo自建` 是 sing-box 和 Egern 中 AI 与 Palantir 的默认线路。传入私有 File 参数 `residentialFile` 后，VIRCS 和自建家宽分组使用该文件提供的链式出站。文件是以策略组名称为键、Shadowsocks 出站数组为值的对象。数组顺序决定组内首选。sing-box 的 `detour` 指向普通线路组，Egern 的 `prev_hop` 指向对应普通线路的 VLESS 节点。凭据由调用方在私有 File 中提供。
美国与亚太 VPS 管理流量使用独立策略组，分别默认经 DMIT Pro 和 ISIF JP 中转，并保留手动直连选项。
公司新加坡 VPS 使用独立管理策略组，默认直连，可手动切换到 ISIF JP、DMIT Pro 或 DMIT EB。

普通节点和旧家宽中转入口来自同一个 SubStore Collection。Egern 输出使用原生 `proxies`、`policy_groups` 和 `rules`。Hy2 的端口范围及证书 pin 归节点输入。sing-box 移除转换器多余的单端口字段，Egern 显式保留原始节点的证书 SHA-256 pin。

sing-box 客户端保留 IPv4/IPv6 双栈 TUN，并按物理默认接口是否具有 `2000::/3` 地址处理本地解析范围：无公网 IPv6 时，AAAA/HTTPS 返回空的 `NOERROR` 响应，规则模式下来自 TUN 的国内字面量 IPv6 在 sniff 前快速拒绝；direct/global 模式保持原语义。`default_interface_address` 反映平台报告的默认接口，源码不保证自动排除 TUN；目前只能确认 SFM 的 direct dial 绑定 `en0`，真 IPv6 网络恢复行为仍需在 macOS 客户端实测。该处理基于已确认存在绕过系统 DNS 的字面量 IPv6，不把具体应用调用链写成确定根因。

TUN 的 `route_exclude_address` 继续排除 `10.0.0.0/8`、`192.168.0.0/16` 与 `172.16.0.0/12` 的其余地址，但从后者精确扣除 TUN 自用的 `172.19.0.0/30`。这样 `172.19.0.2` 虚拟 DNS 不会因整段私网排除而绕过 TUN，同时不改变其他 RFC 1918 地址的原有排除行为。

学校 MotionPro VPN 网关 `cvpn.cupl.edu.cn` 的 IPv4 地址也作为单主机加入 TUN 排除，避免网关连接先进入 SFM、再被 MotionPro 的主机路由切换到物理网络。具体地址以模板为准；学校更换网关地址时需同步调整。默认和无去广告订阅共用此设置，Egern 不受影响。

规则模式下，除 local DNS scope 和显式 foreign 例外之外，本应使用 FakeIP 的域名对 HTTPS 查询统一返回 `NOERROR` NODATA，A/AAAA 继续使用 FakeIP。这样会放弃 HTTPS/SVCB 首包中的地址 hint、ECH 和 H3 提示，避免真实地址绕过 FakeIP、路由和 selector；后续连接仍可通过实际应用协议自行协商。Apple、Anthropic/AI 和其他代理域名使用同一规则，不维护单域名补丁；Apple selector 仍默认直连但可切代理。相关 Apple 服务与真实 IPv6 网络仍需在 macOS 客户端实测。

本地 DNS 使用内置 `type: local` 系统解析，不再固定单个上游 DNS 地址；系统 DNS 的可用性由客户端运行环境负责。模板首部的 `.local` 后缀规则将查询交给系统 local，不写具体公司域名或 IP，优先于模式规则、FakeIP 与公网 IPv6 空响应；完整默认输出仍保留原广告拒绝规则的优先级。

FakeIP IPv4 保持 `198.18.0.0/15`，IPv6 使用 RFC 5180 benchmarking 段 `2001:2::/48`；TUN 接口地址仍是 `fdfe:dcba:9876::1/126`，两者用途不同。IANA 将 `2001:2::/48` 标记为 globally reachable=false，但 Chromium 138 的 IPAddressSpace 映射把它视为 public，可避免 `fc00::/7` FakeIP 触发 Electron/Chromium Private Network Access。其他应用自己的 SSRF 或 special-use 地址检查不在本修复保证范围。sing-box 会在 FakeIP 元数据网段变化时重置 FakeIP store，不要求删除整个 `cache.db`；客户端更新后仍需重连 SFM，并完全退出重开 Electron 应用以清理系统和应用 DNS 缓存。

## 验证与发布

模板、分流策略或渲染器变更，在本仓库执行一次：

```sh
node templates/transform.test.cjs
```

该测试已解析模板/策略 JSON 并执行两个渲染器，无需另外运行 JSON 解析和 `node --check`。纯文档改动只检查内容与差异。测试使用固定节点和模拟 YAML 接口，不能证明真实订阅凭据、SubStore YAML 输出或客户端运行正常。

只有修改 `scripts/build-rules.mjs`、`rules/sources.json` 或构建工作流时，才需要对应规则构建验证；普通模板变更不下载和重建规则。构建器/规则源变更使用工作流锁定的 sing-box 执行 `node scripts/build-rules.mjs` 后运行上述测试。构建本身的异常输入、格式和二进制校验继续保留。

推送会改变线上通过 GitHub Raw 拉取的输入，按用户已授权的发布范围执行。发布后通过 SubStore 验证实际受影响输出；运行字段变化还需目标客户端加载检查。输入和环境未变时不重复检查。

## HaGeZi Pro

- 上游：[HaGeZi DNS Blocklists](https://github.com/hagezi/dns-blocklists)
- 源格式：[HaGeZi Pro Adblock](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/pro.txt)
- sing-box 产物：`rules/hagezi-pro.srs`
- Egern 产物：`rules/egern/hagezi-pro.yaml`
- 转换器：sing-box `1.13.14`
- 调度：每日 04:23 UTC，也支持手动运行

工作流下载官方源，拒绝异常缩小的输入，校验锁定版本的 sing-box 压缩包，并从同一份 HaGeZi Pro 内容生成 SRS 与 Egern 原生 YAML 规则。

## 路由规则

`rules/sources.json` 记录 sing-box SRS 上游。工作流使用 sing-box 反编译这些 SRS，再生成 `rules/egern/*.yaml`。两个客户端使用相同规则内容，只保留格式与执行策略差异。

`rules/sources.json` 只是格式转换的产物清单，不保存策略组、分流去向或规则顺序。

远程规则使用 `raw.githubusercontent.com` 原始地址。MetaCubeX 的 `sing` 与本仓库的 `main` 分支有意保留，以维持每日规则构建；不额外增加自动改写 commit SHA 的逻辑。仓库测试负责约束 canonical URL、客户端字段和生成结构，每次自动构建产物则由 Git 提交记录实际版本。远程规则集下载使用顶层共享 `http_clients`（`tag: rule-set`，经 `🚀 默认代理`）与 `route.default_http_client`，各 rule-set 不再逐项写 `download_detour`。

Egern 原生保留 `domain_regex` 等受支持字段。如果上游出现未支持的规则字段，构建会直接失败，不会静默丢弃。

不要手工编辑生成产物。HaGeZi 源内容使用 [GPL-3.0](https://github.com/hagezi/dns-blocklists/blob/main/LICENSE)；其他规则来源见 `rules/sources.json`，规则内容与误拦反馈仍以上游项目为准。

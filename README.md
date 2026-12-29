# 分流规则与通用配置

这里提供可直接下载的规则和无节点模板。规则每天检查更新，已导入的配置按 24 小时的间隔刷新规则集。分组、检测网址或 DNS 有变化时，需要重新导入配置。

- Shadowrocket [外出模板](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/shadowrocket/away.conf) 将 Gemini、Claude 和其他海外 AI 分开。请先添加自己的节点。
- Shadowrocket [公司模板](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/shadowrocket/company.conf) 只代理 [Gemini 清单](rules/gemini.list) 中的七个精确域名。Google 登录、其他公共接口和公司内网保持直连。
- Surge [公司模板](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/surge/company.conf) 仅代理上述七个域名，优先用美国 Smart 组，新加坡组备用。请按[配置说明](configs/surge/README.md)添加本地节点并指定加密 DNS 出口。域名清单已写入模板，更新时需重新导入。
- [ShellCrash 模板](configs/sing-box/shellcrash.json) 供 sing-box 合并共享规则。没有节点、订阅或管理接口，请勿直接覆盖路由器配置。

外出版直接引用[外出 Gemini 清单](rules/away/gemini.list)，包含共享域名、Google 登录和 Gemini 子域名。旧版需重新导入一次 `away.conf`，此后清单每天刷新。[其他 AI 清单](rules/away/) 可单独使用。其他规则见 [Shadowrocket 清单](rules/)、[sing-box 规则](rules/sing-box/) 和 [第三方来源](rules/third-party/sources.json)。

## 规则维护

配置只放在 [Shadowrocket](configs/shadowrocket/)、[sing-box](configs/sing-box/) 和 [Surge](configs/surge/) 子目录中。Surge 另提供可选的 Tailscale 家庭子网路由片段。

仍从 `configs/` 顶层下载模板的设备需要更新地址。Shadowrocket 请改用上方的外出或公司模板，ShellCrash 的同步脚本请改用 [sing-box 模板](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/sing-box/shellcrash.json)。已导入的本地配置可以继续使用，`rules/` 下的规则集地址不变。

- 自定义域名维护在 `rules/` 顶层的 `.list` 文件。对应的 `rules/sing-box/` 和 `rules/away/` 文件由生成器更新。
- 第三方规则的来源和分流目标见 [sources.json](rules/third-party/sources.json)。自动任务检查上游、更新快照并测试两种格式。
- `configs/` 下的模板均不含节点。手动维护时，请先完成生成和测试，再将源文件和对应产物一起提交。请勿上传个人订阅、节点或设备配置。

## Shadowrocket 更新与核对

Antigravity CLI 使用的 `daily-cloudcode-pa.googleapis.com` 和 `aicode.googleapis.com` 已加入共享的 [Gemini 清单](rules/gemini.list)。家庭版和外出版刷新规则集后，这两个域名也会走「✨ Gemini」。公司版重新导入完整的 `company.conf` 可移除旧的重复规则，并保留七个域名的代理 DNS 设置。

在「代理分组 → ✨ Gemini」选择「🔄 Gemini 自动切换」。外出和公司模板都优先在美国节点之间切换，美国不可用时再用新加坡备选。Gemini 按名称排除了实测有地区限制的「新加坡01」和「新加坡02」。Claude 和其他海外 AI 的策略保持不变。请重新导入完整配置以更新策略组。两地均不可用时停止出站。自动检测只检查 Gemini 网页连通性。若 CLI 仍提示地区受限，在「👆 Gemini 手选节点」选好线路，再将「✨ Gemini」切到手选组，重新发起对话验证。

共享规则和 Claude 域名分别计划在北京时间每天 04:23 和 04:53 检查。校验通过且内容有变化时，才会产生新的[公开提交](https://github.com/kangweihao0321/proxy-rules/commits/main/)。设备按各自的刷新间隔下载，更新时间可能不同。

在 Shadowrocket 的「配置」中点开文件右侧的详情，查看「规则集 URL」的下载进度。外出模板应为 51/51，公司模板应为 1/1。若下载失败，先核对当前配置里的规则地址。

设备应使用 `https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/` 下的固定地址。所有文件都可匿名下载，无需在设备里填写 GitHub 密钥。

## 来源与授权

第三方规则按原许可保留。转换包括提取域名和进程条件、规范化网段及生成 sing-box JSON。SynlenceAI 过滤国内直连域名，使用 RIPE RIS 的 AS20473 网段。[快照记录](rules/third-party/snapshot.json) 包含上游摘要与规则数量。

| 来源 | 许可 |
| --- | --- |
| [ACL4SSR](https://github.com/ACL4SSR/ACL4SSR) | [CC BY-SA 4.0](rules/third-party/ACL4SSR.LICENSE) |
| [Loyalsoldier](https://github.com/Loyalsoldier/surge-rules) | [GPL v3](rules/third-party/Loyalsoldier.LICENSE) |
| [blackmatrix7](https://github.com/blackmatrix7/ios_rule_script) | [GPL v2](rules/third-party/blackmatrix7.LICENSE) |
| [SynlenceLab](https://github.com/SynlenceLab/SynlenceRule) | [GPL v3](rules/third-party/SynlenceLab.LICENSE) |
| [V2Fly](https://github.com/v2fly/domain-list-community) | [许可文件](rules/third-party/V2Fly.LICENSE) |
| [DustinWin](https://github.com/DustinWin/ruleset_geodata/tree/sing-box-ruleset) | [GPL v3](rules/gateway/LICENSE) · [原始 SRS 和可编辑 JSON](rules/gateway/) |

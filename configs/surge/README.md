# Surge 配置

## 公司版（Mac 和 iPhone）

[下载 company.conf](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/surge/company.conf)。仅[清单中](../../rules/gemini.list)的七个 Google AI 域名走代理，并通过代理访问 Cloudflare 加密 DNS。公司内网、Google 登录、Claude 和其他网站直连，使用系统 DNS。公司版不启用 Tailscale。

1. 将模板保存为可编辑的本地副本，在 `[Proxy]` 中添加自己的节点。不要把含凭据的副本上传到公仓。
2. 为美国和新加坡各添加至少一个节点，名称中写明地区。选一个服务器地址为 IP 的节点，在名称前加 `DNS/`，例如 `DNS/美国01`。多个带此前缀的节点按配置顺序备用。这样连接 DNS 出口时无需先解析代理服务器的域名。
3. 检查「公司 DNS 出口」和两个 Smart 组都有节点，再启用规则模式。「✨ 公司 Gemini」默认先用美国组，美国不可用时切到新加坡组。需要固定节点时可切换到「公司 Gemini 手选」。
4. 在请求记录中检查 `gemini.google.com` 走「✨ 公司 Gemini」，`accounts.google.com` 和公司内网保持直连。

节点名称同时匹配美国和新加坡时，只能手选。名称为「新加坡01」「新加坡02」或以 `/新加坡01`、`/新加坡02` 结尾的节点已排除。域名和 DNS 设置都写在模板里，更新时请保留自己的节点，重新导入新模板。

## 家庭子网路由（独立片段）

[下载 home-subnet.dconf](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/surge/home-subnet.dconf) 可将 `172.16.50.0/24` 交给已配置的 `TAILSCALE` 策略。此片段只包含一条路由，现有订阅不会自动启用。

1. 在 Surge 中登录 Tailscale，确认家庭设备已通告这个网段，且管理后台已批准路由。网段不同的用户请修改下载的副本。
2. 将文件放在主配置同一目录。在已有的 `[Rule]` 中，将下面的引用放在内网直连规则之前。已包含相同路由时无需重复添加。

   ```ini
   #!include home-subnet.dconf
   ```

3. 检查 `skip-proxy` 和 `tun-excluded-routes`，确保没有绕过目标网段。若有覆盖它的更大网段，请拆分该网段，保留其他内网的直连设置。
4. 访问家庭设备，在 Surge 请求记录中核对策略为 `TAILSCALE`，并确认设备返回数据。

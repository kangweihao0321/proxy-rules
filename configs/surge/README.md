# Surge 家庭子网路由

[下载 home-subnet.dconf](https://raw.githubusercontent.com/kangweihao0321/proxy-rules/main/configs/surge/home-subnet.dconf) 可将 `172.16.50.0/24` 交给已配置的 `TAILSCALE` 策略。此片段只包含一条路由，现有订阅不会自动启用。

1. 在 Surge 中登录 Tailscale，确认家庭设备已通告这个网段，且管理后台已批准路由。网段不同的用户请修改下载的副本。
2. 将文件放在主配置同一目录。在已有的 `[Rule]` 中，将下面的引用放在内网直连规则之前。已包含相同路由时无需重复添加。

   ```ini
   #!include home-subnet.dconf
   ```

3. 检查 `skip-proxy` 和 `tun-excluded-routes`，确保没有绕过目标网段。若有覆盖它的更大网段，请拆分该网段，保留其他内网的直连设置。
4. 访问家庭设备，在 Surge 请求记录中核对策略为 `TAILSCALE`，并确认设备返回数据。

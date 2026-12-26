# DoorHub OTA 更新通道

本仓库仅包含 DoorHub 插件在线更新（OTA）所需的文件：更新清单与更新包。插件源码（OpenWrt C 守护进程、HA 集成等）不在此仓库。

## 文件

- `stable.json` / `beta.json`：更新清单，供路由器插件「通用设置 → 更新地址」使用
- `packages/doorhub-<版本>-rootfs.tar.gz`：更新包（根目录结构，含 `usr/`、`etc/init.d/`、`www/`；不含用户配置 `/etc/config/doorhub`）

## 更新地址

- 稳定版 / 测试版共用同一地址（插件里用「版本控制」切换）：
  `https://raw.githubusercontent.com/ChicLSJ/doorhub-ota/main`
- 国内访问可用 CDN 镜像：
  `https://cdn.jsdelivr.net/gh/ChicLSJ/doorhub-ota@main`

## 清单格式

```json
{
  "version": "1.0.1",
  "url": "https://raw.githubusercontent.com/ChicLSJ/doorhub-ota/main/packages/doorhub-1.0.1-rootfs.tar.gz",
  "sha256": "<更新包 SHA256>",
  "notes": "更新说明"
}
```

## 发版步骤

1. 构建插件并打包 `doorhub-<版本>-rootfs.tar.gz`（仅 usr/、etc/init.d/、www/，不含 etc/config）
2. 上传到 `packages/`，计算 sha256
3. 更新 `stable.json`（或 `beta.json`）的 version / url / sha256 / notes
4. 提交推送；路由器「检查更新」→「立即更新」即可（更新后自动重启服务）

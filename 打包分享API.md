# 文件打包分享 API 服务（含在线体验入口）

一个真正可运行的后端服务：选择打包范围 → 生成 zip 压缩包 → 生成公开下载入口与体验链接 → 返回下载信息、链接有效期、访问状态。非静态页面。

## 一、入口地址（公网，外部浏览器直接打开）

```
服务根地址：https://qmifz-2409-8a74-19b-a7f0-c148-8f7f-dbf9-e25e.run.pinggy-free.link
在线体验页：https://qmifz-2409-8a74-19b-a7f0-c148-8f7f-dbf9-e25e.run.pinggy-free.link/pack
```

- 打开「在线体验页」即可在浏览器里勾选文件/目录、填写包名与有效期，一键生成压缩包和下载链接。
- 地址由 pinggy 免费隧道提供，依赖本机服务与隧道进程存活；隧道断开或 60 分钟到期后地址变化/失效。
- 本机直连：`http://127.0.0.1:8765`

## 二、接口清单

| 方法 | 路径 | 说明 |
|---|---|---|
| GET | `/pack` | 在线体验页面（HTML），勾选打包范围 |
| GET | `/api/pack/list` | 可打包范围清单（工作区内文件/目录 + 桌面测算表） |
| POST | `/api/pack` | 生成压缩包与体验链接 |
| GET | `/download/{id}` | 下载压缩包（application/zip） |
| GET | `/api/pack/status/{id}` | 查询链接有效期与访问状态 |

## 三、调用方式与参数

### POST /api/pack — 生成压缩包

请求体 JSON：
```json
{
  "paths": ["API文档.md", "report_api.py"],
  "label": "体验资料包",
  "ttl": 3600
}
```

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `paths` | string[] | 是 | 打包范围，元素来自 `/api/pack/list` 的 `value`；支持文件与目录；禁止 `..` 路径穿越 |
| `label` | string | 否 | 压缩包名称（默认 package） |
| `ttl` | int | 否 | 有效期秒数，1~86400（默认 3600，最长 24 小时） |

### GET /download/{id} — 下载
浏览器直接打开或用 curl：
```bash
curl -O "https://.../download/c2aad63b79a7"
```

### GET /api/pack/status/{id} — 状态查询
```bash
curl "https://.../api/pack/status/c2aad63b79a7"
```

## 四、返回结果格式

统一信封：`{"code": 0, "message": "ok", "data": {...}}`；错误：`{"code": 非0, "message": "...", "data": null}`。

**POST /api/pack 的 data：**
```json
{
  "id": "c2aad63b79a7",
  "filename": "体验资料包.zip",
  "size_bytes": 9239,
  "sha256": "...",
  "manifest": [{"source": "API文档.md", "size": 1234}],
  "created_at": "2026-12-10 09:59:18",
  "expires_at": "2026-12-10 10:59:18",
  "ttl_seconds": 3600,
  "download_url": "https://.../download/c2aad63b79a7",
  "status_url": "https://.../api/pack/status/c2aad63b79a7"
}
```

**GET /api/pack/status/{id} 的 data：**
```json
{
  "exists": true,
  "state": "active",
  "id": "c2aad63b79a7",
  "filename": "体验资料包.zip",
  "size_bytes": 9239,
  "created_at": "...",
  "expires_at": "...",
  "remaining_seconds": 3598,
  "downloads": 1,
  "download_url": "https://.../download/c2aad63b79a7"
}
```

`state` 取值：`active`（有效）/ `expired`（已过期）/ `not_found`（不存在）。

## 五、运行 / 部署配置

```bash
# 本机运行（Python 3 标准库，无需第三方 Web 框架）
python report_api.py 8765

# 公网暴露（本次采用，免费无需账号）
ssh -p 443 -R0:127.0.0.1:8765 azer@free.pinggy.io
# 连接后打印 https://xxxx.run.pinggy-free.link 公网地址
```

安全配置：
- 打包范围限制在白名单根目录（`ALLOW_ROOTS`）内，路径穿越（含 `..`）被拒绝。
- 压缩包存于 `pack_store/`，注册表在内存中（进程重启则失效）。
- 有效期默认 1 小时、最长 24 小时；过期后 `/download/{id}` 返回 410。

生产建议：部署到自有服务器 + 固定域名 + HTTPS，注册表改用 Redis/数据库持久化，下载链接加鉴权。

## 六、错误处理

| 场景 | HTTP | 返回 code |
|------|------|-----------|
| paths 空 | 400 | 400 `paths must be a non-empty list` |
| 路径越界/不存在 | 400 | 400 `path not allowed or not found` |
| ttl 越界 | 400 | 400 `ttl out of range (1..86400)` |
| 压缩包不存在 | 404 | 404 `package not found` |
| 压缩包已过期 | 410 | 410 `package expired` |
| 其它异常 | 500 | 500 `pack failed: ...` |

## 七、本次实测记录（2026-12-10）
- 生成的包：`体验资料包.zip`（9239 bytes，含 API文档.md + report_api.py）
- 下载链接公网实测：HTTP 200、9239 bytes、zip 内容正确
- 状态查询：`state=active`、`remaining_seconds=3598`、`downloads=1`
- 安全测试：`../../Windows/System32`、不存在文件、ttl 越界、空 paths 均被正确拒绝

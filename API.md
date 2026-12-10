# 兰州项目部回款进度通报 API 服务

一个真正可运行的后端 HTTP 服务：接收请求 → 读取最新回款测算表 → 计算汇总 → 返回 JSON 结果。非静态页面。

## 一、入口地址（公网，外部可直接访问）

```
https://qmifz-2409-8a74-19b-a7f0-c148-8f7f-dbf9-e25e.run.pinggy-free.link
```

- 该地址由 pinggy 免费匿名隧道提供，**60 分钟内有效**，依赖本机服务与隧道进程存活。
- 本机直连入口：`http://127.0.0.1:8765`
- 浏览器直接打开根路径 `/` 或 `/docs` 会返回接口清单 JSON；打开 `/api/report` 会看到通报 JSON 结果。

> 稳定性说明：免费匿名隧道临时、无 SLA，适合演示/临时调用。生产环境请按第四节部署到自有服务器。

## 二、调用方式

### GET /health — 健康检查
```bash
curl "https://qmifz-2409-8a74-19b-a7f0-c148-8f7f-dbf9-e25e.run.pinggy-free.link/health"
```

### GET /api/report — 生成通报（核心接口）

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `type` | string | 否 | 通报类型：all(默认)/morning/noon/afternoon/evening |
| `owner` | string | 否 | 按责任人过滤：李明凯/冯小忠/赵科/贺龙龙/李成旭 |
| `received` | bool | 否 | true=只看已到账；false=只看未到账；不传=全部 |

```bash
# 全量通报
curl "https://qmifz-2409-8a74-19b-a7f0-c148-8f7f-dbf9-e25e.run.pinggy-free.link/api/report"
# 只看冯小忠
curl "https://.../api/report?owner=%E5%86%AF%E5%B0%8F%E5%BF%A0"
# 只看已到账
curl "https://.../api/report?received=true"
```

### POST /api/notify — 生成并推送钉钉群（需鉴权）

- Header：`X-Token: <REPORT_API_TOKEN>`（服务端设置了该环境变量时必填）
- Body（JSON，可为空）：
```json
{"type": "evening", "owner": null, "received": null}
```

```bash
curl -X POST "https://.../api/notify" \
  -H "Content-Type: application/json" -H "X-Token: 你的令牌" \
  -d '{"type":"evening"}'
```

## 三、返回结果格式

统一信封：`{"code": 0, "message": "ok", "data": {...}}`；错误：`{"code": <非0>, "message": "...", "data": null}`。

`/api/report` 的 `data` 结构：
```json
{
  "generated_at": "2026-12-10 09:47:50",
  "report_type": "all",
  "filter": {"owner": null, "only_received": null},
  "summary": {
    "project_count": 22,
    "total_balance_wan": 100.99,
    "received_wan": 25.67,
    "pending_wan": 75.33,
    "received_rate": 25.4
  },
  "alerts": {"today": [...], "overdue": [...]},
  "people": [
    {
      "owner": "李明凯",
      "count": 4,
      "balance_wan": 34.31,
      "received_wan": 10.22,
      "rate": 29.8,
      "projects": [
        {"code": "XM-GS-2026-00453", "name": "...", "balance_wan": 4.5,
         "pay_type": "首款", "progress": "已到账", "state": "received"}
      ]
    }
  ]
}
```

`state` 取值：received(已到账) / today(今日节点) / overdue(待核查逾期) / pending(推进中)。
金额单位统一为**万元**，两位小数。

## 四、运行 / 部署配置

### 本机运行
```bash
# 仅需 Python 3 + openpyxl + pywin32（读老式xls用）
python report_api.py 8765
```
首次请求会用 Excel COM 把桌面 `.xls` 转为 `lz_data_fresh.xlsx`；若转换失败且缓存存在则降级用缓存。

### 公网暴露（本次采用）
```bash
# 本次实际采用：pinggy 免费匿名隧道（无需账号，60分钟有效）
ssh -o StrictHostKeyChecking=no -o ServerAliveInterval=15 -p 443 -R0:127.0.0.1:8765 azer@free.pinggy.io
# 连接后会打印形如 https://xxxx.run.pinggy-free.link 的公网地址
```

### 生产部署建议
- 用 `Waitress`/`Gunicorn` 托管 `report_api.py`，置于 Nginx 反向代理后，配置 HTTPS。
- 固定域名 + 防火墙只放 443；为 `/api/notify` 设置 `REPORT_API_TOKEN` 环境变量。
- 无 Windows/Excel 的服务器：把 `refresh_data()` 改为直接读取预先导出的 `lz_data_fresh.xlsx`，去掉 win32com 依赖。

## 五、错误处理

| 场景 | HTTP | 返回 |
|------|------|------|
| 未知 owner | 400 | `{"code":400,"message":"unknown owner: xx","data":null}` |
| 路径不存在 | 404 | `{"code":404,"message":"not found","data":null}` |
| notify 缺/错 token | 401 | `{"code":401,"message":"invalid or missing X-Token","data":null}` |
| 读表/内部异常 | 500 | `{"code":500,"message":"internal error: ...","data":null}` |
| 跨域 | — | 所有响应带 `Access-Control-Allow-Origin: *` |

## 六、文件清单
- `report_api.py` — 服务主程序
- `lz_data_fresh.xlsx` — 数据缓存（由 xls 转换）
- `dingtalk_webhook.txt` / `lz_contacts.json` — 推送钉钉所需配置
- `public_url.txt` — 当前公网地址

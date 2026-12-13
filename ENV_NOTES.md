# .env.example 中文注释版（大白话导读）

> 对照 fork 里真实的 `.env.example` 逐项写，按原文件六节顺序。
> 原文件官方**已经有中文注释**了，所以这份不重复念一遍，重点补三件事：**要不要动 / 怎么填 / 填错会怎样**。
> 配着 [NOTES.md](NOTES.md) 看，那里写的是部署坑和风险。

## 零、30 秒结论

| 分类 | 配置项 | 动作 |
| --- | --- | --- |
| **必填 3 个** | `OPENAI_API_KEY`、`OPENAI_BASE_URL`、`OPENAI_MODEL_NAME` | 不填 AI 判断整个环节废掉 |
| **强烈建议改 2 个** | `WEB_USERNAME`、`WEB_PASSWORD` | 默认 `admin/admin123`，别裸跑 |
| **可以先不动** | 其余全部 | 默认值就能跑起来 |

文件从 `.env.example` 复制成 `.env` 后生效（Docker 用 `cp .env.example .env`，Windows 一键包脚本会自动生成）。**改完要重启服务。**

## 一、最小可用 `.env`（可直接复制改）

```ini
OPENAI_API_KEY=sk-换成你的key
OPENAI_BASE_URL=https://api-inference.modelscope.cn/v1/
OPENAI_MODEL_NAME=XiaomiMiMo/MiMo-V2-Flash
WEB_USERNAME=换个账号
WEB_PASSWORD=换个密码
```

示例里的 ModelScope 地址和 `XiaomiMiMo/MiMo-V2-Flash` 是官方给的默认值，**能不能用取决于服务商还有没有额度、以及该模型是否支持图片输入**。换服务商时 `OPENAI_BASE_URL` 和 `OPENAI_MODEL_NAME` 要一起换，别只改一个。

## 二、逐项大白话

### 1️⃣ 必填核心配置（AI 模型）

| 变量 | 大白话 | 填错会怎样 |
| --- | --- | --- |
| `OPENAI_API_KEY` | 调大模型的「付款凭证」，**按调用次数扣钱** | 留着 `sk-...` 直接报错，AI 判断不工作 |
| `OPENAI_BASE_URL` | 接口地址，必须兼容 OpenAI 格式，国内厂商一般是 `https://xxx/v1/` | 地址不对连不上，日志里能看到 AI 调用失败 |
| `OPENAI_MODEL_NAME` | **必须支持图片输入（Vision）**，AI 要看商品图 | 填了纯文本模型，AI 分析环节报错或「不支持图片」 |

> 省钱看 [NOTES.md](NOTES.md) 坑 3：AI 判断是烧钱的，省钱用「关键词判断」模式。

### 2️⃣ Web 管理界面

| 变量 | 大白话 | 提醒 |
| --- | --- | --- |
| `SERVER_PORT` | 默认 `8000`，页面就是 `http://127.0.0.1:8000` | **改了要同步改 `docker-compose.yaml` 的端口映射**，否则页面打不开（NOTES.md 坑 7） |
| `WEB_USERNAME` / `WEB_PASSWORD` | 后台登录账号密码，默认 `admin` / `admin123` | 官方自己都写了生产环境务必修改；别把端口映射到公网 |

### 3️⃣ 爬虫基础设置

| 变量 | 默认 | 大白话 |
| --- | --- | --- |
| `RUN_HEADLESS` | `true` | 无头模式 = 不弹出浏览器窗口。**Docker 里必须 true**；本地想亲眼看它怎么点页面，可设 `false` |
| `LOGIN_IS_EDGE` | `false` | 用 Edge 内核还是 Chrome。Docker 镜像没内置 Edge，容器内固定用 Chromium，改了也没用 |
| `PCURL_TO_MOBILE` | `true` | 把电脑端商品链接转成手机端链接，官方建议开启，照默认走就行 |

### 4️⃣ AI 策略与兼容性（拿不准就别动）

| 变量 | 默认 | 什么时候才需要动 |
| --- | --- | --- |
| `AI_DEBUG_MODE` | `false` | AI 判断老是不准、想看它到底怎么想的，开了控制台会打详细日志 |
| `PROXY_URL` | 空 | **只给「AI 请求」单独走代理**，支持 http / socks5。注意：这不是爬虫的代理，爬虫代理在第六节 `PROXY_POOL` |
| `ENABLE_THINKING` | `false` | 某些模型（如 DeepSeek）需要 `enable_thinking` 参数时才开 |
| `ENABLE_RESPONSE_FORMAT` | `true` | 豆包等不支持 `json_object` 的模型设 `false`；Gemini / GPT 保持 `true` |

### 5️⃣ 消息推送（配通一个就够）

| 渠道 | 关键变量 | 适合谁 |
| --- | --- | --- |
| ntfy（官方推荐） | `NTFY_TOPIC_URL` | 跨平台最省事，装个 App 订阅一个 topic |
| PushPlus | `PUSHPLUS_TOKEN`，可选 `PUSHPLUS_TOPIC`（群组编码，不填只发自己） | 想直接推微信，token 去 pushplus.plus 拿 |
| Bark | `BARK_URL` | iOS 用户 |
| 企业微信机器人 | `WX_BOT_URL` | 团队群机器人 |
| Telegram | `TELEGRAM_BOT_TOKEN` + `TELEGRAM_CHAT_ID`，可选 `TELEGRAM_API_BASE_URL` 反代 | Token 找 @BotFather，Chat ID 找 @userinfobot |
| Gotify | `GOTIFY_URL` + `GOTIFY_TOKEN` | 自建推送服务 |
| 通用 Webhook | `WEBHOOK_URL` / `METHOD` / `CONTENT_TYPE` / `HEADERS` / `QUERY_PARAMETERS` / `BODY` | 想接自己的系统；模板变量 `{{title}}`、`{{content}}` 会被替换 |

### 6️⃣ 高级功能（普通用户跳过）

| 变量 | 默认 | 大白话 |
| --- | --- | --- |
| `TASK_FAILURE_THRESHOLD` | `3` | 任务连续失败 3 次（常见原因：cookie 失效）就自动暂停，避免继续撞风控 |
| `TASK_FAILURE_PAUSE_SECONDS` | `86400` | 暂停 24 小时 |
| `TASK_FAILURE_GUARD_PATH` | 空 | 状态文件路径，留空用默认 `logs/task-failure-guard.json` |
| `TASK_LOG_RETENTION_DAYS` | `7` | 启动时清掉 7 天前的 `logs/*.log` |
| `PROXY_ROTATION_ENABLED` | `false` | 代理池轮换总开关，普通单机用不上 |
| `PROXY_ROTATION_MODE` | `"per_task"` | `per_task`（每任务换）或 `on_failure`（失败才换） |
| `PROXY_POOL` | 空 | **爬虫用的代理池**，和第四节 `PROXY_URL` 不是一回事 |
| `PROXY_ROTATION_RETRY_LIMIT` | `2` | 失败重试次数 |
| `PROXY_BLACKLIST_TTL` | `300` | 失效代理拉黑 300 秒 |

## 三、三个最容易填错的地方

1. **模型不支持图片输入** → AI 判断环节直接废。选模型时认准 Vision / 多模态。
2. **只改 `SERVER_PORT` 没改 `docker-compose.yaml`** → 页面打不开，还以为服务没起来。
3. **把 `PROXY_URL` 当爬虫代理** → 结果只有 AI 请求走了代理，爬闲鱼还是裸奔。爬虫代理要填 `PROXY_POOL` 并开 `PROXY_ROTATION_ENABLED`。

## 四、几个安全提醒

- `.env` 里装着 **API Key 和后台密码**，仓库的 `.gitignore` 已经忽略了 `.env`（也忽略了 `state/`、`data/`、`logs/` 等），别手滑把真实 `.env` 上传到 GitHub。
- 这份文档和 `.env.example` 里**都不该出现真实 Key**，只填示例值。
- 改完 `.env` 记得重启服务；排查问题先看 Web UI 的日志页（NOTES.md 坑 9）。

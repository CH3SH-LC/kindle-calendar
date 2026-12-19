# 参与贡献 / Contributing

Kindle 电子天气台历：Flask 服务端把天气、日历、黄历渲染成灰度分区 PNG，Kindle 通过 WiFi 自行拉取；浏览器 Web 管理端可改页面、城市、轮播与页脚一言。动手改之前先读 [README](README.md)、[DEPLOY.md](DEPLOY.md) 与 [docs/RELEASING.md](docs/RELEASING.md)（推送 `master` 即自动部署到生产）。

## 开发环境

| 依赖 | 说明 |
|---|---|
| Python 3 | 服务端与测试；依赖见 `requirements.txt` |
| Docker（可选） | 本地构建/预览镜像；`docker compose` 可用时按 README 起本地容器 |

```bash
pip install -r requirements.txt
cp config.example.yaml config.yaml     # 本地预览配置（config.yaml 已被忽略）
python scripts/preview.py              # 生成 preview.png 查看渲染效果
python -m unittest discover -s tests   # 全部测试（当前基线 90+ 项，无跳过）
```

## 目录结构

```
server/             Flask 服务端（API、渲染、管理端、天气/黄历/一言数据源）
kindle/             设备端脚本（dash.sh 主循环、fbink/eips 显示、自更新）
tests/              unittest 测试（`test_*.py`）与少量界面检查脚本
scripts/            preview.py（本地预览）、update_quotes.py（语录更新）
Dockerfile / start.sh / docker-compose*.yml   镜像与编排
DB 部署文档: DEPLOY.md（ACR + Actions 自动部署）、deploy.sh、deploy-remote.sh
profiles/kindle-calendar/   设计档案与工作区（ai-project-engine）
```

## 分支与提交

- `master` 为主分支，**推送即触发 ACR 镜像构建与生产部署**（见 docs/RELEASING.md）；不确定时先在分支或本地验证
- 提交信息写清改了什么；可用 Conventional Commits 前缀（`feat:` / `fix:` / `docs:` / `chore:`）
- 只提交自己的改动；`.env`、`config.yaml`、`data/`、`preview.png`、`kindle/config.sh` 均已被忽略，**不要把口令或真实配置提交进仓库**
- 用户可见变化同步更新 README（中英）/ DEPLOY.md；设计/领域变更按引擎规则刷新 `doc-center.json`（DR-04）

## 约定与门禁

- 测试不访问外网（外部接口一律 mock）；新增页面/接口/配置项要补对应测试
- 设备脚本 `kindle/dash.sh` 等 `.sh` 必须保持 LF（`.gitattributes` 已约束；Dockerfile 构建时也会剥 `\r`）
- 设备端兼容：协议字段（`/api/v1/dashboard.env`、`/r/<page>/*.png`、`/api/v1/script`）只增不改；改动影响旧设备时在 README/DEPLOY 写清迁移方式
- 新增环境变量必须同步：`docker-compose*.yml` 透传、`.env.example`、DEPLOY.md、README
- 管理端 `data/settings.json` 与服务器 `.env`（`ADMIN_PASSWORD`、`SECRET_KEY`、`OSS_*`）只在服务器保存，不进镜像
- 性能：Kindle 端为低功耗设备，避免引入高开销渲染/大依赖；页面渲染失败要有占位而不是白屏

## 报告问题

提 issue 时带上：部署方式（Render / Docker / ACR Actions）、版本或 commit、复现步骤、`docker logs` 或 `dash.log` 相关片段（不要贴口令、AccessKey 或服务器 IP 等敏感信息）。

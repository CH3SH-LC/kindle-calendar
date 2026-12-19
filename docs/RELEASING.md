# 发版规定 / Release Policy

> 适用范围：Kindle 电子天气台历（github.com/xyztony999/kindle-calendar）。
> 核心原则：**本项目是持续部署的云端服务：推送 `master` 即构建镜像 → 推阿里云 ACR → 服务器拉取重启；不发 GitHub Release、不打版本 tag。**

## 一、什么改动算发版（会改变运行中的服务）

凡是会进入 Docker 镜像或服务器编排的改动：

- 服务端代码与模板：`server/`、`kindle/`、`start.sh`
- 依赖与镜像：`Dockerfile`、`requirements.txt`
- 服务器编排：`docker-compose.acr.yml`（以及需要同步到服务器的其它 compose / 脚本）
- 例如页面渲染、管理端、设备接口、设备脚本（`kindle/dash.sh`，镜像内置并通过 `/api/v1/script` 下发）

纯文档（README、README.en、DEPLOY.md、`docs/` 下的设计资料、`profiles/`）不发版——只 commit；但**服务器 `.env` 的新增变量说明必须写进 DEPLOY.md / README 并随代码提交**。

## 二、发版方式（自动部署）

`.github/workflows/deploy.yml`（`Deploy to Aliyun`）：

1. 触发：push 到 `master`，或 Actions 页面手动 `Run workflow`
2. `docker build`（linux/amd64）并推送到阿里云 ACR：`:latest` 与 `:<commit SHA>` 双标签（`provenance: false`，ACR 不支持 OCI 1.1 provenance）
3. SSH 到服务器 `/www/wwwroot/kindle-calendar`：从 `.env` 的 `ACR_IMAGE` 取仓库主机登录 → `docker compose -f docker-compose.acr.yml pull` → `up -d` → 5 秒后 `curl -sf http://127.0.0.1:8080/health` 校验
4. 看到 `==> 部署完成` 即成功

## 三、版本号方案

- 不维护语义化版本号，也没有 GitHub tag / Release
- 每次部署在 ACR 留下一个 `<commit SHA>` 镜像标签 —— 这就是回滚锚点
- 服务器 `.env` 的 `ACR_IMAGE` 指向实际使用的镜像（`latest` 随部署更新）

## 四、发版时机

- 默认：`master` 推送即上线（约 2~3 分钟）；大改动先在本地/分支验证再合入
- 只改配置（城市/分辨率/管理端口令等）：不上代码，直接 SSH 改服务器 `.env` 后 `docker compose -f docker-compose.acr.yml up -d`
- Actions 页面手动 `Run workflow` 可重新部署当前 `master`

## 五、发版 checklist（推送 `master` 前）

1. **查并行 WIP**：`git status`，只提交本次要发布的改动（`.env`、`config.yaml`、`data/` 已被忽略，不要提交）。
2. **跑测试**：`python -m unittest discover -s tests`（当前基线 90+ 项全过）。
3. **本地预览（可选）**：按 README 的本地预览步骤生成 `preview.png` 核对渲染。
4. **检查配置契约**：新增/改名环境变量必须同步改 `docker-compose.acr.yml`（透传）、`.env.example`、DEPLOY.md 与 README；不要把真实口令写进仓库。
5. **涉及设备脚本**：镜像内置 `kindle/dash.sh` 并自动下发；旧版设备第一次需要手动拷贝一次新版（见 DEPLOY.md §7）。
6. **涉及镜像/编排**：确认 `.sh` 脚本仍为 LF（`.gitattributes` 已固定，Dockerfile 也有剥 `\r` 防护）；本地能 `docker build` 更好。
7. **提交并推送 `master`**（或合入 PR 后合并）。
8. **观察 Actions** `Deploy to Aliyun` 全绿（构建推送 → SSH 部署 → 健康检查）。
9. **验证**：
   - 浏览器打开 `http://<服务器>:8080/dashboard.png`（或 `/admin`）确认新版本生效
   - 服务器上 `docker compose -f docker-compose.acr.yml ps`、`docker logs -f kindle-calendar` 无异常
   - `curl -sf http://127.0.0.1:8080/health` 返回正常

### 漏步恢复 / 回滚

- **回滚到上一个提交**：SSH 到服务器，把 `/www/wwwroot/kindle-calendar/.env` 的 `ACR_IMAGE` 改成目标提交的 SHA 标签，然后 `docker compose -f docker-compose.acr.yml up -d`
  ```bash
  ACR_IMAGE=crpi-xxxx.<地域>.personal.cr.aliyuncs.com/<命名空间>/kindle-calendar:<commit-SHA>
  vi .env && docker compose -f docker-compose.acr.yml up -d
  ```
- **代码回滚**：在 `master` 上 revert 提交并推送，Actions 会重新构建一个与旧版等价的镜像
- **部署失败**：看 Actions 日志定位（ACR 推镜像失败多为凭据/仓库未建；SSH 失败看 `DEPLOY_HOST`/`DEPLOY_PORT`/安全组；`curl /health` 失败看容器日志）
- 管理端设置与数据在 `./data` 卷里（`settings.json`）与服务器 `.env` 里，**不要随回滚覆盖 `data/` 目录**

## 六、安装与升级口径

- **Render 免费部署 / Docker 自托管 / 宝塔编排**：见 README「推荐方案：云端部署 + Kindle 自主拉取」与 `DEPLOY.md`
- **自动部署（长期推荐）**：一次性按 `DEPLOY.md` 配好 ACR 与 GitHub Secrets 后，push `master` 自动上线；服务器只拉 ACR 镜像，不访问 GitHub
- **无 CI 的服务器**：可用 `./deploy-remote.sh root@服务器IP` 本地构建上传，或 `./deploy.sh` 一键起容器

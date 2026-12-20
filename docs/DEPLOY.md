# Argus 部署指引

三种形态：**docker-compose**（单机）· **Helm Chart**（K8s HA）· **裸 K8s 清单**。
版本以 `deploy/helm/argus/Chart.yaml` 的 `appVersion` 为准。

## 0. 发布二进制 / 镜像

```bash
# 二进制（linux amd64 + arm64 + checksums + SBOM）
scripts/release.sh v10.0.0

# 镜像（在 argus-service 仓构建）
cd ../argus-service && docker build -t argus:v10.0.0 .
```

GHCR：`ghcr.io/yi-nology/argus`（CI tag 推送）。

## 1. docker-compose（单机学习 / 内网）

```bash
cd deploy/docker-compose
cp .env.example .env && chmod 600 .env   # 填 ARGUS_APITOKEN + 平台 token + OPENAI_*
docker compose up -d
curl http://127.0.0.1:8899/healthz
curl http://127.0.0.1:8899/readyz
```

- SQLite 落 `./data`（单实例禁止 scale > 1）；多副本请用 PG + Helm。
- 工作台：compose 内置 `frontend` 容器（`ghcr.io/yi-nology/argus-frontend`，nginx 同源反代
  `/api` → `argus:8899`），打开 `http://127.0.0.1:8080`（端口 `ARGUS_WEB_PORT`）。
  单独起服用 `argus-frontend` `npm run dev`（`/api` 代理 8899）。
- 首管登录：`.env` 设 `ARGUS_BOOTSTRAP_ADMIN_USER/PASS`。

## 2. Helm Chart（生产 HA）

```bash
cd deploy/helm
helm lint argus
helm template argus argus > /tmp/rendered.yaml
helm install argus argus -n argus --create-namespace -f my-values.yaml
```

拓扑（缺省）：

- 单副本 RollingUpdate（maxUnavailable=0，兼容 ReadWriteOnce PVC；多副本切换 RWX 存储类后可将 `replicaCount` 调至 ≥2）
- 外部数据库（PostgreSQL/MySQL，经 `existingSecret` 提供 `ARGUS_DB_DSN`）+ PVC（memory/knowledge/ocr-home 共享）+ per-pod work 盘
- Migration Job 先行（`ARGUS_MIGRATE_MODE=job`，挂载同一 `data` PVC）；readiness=/readyz · liveness=/healthz
- pg-backup CronJob + pg-restore 演练 Job

关键 values：

| 键 | 缺省 | 说明 |
|---|---|---|
| `image.repository` / `tag` | `argus` / AppVersion | 镜像 |
| `replicaCount` | 1 | 副本（多副本配 RWX 存储与外部 PG/MySQL） |
| `resources` | 500m/512Mi ~ 2/4Gi | 配额 |
| `existingSecret` | `argus-env` | 外部数据库 `ARGUS_DB_DSN` 及凭据 Secret |

## 3. 裸 K8s 清单

```bash
cd deploy/k8s
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-secret.yaml       # 先编辑真实凭证
kubectl apply -f 02-configmap.yaml
kubectl apply -f 03-pvc.yaml
kubectl apply -f 05-plugins-configmap.yaml
kubectl apply -f 04-deployment.yaml
kubectl apply -f 06-service.yaml
# 可选：07-ingress.yaml.example / 08-ocrshim-sidecar.yaml.example
```

**SQLite 数据卷的节点亲和纪律**（轻量形态血泪教训）：单副本 SQLite 的数据卷
落在**节点本地**——用 `hostPath` 时 pod 被重排到别的节点 = 换一个空库（用户/
任务/计量全「消失」，实测踩过）。两条正路任选：

1. **PVC + nodeSelector 钉住**（本清单 `03-pvc.yaml` 形态 + 下方补丁）：
   ```bash
   kubectl -n argus patch deploy argus --type='json' \
     -p='[{"op":"add","path":"/spec/template/spec/nodeSelector",
           "value":{"kubernetes.io/hostname":"<数据所在节点>"}}]'
   ```
   local-path PV 本质仍是节点亲和——钉节点是显式化它的必要步骤。
2. **hostPath 自建**：必须显式 `nodeSelector`（同上），且把数据备份进运维例行
   （节点损坏 = 数据损坏）。

无状态副本（frontend/nginx）不适用本纪律；多副本外部 PostgreSQL/MySQL 形态直接改用 Helm Chart（网络库 + 共享卷，天然跨节点）。

## 4. 部署后自检

```bash
scripts/preflight.sh --live
```

验收清单见 [argus-service/docs/delivery/ACCEPTANCE-CHECKLIST.md](https://github.com/yi-nology/argus-service/blob/main/docs/delivery/ACCEPTANCE-CHECKLIST.md)。

## 5. 升级 / 回滚

- **镜像换版**：改 image tag 后执行升级；Helm 形态先由 pre-upgrade hook 跑 Migration Job（裸 K8s 清单下 RWO SQLite PVC 采用 `Recreate` 策略，升级前请手动备份 `argus.db`）。
- **二进制**：停机替换；SQLite 先备份 `data/argus.db`。
- **远端已发生的 commit/merge 无法用镜像回滚撤销**（只能平台 revert）。

## 6. 配置速查

| 变量 | 用途 |
|---|---|
| `ARGUS_APITOKEN` / `ARGUS_API_TOKENS` | API 鉴权（fail-closed） |
| `ARGUS_GITHUB_TOKEN` 等 | 平台凭据 |
| `OPENAI_*` | LLM（OpenAI 兼容）；`OPENAI_MAX_TOKENS=-1` = 不下发 max_tokens（推理型模型必配，否则思考截断空转）；`OPENAI_FALLBACK_*` 可配降级链 |
| `ARGUS_LLM_EGRESS_CONSENT` | 出站同意（deny/require/yes） |
| `ARGUS_BOT_USERNAME` | 评论指令提及名（缺省 `argus-bot`；`@名字 ask/review/…` 触发） |
| `ARGUS_FIX_PUSH` | `1`/`direct`/`confirm` |
| `ARGUS_POLL_REPOS` | webhook 不可达轮询兜底 |

完整清单：[argus-service/README.md](https://github.com/yi-nology/argus-service/blob/main/README.md) §环境变量。

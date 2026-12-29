# 外部 Docker 试跑 · 阶段 B · **G1 专用环境建置与隔离验证任务书**（草案 v1.0，提交 GPT 审查）· 2026-12-29

> **状态：草案（仅文档；不构成执行授权；未做任何环境操作）**。依据：GPT建议68（G1/G2 分闸门；1b 需单独授权）；GPT建议69（G1 任务书建议结构：G1-A～G1-E、验收出口、授权边界、停止条件；允许编制任务书交 GPT 审查，不直接授权执行）；12-27 G1-A 有限阶段终验归档（`G1-A-终验归档-20261227.zip`，106 内容文件 / 1,125,246 B / sha256 `1ee827e1…454e`）；R-6 复算 35/35 PASS。
> **基线状态（2026-12-29）**：D1-1500 PASS 已收口；R-6 PASS；**E-6 OPEN**（`EnableDockerAI=true` 保留，不改设置、不启动 Docker Desktop）；E-5 OPEN；1b NOT AUTHORIZED；G2 未开始；P2-3 因 H6 quarantine 异常路径整改待终验（与本任务书为两条独立工作线）。

## 一、G1 目标与非目标

- **目标**：建立专用、可隔离、可监控、可停止的 Docker Engine 试验环境（专用 WSL 发行版 + 专用目录 + 出口控制 + 预算监控 + 看门狗/独立监督），并产出可复算证据。
- **非目标**：不开始题目拉取；不拉取/构建题目镜像；不启动题目容器；不运行 Agent；不调用真实模型；不进入 G2 或 1b；不销毁发行版（销毁需单独人工二次确认 + 单独授权）。

## 二、G1 范围（G1-A ～ G1-E）

### G1-A 宿主机准备
- 只使用专用目录 `E:\bench-pilot-20261227\`（现有 10 文件/约 1.0 MB 为 12-27 早期遗留，保留并记录）。
- 重新采集：磁盘空间（C/E/F 可用空间）、专用目录 ACL、现有 Docker/WSL 状态、现有防火墙规则快照（条数 + hash）、WSL 发行版清单、相关进程清单（只读）。
- 不触碰日常 `Ubuntu-24.04` 和 `docker-desktop`；**不启动 Docker Desktop**；不改任何设置。
- 产出 G1-A 只读基线证据；任何无法读取/无法确认的项如实记录（不得以空值当 0）。

### G1-B 专用 WSL 发行版
- 官方来源取得 Ubuntu 24.04 rootfs：`https://cloud-images.ubuntu.com/wsl/releases/24.04/current/ubuntu-noble-wsl-amd64-24.04lts.rootfs.tar.gz`（同目录 `SHA256SUMS` 为准；12-27 记录期望值 sha256 `2a790896740b14d637dbdc583cce1ba081ac53b9e9cdb46dc09a2f73abbd9934`、356,736,729 B，执行时以官方 `SHA256SUMS` 再核为准）。
- 固定并记录：下载地址、版本、官方 SHA-256、文件大小、下载时间、DNS 解析、TLS 证书主机名、实际字节数；保存到 `E:\bench-pilot-20261227\rootfs\`；SHA 不符或异常 → 停止，不导入。
- 导入专用发行版 `bench-pilot-disposable`（`wsl --import bench-pilot-disposable E:\bench-pilot-20261227\wsl <rootfs.tar>`）；**导入过程不联网**；记录 `wsl -l -v` 前后、导入目录、注册信息；不触碰其他发行版。
- 导入后先完成基础环境检查（OS 版本、内核、磁盘、systemd/cgroup v2 是否可用、网络初始状态）；检查完成前不做网络/安装操作。

### G1-C 网络出口控制
- 在专用发行版内部建立出口 allowlist（代理 allowlist + 网络层规则阻止绕过代理的直接外联）。
- 完成正向、负向测试：允许目标经代理成功；未允许目标 IPv4/IPv6/DNS 直连均被阻断；代理不可用时 fail-closed（无直接回退）。
- 记录：DNS、目标地址、TLS、时间、访问结果、规则全文。
- **未通过隔离验证（含负向测试）前，不安装或启动 Docker Engine**。

### G1-D Docker Engine
- 仅在专用发行版中安装 Docker Engine；使用 Docker 官方源（及必要的官方依赖源）；记录源地址、GPG key、包版本与校验信息。
- 启动并核验：`docker version` / `docker info` 正常；dockerd 仅 Unix socket `/var/run/docker.sock`；无 TCP 监听；无 Windows npipe 暴露；socket 不与宿主机或其他 WSL 发行版共享；Docker context 指向专用发行版内部 Engine；不把用户加 `docker` 组当权限解决。
- **不启动 Docker Desktop**；不拉取/构建镜像；不启动任何容器。

### G1-E 监控与停止机制
- **20GB 预算监控**：上限口径待 GPT 确认（20,000,000,000 B 或 21,474,836,480 B）；物理占用主指标 = `E:\bench-pilot-20261227\` 内文件 **NTFS 实际分配空间**（`AllocationSize` / `GetCompressedFileSize`；VHDX 同时记录逻辑大小与分配大小；Docker 逻辑统计与 `df` 分开呈现不相加）；5 秒采样；PID + 进程身份/启动时间 + 最新采样时间戳检查；失效 → `BUDGET_MONITOR_FAILED`，禁止新操作，尝试停止并记录，无法证明停止 → 停后续并上报。
- **看门狗（300s）**：单调时钟；Docker 命令自身超时；PID + 启动时间 + `/proc/<pid>/exe` + `/proc/<pid>/cmdline` 与启动记录比对；僵尸 `Z` 视为失效；`WATCHDOG_FAILED` / `STOP_FAILED`。
- **独立监督者 + 自身失效保护**：长操作放入独立 cgroup v2 / systemd transient scope（`RuntimeMaxSec` 硬期限 + `KillMode=control-group`）；实测 systemd/cgroup v2 启用、`RuntimeMaxSec` 真正生效、scope 覆盖全部子进程；第二层守护 S2 监测 S1；S1 失效 → S2 终止操作 scope；S2 也失效仍有 OS 硬期限；无法建立可验证 OS 保护 → `BLOCKED_ENV`。
- **故障注入**：人为终止预算监控器 + 模拟停止失败；人为终止看门狗；杀 S1 / 模拟 S2 失效 / 主流程挂起或终止 → 验证剩余层终止整个操作 cgroup/进程树且后续被阻断。**注入对象仅普通长操作进程，不涉及真实 Docker 容器**（G1/G3 边界，GPT建议41）。

## 三、G1 验收出口

| # | 验收项 | 判定 |
|---|---|---|
| 1 | 隔离有效（负向测试全部通过，直接外联不可绕过） | PASS/FAIL |
| 2 | 预算监控可用（20GB 物理占用可可靠计算） | PASS/FAIL |
| 3 | 看门狗可用（含故障注入） | PASS/FAIL |
| 4 | Docker Engine 可在专用环境运行（socket/TCP/npipe/边界核验） | PASS/FAIL |
| 5 | 没有触碰日常 WSL 和 Docker Desktop | PASS/FAIL |
| 6 | 原始证据完整、可复算（MANIFEST + SHA-256 + 原始输出） | PASS/FAIL |

未通过/无法证明项如实标 NOT VERIFIED 或 BLOCKED_ENV；**不得降标准、不得扩 allowlist 碰运气**。

## 四、G1 授权文本必须写清楚的边界（GPT建议69）

| 允许范围 | 明确禁止 |
|---|---|
| 官方 rootfs 下载 | 拉取题目镜像或题目数据 |
| 专用 WSL 导入 | 启动 Docker Desktop |
| 专用发行版网络隔离配置 | 触碰日常 Ubuntu-24.04 / docker-desktop |
| 安装专用 Docker Engine | 构建题目镜像 |
| 预算监控、看门狗部署和验证 | 启动题目容器 |
| 专用环境隔离验证 | 运行 Agent 或真实模型 |
| G1 证据封存 | 进入 G2 或 1b |

## 五、G1 停止条件（GPT建议69）

1. rootfs 无法取得官方 SHA-256 → 停止。
2. 出口控制不能通过负向测试 → 停止。
3. 无法证明 Docker socket 不与宿主机或其他 WSL 发行版共享 → 停止。
4. 预算监控无法可靠计算物理占用 → 停止。
5. 看门狗失效或无法停止 → 停止。
6. 出现未经授权的网络目标、镜像或容器 → 停止并保留证据。
7. 任何无法证明安全停止的情况 → 停止后续操作并上报。

## 六、证据与封存

- 证据目录：`ic27-tmp/g1-20261229/`（`scripts/` 脚本、`evidence/` 原始输出；全部命令/输出/耗时/字节/磁盘/规则/测试结果）。
- 产出：G1 报告 + `MANIFEST.sha256`（逐文件 SHA-256/字节）+ companion + 归档 zip；可复算。
- G1 完成后**停止**，等 ZCode/GPT 验收及用户对 G2 的单独授权；不自动进入 G2/G3/1b。

## 七、授权声明

- 本文件为草案 v1.0，**不构成执行授权**；G1 执行授权只覆盖 G1，不覆盖 G2，更不覆盖 1b；拉取授权 ≠ 构建授权 ≠ 启动容器/运行 Agent 授权。
- 授权文本待 GPT 审查通过后另行起草，由用户明确批准。

## 八、请 GPT 审查（6 问）

1. G1 任务书结构（G1-A～G1-E / 验收出口 / 边界 / 停止条件）是否认可？有无必须补充项？
2. 12-27 已完成的 **G1-A 有限阶段**（终验归档已确认）在新 G1-A 中如何衔接：直接复用其证据 + 仅做增量复核，还是要求全量重采？
3. 20GB 预算单位采用 **20,000,000,000 B**（十进制）还是 **21,474,836,480 B**（GiB）？
4. G1-B 的 rootfs 下载：是否需要在宿主机做受控网络（如 G1-A 的临时程序级防火墙规则 + 临时 Public 启用 + 恢复），还是 HTTPS 官方源 + 官方 `SHA256SUMS` 校验 + 记录即可？
5. G1-C 的 allowlist：是否预先包含 G1-D 安装 Docker Engine 所需的官方源（如 download.docker.com / Ubuntu 官方源）？或 G1-C 先只做隔离验证（最小 allowlist），G1-D 再单独申请扩 allowlist 并重验（更严格）？
6. 证据目录固定 `ic27-tmp/g1-20261229/` 是否可接受？现有 `E:\bench-pilot-20261227\` 内 10 个旧文件保留并记录，是否可接受？

---

*ZCode 主会话，2026-12-29；G1 任务书草案 v1.0（提交 GPT 审查；不构成授权）。*

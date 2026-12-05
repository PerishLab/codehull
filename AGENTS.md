# Codehull

工作开始时及交付或关闭 Issue 前，均须阅读规范的 [PerishLab delivery governance](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文档拥有组织级 Issue、pull request 与验收政策；本文件只保留本仓章程与硬约束，禁止复写组织法源。

## Question

Codehull 是基于 Keel 自托管的域内代码锻造厂：作为纯 `keel` 调用方声明模型、关系与种子授权，并逐步托管 git、包与运行面，长期替代 GitHub。核心问题是：在不侵入引擎领地（reign、lifecycle、authority、events、cache）、不模仿 Gitea/Forgejo API、不以消费者现有 API（含 Plumb）作为建模压力的前提下，按协议与本庄园真实需求一平面一平面地成为可自托管的锻造厂。

## Responsibility

- **调用方与引擎边界**：声明模型、关系与种子授权；托管字节、引用、包与运行。引擎规律在 `keel:AGENTS.md`，本仓从外部服从；引擎缺口走 keel Issue 与 registry 发布，禁止本地变通。
- **仓内组件**：
  - `crates/api`（package `api`，bin `codehull-api`）：服务端与 keel 调用方；路由、seam、warden、ground plane、模型声明。
  - `crates/cli`（bin `codehull`）：客户端与运维面。
  - `crates/repo`：仓库真值内核；私有 crate 后的普通 git plumbing，仅经 api ground 路由到达。
  - `crates/ssh`：第二传输适配器（自有 framing、凭据翻译与命名）。
  - `apps/web`：仅占位 `index.html`，web 平面延期、席位由 pnpm workspace 文件保留。
  - `charts/codehull`、根 `Containerfile`、`deploy`：Helm 交付、无配置镜像与唯一 Compose 入口。
- **Hosting 阶段表**（按所需当事方数排序，非依赖序；单当事方可收口，多当事方仅可推进）：

| Stage | Delivers | Parties |
|-------|----------|---------|
| H1 | change plane: transport, real merge, verdicts, the gate | codehull |
| H2 | registry plane: cargo sparse index and OCI distribution | codehull |
| H3 | execution plane: runner registration, queue, dispatch, logs, workflow and action resolution, artifacts | hardrig, ironbed, plumb, codehull |

npm 不在上述阶段内：Codehull 不发布 npm 包，该通道归需要它的一方。

## Invariants

### 散文、语法与依赖

- 本仓散文面仅为 `AGENTS.md` 与 `DESIGN.md`；其余归代码或拥有该工作的 Issue。第四份散文文件不是小例外。
- 模型变更须法形：先记入拥有它的 Issue，再写代码。不维护手抄能力账本。
- Ectropy 拥有语法法（单单词、block 至多四、path 至多三、无注释）；Plumb 拥有仓库形状与规范 `ectropy.toml`。
- 依赖方向：`codehull` -> `keel-gate` / `keel-relay` -> `keel`。绝不为 keel 的 workspace sibling；分发沿 keel 通道。
- 禁止在 `main` 上提交；分支经 guard 证明后经 Concord 或 `plumb land` 落地。一个 Concord member、一条分支、一次切割；同成员分支二次切割会复用投影并卡住。

### 验收与托管秩序

- 验收是能力：对运行中进程的行为证明，**且 Plumb 缺席**。仅能靠 Plumb 经 Codehull 落地演示的是集成而非能力；集成在本律闭合之后。每项能力须自带 act；无 act 的平面未交付。
- **任何阶段不以切换收尾**。Codehull 变得能托管，并不开始托管。庄园切换是一次后置单一动作，且须有处可放；在 Hardrig 吸收 infra 并允许移除 infra 仓之前，证明仅限本机——对工作站上运行中进程的 act。平面变绿不移动此线。
- 平面由所讲协议与庄园实际所为导出，永不由消费者当前 API 导出。以 Plumb 现有 API 决定 Codehull 模型，与以厂商 payload 形状决定模型同属禁止。
- 能力缺口按自身条款偿还；是否契合事后评价。先评价契合会把能力面变成对既有集成的背书。

### Boot、身份接缝与命名空间

- Boot 两仪式：`bootstrap` 将 sudo 令牌铸入声明的 artifact 并播种 grants；`serve` 在 grants 缺失时拒绝启动。`seat` 是仓库根上的接收器（读级联、开 store、跑一仪式）；`berth` 是已升起 core 上的接收器（`seed` 播种 gate 与 codehull grants，`rig` 核验）。
- `artifact` 是持久持有物的声明目的地，创建一次永不覆盖；缺省时 bootstrap 将令牌放在 `.local/sudo`。Kubernetes 目的地 `seal` 由二进制经 service account 自写自读 Secret，操作员永不经手令牌。配置是 Plumb 级联于 `codehull.toml` 与 `CODEHULL_` 前缀；keel 自身不读文件与环境。
- Codehull 不签发身份。操作员仅为某 issuer 签发、经 `CODEHULL_OIDC_ISSUER` 处 JWKS 校验的 `Bearer`。`warden` 启动时读一次 discovery 与密钥，再校验 algorithm、issuer、audience、expiry 与 kind。`anchor` 是已校验 subject 挂靠的行：`iss` 与 `sub`，无 login、无 name、无 suspension。经 gate 身份诞生以携带自身 self grant；普通 put 会使操作员无法触碰自己的行。渲染人是客户端对 issuer 的往返，Codehull 不镜像字段。
- 到达仓库是 Keel 的决定，本仓不做第二次决定。每个入口声明所需 reach——读面向仓库可见者，写额外拒绝已归档——团队成员或 grant 对 git 与对别处同效。
- 引用是 `Ref` 行，磁盘 store 是其投影。移动是同批 `end` 加 `put`：Keel 自身活性检查即 compare-and-swap；`end` 释放名称因活唯一性是偏索引。退役仅 `end`，对应 git 全零 object id。
- `point` 经 `update-ref --stdin -z` 一次写多更新；`project`/`retire` 为其单元素情形，上 store 只有一条路径。`align` 只写差量，投影对行比较后再 spawn；无条件再投影曾正确但不可用（每引用三进程，453 引用仓在首字节 pack 前耗 4.6s）。`seats` 每请求读一次引用行；陈旧不构成风险，权威是 Keel 的 `end` 拒绝他人已移动的行。`absent` 用 `cat-file --batch-check` 一次问缺失对象并读投影将要求的 peel，在写 Keel 前拒绝引用。`mark` 是磁盘引用平面与命名空间法。
- `admitted`：`refs` 下且不在保留集中者皆准。保留集是 Codehull 自有，今日为空，故 heads/tags/notes 皆通行。拒未建模之名仅当其真在模型外；标签按分支同规则移动与退役。含会破坏插值查询的字符仍拒绝——这是注入护栏，不是模型陈述。

### 传输、笔栏、合并与门禁

- `haul` 是 git 自有 smart HTTP 于 ground seat：`info/refs` 与 `git-upload-pack` 与其余路由同 `Bearer`。路径是 git 规范，非 forge API。`take` 是 receive 适配器：api 自读 command 段、对 Keel 裁决、仅把 packfile 交给 `index-pack`、经 `point` 回写每步移动并自写 report-status。**两传输均不运行 `git-receive-pack`**，内核是引用的唯一写者。
- `line` 是 pkt-line；`order` 是请求内一 `(old, new, name)`；`wanted` 判是否带对象（仅删除的 push 无 pack，对 `index-pack` 求读会挂死）；`feed` 双向原始字节跑 git；`thaw` 解 gzip 体（want 列表够大时 git 压缩 upload-pack），膨胀超 8 MB 拒绝。两向流式：`sift` 读至 flush 后把余下交给 `index-pack` 且从不持 pack；`draw` 跑 `upload-pack` 边写边倾入响应。代价是通道深度而非仓大小。`hall` 是 ssh crate 对宿主的要求（公钥准入 actor、路径解析为仓库 seat）；`port` 是 api 侧。公钥以其材料识别，永不以其 comment；该查找是操作员存在前唯一高于操作员的读，形状同 seam 验 token。
- ground plane 仅在配置了仓库路径时挂载；无路径则 api 只服务元数据、不托管 git。失去该平面是回归，不是简化。
- **无引用接受的对象永不进入 store。** `index-pack` 写入内核发放的仓内 `pen`；整请求先对 Keel 检查。仅当某引用真正接受字节时 pen 才迁移，否则 `wipe`。`keep` 先移 pack 后建索引，读者永不先见索引后见 pack。**pen 在任何引用写入前迁移**——崩溃可留无人指向的对象（浪费），永不留指向不存在对象的引用（坏仓）。两适配器均索引入 pen；ssh 适配器被告知 pen 位置，永不被告知 store 位置。
- `weld` 是合并平面；形状是数据——每仓库许可的形状各一 `Weld` 行，无行则许可无。代码无默认。`forward` 在基为祖先时移动基，`join` 写双亲提交，`squash` 写单亲；树来自 `merge-tree --write-tree`，提交来自 `commit-tree`。两扇门、一实现：指名两引用，或指名提案由其行供给；均可带 `expect` 头，移动则拒。`Pull` 根于其 `Repo` 而非 `Issue`。`propose` 在操作员之上写行，作者权力为一播种谓词：在无 merge 时编辑自有提案。Keel 在变更前后检查 `set` 谓词。行记录合并产生的 commit，永不记“已发生”旗标。开闭在 `Issue`；谁合何时在审计流。
- `verdict` 是对 commit 的断言，不是执行记录。`Run` 仍是原义；一 commit 可在多 context 下带 verdicts，亦可无 run。每仓库/commit/context 一活行；再发则 end 旧 put 新。Combined 为汇总——失败胜、其次 pending、否则 success；无人评判读 null。落地决策读该汇总。`Demand` 是分支 `Shield` 上要求的一 context；无 demand 则要求无。`cleared` 是提案门：目标分支每 demand 在头 commit 上须 success 且批准数达标，否则 412 指名 context 与所读（异于头移动的 409）。**缺席不是通过**。合成是合取：无优先级、无覆盖、无旁路表。谁可行动是 grant 问题。门仅在提案门；指名两引用是仓级动作且不受门。在 runner 存在前，verdicts 仅能由持仓者写，此门不防持仓者，不得写成仿佛能防。

### 适配器纪律与交付面

- 非本仓设计的协议只在恰好一个声明 seat 上讲，且该 seat 是适配器：`seam`（外来 token）、`haul`/`take`（git）、`crates/ssh`，以及后续 registry/runner 协议所需。外来形状可在这些 seat 存在，别处不可。五律：(1) 协商即声明；(2) 广告陈述模型永不陈述 backlog（故广告 `delete-refs`，因退役已建模）；(3) 适配器可翻译可拒绝，不可裁决——裁决在行与 grants；(4) 删适配器后模型仍须说得通；(5) 一般化的是纪律不是机械——三诚实适配器胜过一无所适的抽象。
- 双二进制均调用 `plumb::identity!("CODEHULL")`，`--version` 打印 `<binary> <marker>`；未绑定构建除 `--version` 外拒绝一切操作。服务端 package `api` 钉 `#[plumb::config::prefix("CODEHULL")]`，配置级联在 `CODEHULL_` 前缀与 `codehull.toml` 上。
- 根 `Containerfile` 构建上下文仅含自身与旁侧 `codehull-api`，不烘焙配置；chart version `0.0.0`，wharf 盖 marker，ConfigMap 将 `codehull.toml` 挂入 bootstrap initContainer 与 api。镜像为 Debian trixie（glibc 2.41），不低于 wharf ubuntu-24.04 构建机 glibc 2.39。`bootstrap` 先于 `api` 跑并将 sudo 留在 `api` 永不挂载的卷；`api` 在 `CODEHULL_OIDC_ISSUER` 可达前拒绝服务。
- `deploy/compose.yml` 是唯一 compose 入口。项目名 `codehull-<lane>`（`PERISH_LANE`，默认 `main`）；服务/卷/网络带 `perish.owner` 与 `perish.lane`；不发布宿主机端口；短名 `pg`/`silo`/`api`。仅 `api` 以 `api.codehull.internal` 加入共享 `perish-<lane>`；`CODEHULL_OIDC_ISSUER` 默认同 lane ensign `http://api.ensign.internal:8080/api`。Silo 为对象存储；一次性 `bucket` 建 `codehull` 桶。lane 资源属己时可 `ps`/`logs`/`exec`/`down -v` 重建；宿主机配置、全局工具链、凭据、Integration 检出与其他 lane 在界外，遇阻停报。`perish-<lane>` 网络与卷标签 `perish.owner=perish`，`--profile stack up` 前创建；codehull 只读卷上 `ensign/codehull.key`。
- `apps/web` 回归时组件在 `apps/web/src/lib/components`，无样式，可复用视觉行为取自 Design runtime；版本钉在 `pnpm-workspace.yaml` catalog，依赖仅 `catalog:`。

## Non-goals

- Gitea 或 Forgejo API 模仿（路径或 payload）；Forgejo 不是实现、夹具、适配器、回退或对接目标。
- 阶段表未命名的业务代码；平面以出现在表中挣得代码。
- 字节进 keel，或元数据真值进 MinIO；各平面自有其半。
- 越过红色 act 推进阶段；引擎变通落在本仓而非 keel Issue。
- 调用方空间认证（2FA、passkeys、外部登录）——门在 seam；Codehull 不签发身份。
- Charted scope 建模、次要单位（秒表、钉 Issue、模板、wiki、头像）、分支删除、rebase/auto-merge/merge queue/合后删分支、protocol v2/atomic push/push options、可陈旧派生状态、门的 dry-run——见 `DESIGN.md` 命名理由。
- 手工发布或绕开 Plumb/wharf；在产品 lane 内修补宿主机或其他 lane。

## Authorities

- [DESIGN.md](DESIGN.md)：边界为何移动、托管先于集成、协议而非厂商形状、闭包规模、不欠何物、门不能做什么、债务记在何处的唯一产品设计权威。
- [plumb.toml](plumb.toml)：仓库布局白名单、发布权威 `https://releases.codehull.perish.uk`、双可执行物（`codehull` 全目标归档安装；`codehull-api` 仅 linux 且 `install = false`）、OCI `ghcr.io/perishlab/codehull`、chart `oci://ghcr.io/perishlab/charts/codehull`、Ectropy grants 与 sidecar 拓扑。
- [PerishLab delivery governance](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)：组织级 Issue、PR 与交付治理。
- `keel` 仓 `AGENTS.md` 与源码：资源、grant、生命周期、事务与存储引擎规律。

### Gaps

- H1 未闭合部分（冲突呈现、跨仓提案、草稿提案、无界 git 进程、整缓冲 http 体、引用曾接受后遗弃的对象）记在 PerishLab/codehull#11；H2/H3 仍为做而非记。引擎缺口开 keel Issue，禁止本地账本或变通。

## Verification

- 宪章或公开语义改动后执行 `plumb affirm --write`，使 `.plumb/affirmed.toml` 与 `AGENTS.md`/`plumb.toml` 一致。
- `runseal :liberte plumb doctor .`：对 `document.charter-skeleton`、`document.unstructured-whitelist`、`document.bailiwick-indexed`、`structure.seat-affirmed`、`unknown to the skeleton` 零告警。
- 每次提交由预提交 `plumb guard` 对精确暂存树取证；`plumb guard .` 显示所跑内容。触及 chart 时手工 `helm lint`。
- Acts：`--test acceptance` 进程内驱动生产路由 `api::router`（仅 git/ssh 传输经测试持有的 socket）；`--test smoke` 保留真实 `codehull-api` 做健康检查与双权威重建重启。tools 配置文件 runner：`docker compose -f deploy/compose.yml --profile tools run --rm runner cargo test --locked -p api`（`codehull_acts` 库与 Silo；检出只读挂载，cargo registry/target 在 lane 卷）。`meet` 证明与 ensign 的握手：`docker compose -f deploy/compose.yml --profile tools run --rm meet`。
- 本地栈：`cargo build --release --locked --bin codehull-api`，复制二进制至仓根，再 `docker compose -f deploy/compose.yml --profile stack up --build`（须先建带标签外部 `perish-<lane>` 网络与卷；ensign 栈先起）。

## Exit

- 改动在非 `main` 分支；预提交 `plumb guard` 通过并携带 `Plumb-Guard-Proof` trailer（严禁 `--no-verify`）；`plumb doctor .` 对骨架与席位确认类 finding 零告警。
- 修改严格落在授权路径内；工作区无未跟踪残留；受影响约束已回写本宪章并经 `plumb affirm --write` 确认。
- Issue 驱动变更经 Concord Member 交付；无 Issue 承载的工作用 `plumb land`。合入后立即退役席位。

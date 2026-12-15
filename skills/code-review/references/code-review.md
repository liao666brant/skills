# 代码审查

## 确定代码审查范围

将用户提供的 commit SHA、分支名、tag、`main` 或 `HEAD~N` 作为固定点，并将其视为不可信输入。不要把原始值拼接进 shell 命令；通过宿主提供的参数边界或已引用变量将它作为单个参数传递。先将固定点和本次审查的 `HEAD` 分别解析为 commit SHA，后续命令只使用解析结果。下面的 `$fixed_point` 表示已由宿主安全赋值的单个参数：

```bash
base_commit="$(git rev-parse --verify --end-of-options "${fixed_point}^{commit}")" || exit 1
head_commit="$(git rev-parse --verify --end-of-options "HEAD^{commit}")" || exit 1
git log --oneline "${base_commit}..${head_commit}" --
git diff --check "${base_commit}...${head_commit}" --
git diff --find-renames "${base_commit}...${head_commit}" --
```

三点 diff 自动以固定点和已冻结的 `head_commit` 的共同祖先为基准，适合分支或 PR 审查。任一解析失败时立即停止并说明原因；diff 为空时说明没有可审查的变更，不臆造审查结果。

用户未给固定点时，按请求语义选择范围：

- **PR、分支或已提交变更**：使用当前环境明确提供的 PR base、合并目标或比较基线。没有可验证的基线时，向用户询问固定点；不要猜测 `main` 或远程跟踪分支，也不要退化为未提交改动。
- **其他审查请求**：默认审查当前未提交改动。

默认未提交模式下，先记录并审查已跟踪文件的最终工作树状态：

```bash
git status --short
git diff --check HEAD
git diff --find-renames HEAD
git ls-files --others --exclude-standard -z
```

`git diff HEAD` 同时覆盖已暂存与未暂存的已跟踪变更。逐个将非忽略的未跟踪文件作为新增内容读取，并用等价的 no-index diff 审查。`-z` 的结果必须以 NUL 为边界逐项消费，不得先转换为普通文本或使用按空白拆分路径的循环：

```bash
git diff --no-index --check -- /dev/null "$review_file"
git diff --no-index -- /dev/null "$review_file"
```

`--no-index` 发现内容差异时返回 1 是正常结果，不代表命令执行失败；用 `--check` 的诊断内容判断空白错误。文件路径必须作为已引用的单个参数传递。若已跟踪与未跟踪变更均为空，说明没有可审查的未提交改动。用户明确指定固定点时，始终改用该固定点的三点 diff。

**完成条件：** 已记录固定点与审查 HEAD 的 SHA，并冻结对应的三点 diff，或已记录未提交改动的完整最终状态；范围无效或为空时已说明并停止。

## 收集证据

先读完整 diff，以及存在固定点时的提交列表，再按需要读取受影响文件的上下文、调用方、测试和配置。不要只凭 diff 中的一行推断行为。

固定点模式下，代码上下文、调用方、测试、配置和自动发现的仓库内需求、规范文件，均从 `head_commit` 的文件树中查找并读取，例如 `git show "${head_commit}:path/to/file"`；比较原行为或读取已删除文件时，使用本次三点 diff 的共同祖先版本。保持工作区现状。

用户显式指定的需求或规范来源优先，按其指定的内容或版本取证；聊天文本、外部网页或用户指定的工作区文件须标明来源及其与提交快照的关系。

按以下优先级寻找需求来源：

1. 用户直接提供的需求文本、路径或链接；
2. 提交信息中的 issue、PR 或 MR 引用，以及指向的本地设计或需求文件；
3. `docs/`、`specs/`、`.scratch/` 及与分支或功能名称相符的本地文档。

只用当前环境已有的网页或代码托管平台能力读取 issue、PR 或 MR，不为此安装或配置工具、登录服务或绕过访问限制。按以下分支处理：

- **正文可读**：只把实际读取到的内容作为需求证据。
- **用户明确要求按需求验收，但正文不可读**：说明缺失来源并询问一次；来源补齐前，Spec 轴未完成。
- **其他审查没有可用需求来源**：将 Spec 轴标记为“无可用需求说明”并跳过；跳过不算通过。

再查找仓库规范来源，例如根或相关目录的 `AGENTS.md`、`CLAUDE.md`、`CONTRIBUTING.md`、`CODING_STANDARDS.md`、README、架构文档和语言/工具配置。嵌套目录规则优先于根规则；仓库明示约定优先于下面的通用坏味道提示。

**完成条件：** 已记录实际读取的需求与规范来源及其版本边界，并标记不存在或无法读取的表面。

## 审查标准

### 规范（Standards）

报告可由代码审查发现、且自动化工具未必会拦截的实质问题。优先检查：

- 已记录约定是否被违反；每项必须引用规则文件和具体要求。
- 新旧行为的边界、错误处理、资源释放、并发与数据完整性是否被破坏。
- 输入、权限、敏感信息、注入面和不安全默认值是否引入风险。
- 变更是否出现 Fowler 坏味道：Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest。
- 测试是否覆盖本变更新增或修改的关键行为；只在现有测试策略或风险明确要求时将缺测试报为问题。

坏味道只是判断提示，不是硬性违规。若仓库规范、已有模式或需求明确接受该取舍，不要报告。也不要重复报告格式化、lint、类型检查或 CI 已可靠强制的纯工具问题。

### 需求（Spec）

逐条核对可用需求，寻找：

- 缺失、部分实现或行为与需求不符；
- 看似实现但在边界条件、错误路径或数据流中不正确的内容；
- 没有需求依据的行为、API、配置或抽象扩张。

需求不明确时明确不确定性，不把合理的实现选择伪装成缺陷。需求缺失或不可读时，按“收集证据”中的分支标记跳过或未完成，不以猜测代替审查。

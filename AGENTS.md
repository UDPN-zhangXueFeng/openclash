# Repository Guidelines

## 项目结构

本仓库是 OpenClash / Mihomo 的规则与配置集合，不是应用代码库。

- `openclash-full-*.yaml`：从路由器导出的完整配置快照（文件名格式 `openclash-full-YYYYMMDD-HHMMSS.yaml`）。当前只保留最新的 2 份。
- `config.yaml`：公开配置模板，内容与最新的服务器导出配置保持一致，但必须移除真实订阅链接。
- `zhi_proxy.list`：自定义直连规则集（classical 格式），由主配置 `rule-providers.proxylite_zhi` 引用，并在 `rules` 中以 `RULE-SET,proxylite_zhi,直连` 生效。
- `custom_proxy.list`：自定义代理规则集（classical 格式），由主配置 `rule-providers.proxylite_custom` 引用，并在 `rules` 中以 `RULE-SET,proxylite_custom,🚀 默认代理` 生效。
- `Airport4.yaml`：本地 `type: file` 的 proxy-provider 节点源，包含私有节点信息，不要提交。
- `installation.yaml`：OpenClash 本地安装信息，不要提交。
- `README.md`：私有订阅安全处理流程。

`.gitignore` 忽略了本地私有配置和运行时文件（`config.local.yaml`、`config.private.yaml`、`Airport4.yaml`、`installation.yaml`、`openclash-full-*.yaml` 等）。`config.yaml` 已被 Git 跟踪，按公开模板维护。

## OpenClash 服务器

- 服务器：`10.0.7.29`，SSH 端口 `22`，用户 `root`。
- 密码属于敏感信息：**不要写入 `AGENTS.md`、README、配置文件或任何提交记录**；连接时向用户获取，或使用仓库外/本地未跟踪的安全凭证。
- 当前生效配置路径：`/etc/openclash/config/config.yaml`（由 OpenClash UCI 项 `openclash.config.config_path` 指定）。
- `/etc/openclash/config.yaml` 是 OpenClash 生成的运行配置副本，不要把它当作编辑入口。
- 修改服务器配置后先校验再重载：

  ```sh
  /etc/openclash/core/clash_meta -t -f /etc/openclash/config/config.yaml
  /etc/init.d/openclash restart
  ```

- 如修改规则集对应的远端 raw 文件，需要先 `git commit` + `git push`，服务器拉取到最新规则后才会生效。

## 修改配置的工作流

1. 自定义直连规则只在本地 `/Users/rnail/orca/openclash/zhi_proxy.list` 修改。
2. 自定义代理规则只在本地 `/Users/rnail/orca/openclash/custom_proxy.list` 修改。
3. 需要改服务器上的 OpenClash 主配置时，通过 SSH 连接 `10.0.7.29` 修改 `/etc/openclash/config/config.yaml`，校验通过后重载服务。
4. 每次服务器配置改完，立即导出/同步一份完整配置到本目录，命名为 `openclash-full-YYYYMMDD-HHMMSS.yaml`。
5. 同步后本目录只保留最新的 2 份 `openclash-full-*.yaml`，删除更早的快照。
6. 将本目录 `config.yaml` 更新为与最新导出配置一致，但必须去掉真实订阅链接：
   - 清空 `proxy-providers.*.url`（写成 `url: ""`）或替换为脱敏占位内容；
   - 确认没有其他订阅 URL、token、私人端点残留；
   - 健康检查地址（如 `generate_204`）不属于订阅链接，可保留；
   - 提交前用 `git diff` / `grep` 再次确认 `config.yaml` 中没有任何真实订阅地址。

## 规则存放约定

- 个人自定义直连规则放入 `zhi_proxy.list`。
- 个人自定义代理规则放入 `custom_proxy.list`。
- 需要指定专用策略组的规则（例如 `💹 Polymarket`、`🚀 X/xAI`、`✨ Gemini`）保留在主配置 `rules` 中内联，因为 `custom_proxy.list` 通过单条 `RULE-SET` 统一绑定 `🚀 默认代理`，无法为单条规则指定不同策略组。
- `*.list` 是 classical 规则集：每行只写规则类型与匹配条件，**不要**在行尾追加策略名或策略组（如 `DIRECT`、`直连`、`🚀 默认代理`）；最终策略由主配置中的 `RULE-SET,<provider>,<策略组>` 决定。`IP-CIDR` 可按需追加 `no-resolve`。
- 规则文件按用途分组，使用简短中文注释说明来源、用途或注意事项；尽量一行一条规则。
- 修改规则前先检查主配置内联规则与两个 `.list` 是否存在重复或冲突；同一规则尽量只维护一处。
- 规则类型使用大写形式，如 `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`、`IP-CIDR`、`PROCESS-NAME`。
- YAML 使用 2 空格缩进，尽量保留现有键顺序；文件名使用小写与下划线。

## 本地检查命令

本仓库没有 `package.json`、构建流水线或自动化测试运行器，使用轻量检查：

- `git status --short` / `git diff --stat` / `git diff`：确认改动范围与规则内容。
- 检查规则集重复项：

  ```sh
  for f in *.list; do echo "[$f]"; grep -vE '^[[:space:]]*(#|$)' "$f" | sort | uniq -d; done
  ```

- 检查规则集内是否误写策略名：

  ```sh
  for f in *.list; do echo "[$f]"; grep -vE '^[[:space:]]*(#|$)' "$f" | grep -nE ',(DIRECT|直连|🚀 默认代理)(,|$)' || true; done
  ```

- 检查 `config.yaml` 是否残留真实订阅 URL：

  ```sh
  grep -nE '^\s*url:' config.yaml
  ```

- 校验 YAML 可解析，并确认 `rules` 中的每个 `RULE-SET` 都有同名 `rule-providers`：

  ```sh
  mihomo -t -f openclash-full-YYYYMMDD-HHMMSS.yaml
  ```

  未安装 `mihomo` 时，至少用本地 YAML 解析器（如 Ruby/Python）确认语法有效并检查 provider 引用。

## 提交与 Pull Request 规范

提交信息使用祈使句，常用格式为 `Add` / `Remove` / `Update` / `Comment out` 开头并说明涉及文件与原因，例如：

- `Add DOMAIN-KEYWORD entry for bsnbase to zhi_proxy.list`
- `Remove DOMAIN-KEYWORD entry for tiktokshopglobalselling from custom_proxy.list`

Pull Request 应包含：

- 路由意图简述；
- 修改的文件列表；
- 受影响的示例域名、关键词或 CIDR；
- 涉及 OpenClash 界面行为的改动时附截图。

## 安全与配置提示

- 本仓库是公开仓库：不要在 `config.yaml`、规则文件、`AGENTS.md`、提交历史或文档中写入真实订阅 URL、SSH 密码、密钥、token 或私人节点地址。
- 真实订阅只放在本地私有文件（如 `config.local.yaml`、`config.private.yaml`）或服务器配置中。
- `openclash-full-*.yaml` 和 `Airport4.yaml` 可能包含真实订阅/节点信息，保持本地未提交状态。
- 如果真实订阅 URL 或密码曾被推送，视为已泄露：先轮换/重置凭证，再重写 Git 历史并强制推送；仅添加 `.gitignore` 不能消除已公开的历史记录。

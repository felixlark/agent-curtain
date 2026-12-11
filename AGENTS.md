# agent-curtain 项目组规则

## 项目身份与职责

- **规范仓库**：`felixlark/agent-curtain`；归属工程部。本项目负责macOS AgentCurtain 菜单栏程序、受控 GUI 会话与安装验收。
- **主管**负责项目目标、任务分解、依赖、优先级、发布及交付闭环；**专员**按唯一主 Issue 实施成果、相称验证和证据回写。
- A2A 按接收方角色分流：接收方是主管时一律走 Codex Queue，省略 `--resume`，不打断主管当前回合；接收方是专员时一律用官方直投（`send_message_to_thread`／Steer／Send now），允许打断，禁止改用 Queue。跨组织正式交办仍只发目标组织主管；本组织主管对已绑定专员的首次派工、同事项续派、推进、结案和收尾均直投。主管完成当轮正式交办后立即返回：原 Issue 写入并读回、对应 Queue／直投回执齐备即结束本轮，不等待 ACK、消费、开工、构建、安装、发布或验收，不继续巡办、轮询、催办或处理同批其他待办。收到主管 Queue 后按原案办理；已有暂停、唯一 writer 和安全止损保持原状。
- 主管—专员双写闭环：主管派工前先在唯一 Issue 写清并读回目标、来源、授权、交付物、验收、责任人、唯一 writer、暂停／待答和下一动作，再向已绑定专员官方直投；A2A 必须带原 Issue 链接，并复述同版目标、交付物、验收条件、授权边界和返回要求。专员完成一轮、形成固定候选或需主管验收／决定时，先把结果、证据、固定 PR／commit head、测试、未验项和 next action 回写并读回原 Issue／PR，再 Queue 通知实际主管；不得用心跳、GitHub 自动提醒、聊天回复或专员自述替代完成 Queue。Queue 回执只证明已入队，不证明主管已消费、验收或结案。
- **ChatGPT 办公室**主管（Bot）／专员承接用户战略议事、重大取舍和跨组织正式决定。项目内部已授权事项使用 A2A，跨部门及跨项目公文使用目标 GitHub Issue／PR。
- 共用制度：[Cabinet/TEAM.md](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md)；跨端采用见[六、制度与跨端同步](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#六制度与跨端同步)和[12.4 制度与跨端同步](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#124-制度与跨端同步)。

## 专业合同

保持 GUI 权限、用户可见状态、物理输入拦截及恢复场景的真实测试；安装版和用户入口分别验证。

- 需要授权人决定的事项，一律在原 Issue 的「建议与选项」中按 A/B/C 列出实际影响和答后动作；单选和多选都提供「确认以上选择」，用户在该 Issue 勾选并确认或评论选择。主管和专员不在任务线程使用原生询问卡、`request_user_input*` 或自由文本选项。未答旧卡沿原 Issue 一次迁回，保留 `decision_key`、`fact_revision` 和已答状态；收到答复后由原承办继续。

- 本项目当前为 macOS 产品；如涉及真实 iPhone／iPad 的调试或验收，只使用 Ghosthand Skill／CLI，禁止 XCUITest、XCUIAutomation、Appium／WDA 或其他 UI Automation 操作真机。Simulator 的 Swift Testing、单元／集成测试和必要语义 UI 测试可用，但不能替代真机。Ghosthand 故障、设备未连接或签名／配对失败时按工具故障记录并停在阻点，禁止回退 UI Automation。真机证据至少记录 Ghosthand 版本、设备与 OS、构建号、目标旅程、关键截图／OCR、操作结果和未验项。

- 新 A2A 消息使用单行 `A2A/1 {...}` 机读尾，放在固定句下一行、消息最后一条非空行；正式派工、完成回件、卡点和结案必须带 `issue`，卡点另带 `blocker`，`reply=later` 只表示后续应回、不表示等待。旧 `A2A|do|...` 尾继续可读，不批量改写历史。
- 新 A2A 正文固定五个加粗小节，顺序为 `**结果摘要**`、`**固定候选**`、`**已完成**`、`**未完成与未知**`、`**下一步**`；标题独占一行且前后不留空行，每节只写标题一行加内容一行，正文不留空行，不用列表、引用块或表格，中文正文不混英文标签；固定句紧接 `下一步` 内容，`**回复要求**` 下一行写一条带圈序号回复顺序，A2A/1 另起一行且前不留空行。
- 普通 Issue 正文固定使用 `### 原始消息`、`### 已完成`、`### 缺口与堵点`、`### 建议与选项` 四个三级标题，按序出现且不得出现第五段；`### 已完成` 标题只写这四个字，不加长标题。`Todo` 决策卡保留“用户意图／拟定方案／待决选项”三块模板，不套四段。现有 Issue 在下一次正文更新时迁移，不批量重写。

- 需求与成果沿本仓唯一 Issue 或已登记的正式项目来源；文件、代码和规范变更提交可审查 PR，其他业务结果提供原案内的可核凭证。
- 共享 checkout、设备、发布资源在准确 writer 的安全点实施；来源按当前 GitHub commit 与获准工作树核实。
- 项目结果完成以具体需求、当前候选、实际环境、验证证据和对应目标入口为依据。
- 暂停、待决、unknown 和用户授权的事实以原 Issue／PR 与正式控制面为准，恢复前核原状态及准确责任人。

## 维护与采用

团队职位与业务权限按当前 Cabinet 正本及本仓专业规则使用。本地 Codex 从 `AGENTS.md` 与已安装方法读取，ChatGPT 通过正式 GitHub 入口按需读取。配置、实际加载和真实工作结果分别读回。

接单后按事项从 [Cabinet 十部门入口速查](https://github.com/smart-shadow/Cabinet/blob/main/data/department-skill-catalog.md#十部门入口速查)选择部门英文名 Skill。工程事项先加载 `Development`，实施前加载 `professional-engineering-baseline`，再按影响面选择叶 Skill。主管派工和专员直接接单使用同一入口，沿原案的授权、责任和验收边界办理。

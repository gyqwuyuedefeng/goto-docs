---
document_type: change_set_completion
change_set_id: CS-20261202-2ee37da9-2ae9-4dce-9eab-5a15483e4de6
related_change_set_ids: []
outcome: completed
closed_at: 2026-12-02T13:27:01+08:00
---

# GOTO 悬浮助手接入 DeepSeek 与真实绘图完成总结

## 结果摘要

已把小助手接入 GOTO 散点绘图页，使用用户指定的 `deepseek-flash`，完成真实模型调用、参数修改、R 绘图、撤销重绘及刷新保存验收。助手为右下角可收起、可拖动的 344 × 440 像素浮窗。用户随后要求扩充 Playwright 用例，本轮已扩展为 19 个具名场景，19/19 通过、0 失败、0 跳过；沿用同一变更集更新本总结。

代码已合入本地 `goto-web/master` 和 `goto/master`，未推送或部署线上。测试服务已通过各自前台会话关闭，端口已释放；临时登录页逐字节恢复，测试记录和专用绘图目录已清理。三个任务 worktree 已移除，任务分支保留。完成总结保存在主文档仓库，随当前变更集提交。

当前交付范围是散点图样式调整的真实闭环。上传后自动选分析方法、跨模块导航、批量出图、全站图形覆盖及服务器对话存储不属于本轮实现。

## 原因与目标

用户希望助手在原有软件中随时打开、识别当前图形，通过简短对话完成调整，不再增加独立完整页面。用户选择“直接接入 GOTO，测试真实绘图与撤销”，提供测试密钥，并明确指定模型。

验收标准：使用本次独立本地服务，从登录和新建图入口操作；由真实 DeepSeek 调用产生样式动作，每次只提交一次现有绘图请求；收到实际新图片后才提示完成；改大小、改配色、保留灰色、撤销、刷新保存均有断言。不得用模拟图片或接口成功代替 R 计算结果。

## 设计决策

- 复用绘图页的参数联动、保存、提交、Redis Stream、Rserve 和 WebSocket 完成通知，不另建绘图或任务系统。
- 模型只返回受控样式动作；前后端校验当前可编辑参数，后端额外校验登录、绘图权限和图形归属。模型不能执行 SQL、R 脚本、文件操作，也不能直接写数据库。
- 只发送样式值及最近对话，不发送数据表、文件内容或 R 包源码。密钥仅由后端进程注入，浏览器和 Git 中均不保存密钥。
- 使用原生 HTTP 客户端连接固定官方端点，非思考模式和有界超时满足当前测试，不引入智能体框架、多模型路由或新数据表。
- 撤销保存联动后的完整参数快照，再走真实绘图。等待模型期间若用户手动修改或换图，丢弃旧动作，保护现有修改；只有成功终态及新的结果版本同时满足才提示图片已生成。

## 实际变更

### goto-web

- 新增 `PlotAssistant.vue`、样式控件工具及助手 API；仅在散点图组且后端启用时展示入口。
- 支持当前可编辑的点大小、填充色、边框色、标题、副标题及网格线宽；不开放数据、分组和统计计算修改。
- 对话按用户和图形保存在当前浏览器会话，保留最近 30 条；发给模型的历史最多 12 条。撤销快照只在当前页面内存中，刷新后不保留撤销栈。
- 绘图失败明确提示并保留参数与恢复入口，不把旧图片当成本轮成功结果。
- 保存真实链路用例 `tests/e2e/plotAssistant.playwright.cjs`，增加组件和参数校验单元测试，保留既有绘图测试断言。

### goto

- 新增 `/api/assistant/status`、`/api/assistant/chat` 及模型、权限、参数校验服务；适配项目实际 Fastjson HTTP 转换器与 Jackson 内部对象之间的转换。
- 模型固定为 `deepseek-flash`；普通说明提示词默认简短中文，隐藏内部字段名。上游鉴权、余额、限流、超时等错误转为不含密钥的提示。
- 未修改现有绘图算法、任务消费流程、共享模板、生产配置或数据库结构。

### 启用与手动测试

在启动 `system` 的进程环境中配置 `GOTO_ASSISTANT_API_KEY`，由本机密钥文件安全读入，不将值粘贴到代码、配置提交或命令输出。未配置时助手入口隐藏。

按项目本地规范启动 web、system、task 和既有 WSL Rserve；system 使用 `-Denv=local -Dspring.profiles.active=home`，task 使用 `home`。前端 HTTP 和 WebSocket 同时指向本次 system。登录后进入散点图，点击右下角“小助手”，可测试“把所有点的大小调大一点”“改成蓝紫配色，保留不显著分组的灰色”，再点击“撤销上次调整”。本轮验收服务已经关闭，手动复测需重新启动。

本机模板 187 的历史示例标签标记引用了不存在的 Label 列。使用该示例手动复测时，需要先在本张图的数据集选列界面清空可选标签标记，或提供有相应列的数据；共享模板未被修改。

## 验证结果

### 版本与环境

| 项目 | 实际受验版本与说明 |
| --- | --- |
| goto-web | 最新 `0e26f73a2354669622155c8a65c4adc542279652`，首轮为 `11f85fd27f9be19d03679d49e8fe5dc3668bcafb`；生产源码自 `6fe9ca95bf7a0fa946eb3ab04d1d0c45b1d13a33` 后未变，后续只改 E2E 用例和 npm 测试入口 |
| goto | `355f576227abf17bffebf9ddb9fcb815e05f3896`；全量构建后的 system、task JAR 启动验收 |
| 本地地址 | 首轮 web 23665、system 22983、task 20737；19 项扩展轮 web `http://127.0.0.1:22641`、system `http://127.0.0.1:21175`、task 22805；现均关闭 |
| 依赖 | Java 17、home MySQL、Redis DB 1、既有 `goto_rbase_wsl`，宿主机 Rserve `127.0.0.1:6987`；HTTP/WS 均连接本次 system |
| 临时修改 | 仅任务 worktree 的登录页按规范临时复制，结束后 SHA-256 和 Git 差异检查均确认恢复；不计入提交 |

开发前通过 Windows Git 获取并核验的基线：goto-web `203d8b38ba4218b7cd72358c9ae77f1ada1acfb1`，goto `733e53fbd1484fe484da34023df434c2d2966f52`，goto-docs `d8f16dfb6ca7e37a266b47682913d552b9cdab54`。本轮恢复后再次获取确认没有远端基线变化。代码任务工作区与最终本地基线 HEAD 一致。

R 包每次独立真实验收前均重新同步、串行安装并核验，最后一次额外确认宿主机协议握手 `Rsrv0103QAP1`。安装来源为远端已核验提交的本地隔离快照，未覆盖主仓库在途修改：gotoBase `6c6cea1bb60d0bb5c3b205cb3925b14bc04498b4`、gotoTools `327ee06c82bb9fa28ab571c2fcdf8440564283ef`、gotoStat `961c83e48e67b5f8152ab2b3100dc68d72fefcaf`、gotoPlot `1b500324f63ebee1560ca9a3473ecdecc0b6da80`。四包均加载自 `/usr/local/lib/R/site-library`，版本 0.1.0，散点绘图导出函数可用。首轮五次及扩展轮一次已记录的临时安装源码快照已清理，未外发 R 源码。

### 开发测试与构建

- 前端五套相关单元测试 73 项通过，包含助手组件、参数校验及既有绘图提交、上传、SVG 下载测试。生产构建通过，4 项既有警告。证据：`/tmp/goto-assistant-polish-front-tests.log`、`/tmp/goto-assistant-front-polish-build.log`。
- Java 经 WSL 安全包装器执行最终全量 `clean install`，BUILD SUCCESS：common 170、system 386、task 214 项实际执行通过，0 失败、0 错误；task 另有 13 项按原有配置关闭的 Redis 集成/性能测试未运行。本次新增 9 项测试通过。
- Java 构建命令使用 `run-wsl.sh --project <本次Java工作区> --log /tmp/goto-assistant-polish-maven.log --lock-wait-seconds 0 -- -B -ntp clean install`；临时设置文件和包装器环境仅用于本机依赖下载及 VPN 预检，不使用 deploy 或跳过测试参数。
- 源码依赖按 Rsession → freedom-public → goto 构建；公共依赖 144 项测试通过。Rsession 使用现有固定版本 g-3.1.8 的本地提交 `8452e02fb6178361d1ccfa134dd5daee1ba8013e`，freedom-public 使用本轮远端提交 `810bef3f07612631a1fe884559db7754b1a34924`。
- system、task 正常启动，无致命启动异常；匿名访问助手状态接口返回 401。最终通过各自会话 Ctrl-C 关闭，三个实际端口均确认不再监听。

### 补充的 19 项 Playwright 验收

本轮从已验证基线恢复原前端任务 worktree，仅修改 `tests/e2e/plotAssistant.playwright.cjs` 和 `package.json`，增加 `npm run test:assistant` 入口。没有修改产品逻辑、Java 或 R 源码。前端两套助手单元测试复跑 13/13 通过，日志 `/tmp/goto-assistant-extension-baseline.log`；Java 使用与上一轮受验 JAR 的 SHA-256 完全一致的 Maven 安装制品，未重复构建未变化的 Java。当前模板 187、图形组 17 和 43 项关联字典选项重新只读核验，目标参数均可编辑。

扩展用例在已合入的最新版本上执行，首次整套运行即 19/19 通过，退出码 0，0 失败、0 跳过。其中 3 项故障注入检查错误保护，其余场景使用真实页面、服务和模型；正常绘图不 mock 模型或结果。对模型响应的延迟只用于稳定复现手动编辑竞态，返回内容来自真实 DeepSeek。

| 序号 | 场景 | 验证方式 | 结果 |
| --- | --- | --- | --- |
| 1 | 未登录不能访问助手接口 | 真实 API | 通过 |
| 2 | 登录后状态接口仅返回启用状态和模型名 | 真实 API | 通过 |
| 3 | 浮窗默认收起且支持展开、拖动和再次收起 | 浏览器交互 | 通过 |
| 4 | 空白输入不能发送也不提交绘图 | 浏览器交互 | 通过 |
| 5 | 原有入口真实生成基线图片 | 真实 R 绘图 | 通过 |
| 6 | 纯对话使用真实模型且不修改图形 | 真实模型 | 通过 |
| 7 | 忙碌时阻止重复发送且调大点只真实绘制一次 | 真实模型 + R 绘图 | 通过 |
| 8 | 真实修改蓝紫配色并保留灰色和点大小 | 真实模型 + R 绘图 | 通过 |
| 9 | 按钮撤销恢复配色和边框并真实重绘 | 真实 R 绘图 | 通过 |
| 10 | 标题和网格调整使用真实模型及绘图 | 真实模型 + R 绘图 | 通过 |
| 11 | 自然语言撤销恢复标题和网格并真实重绘 | 真实模型 + R 绘图 | 通过 |
| 12 | 模型错误后解除忙碌并可再次真实对话 | 故障注入与恢复 | 通过 |
| 13 | 晚到的真实模型建议不能覆盖用户手动修改 | 延迟真实模型响应 | 通过 |
| 14 | 手动编辑后撤销保护用户修改 | 浏览器交互 | 通过 |
| 15 | 非法模型动作不能部分应用或触发绘图 | 故障注入与恢复 | 通过 |
| 16 | 绘图被拒绝不把旧图当成功且可撤销恢复 | 故障注入与恢复 | 通过 |
| 17 | 刷新后参数及对话持久化而撤销栈清空 | 真实页面与保存状态 | 通过 |
| 18 | 不同图形的对话记录互相隔离 | 真实页面与保存状态 | 通过 |
| 19 | 清空对话不改图且刷新后保持清空 | 真实页面与保存状态 | 通过 |

本轮真实绘图任务 7 次，全部由本次 task 消费并 ACK；故意拒绝的绘图请求未进入后端。两个专用记录 `386386606589739008`、`386387236989435904` 已通过应用接口删除，两个对应本地目录已清理。临时登录页恢复后校验原始 SHA-256 和 Git 差异，web/system/task 均 Ctrl-C 退出并确认端口释放，恢复的前端 worktree 也已再次正常移除，任务分支保留。

运行命令：在前端根目录执行 `npm run test:assistant`。前提仍是按规范重新准备 R 包并启动本次独立 web/system/task；通过环境提供 `ASSISTANT_BASE_URL`、`ASSISTANT_SYSTEM_URL`、新建临时目录 `ASSISTANT_OUTPUT_DIR`、`ASSISTANT_PLAYWRIGHT_MODULE`、`ASSISTANT_CHROMIUM`、仅进程内的 `ASSISTANT_LOGIN_CODE`，并设置 `ASSISTANT_REUSE_EXISTING_SERVER=false`。模型密钥只在 system 进程中。本轮临时运行器为 `/tmp/goto-assistant-e2e.py`，结果在 `/tmp/goto-assistant-e2e-but0k1iw`。

持久证据：[19 项逐项结果](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/Playwright扩展19项/assistant-result.json)、[版本、消息与清理核验](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/Playwright扩展19项/verification.json)、[本轮恢复后截图](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/Playwright扩展19项/assistant-undo.png)。

### 首轮五项真实浏览器验收

执行已提交的 `node tests/e2e/plotAssistant.playwright.cjs`，由本次临时运行器注入独立地址、全新临时输出目录、浏览器路径和内存中的本地登录验证码，`ASSISTANT_REUSE_EXISTING_SERVER=false`；模型及绘图接口均未 mock。

最终执行 `python3 /tmp/goto-assistant-e2e.py` 退出码 0，输出 `/tmp/goto-assistant-e2e-rfx75pwc`，五项断言全部通过：

| 场景 | 实际结果 |
| --- | --- |
| 新建散点图并绘制基线 | 状态 4，点大小 3，按分组名称建立橙/青/灰配色基线 |
| “把所有点的大小调大一点” | 真实模型动作将大小改为 5，生成新图片 |
| “改成蓝紫配色，保留不显著分组的灰色” | Up-regulated 为 `#5688C7`，Down-regulated 为 `#9A74BE`，Not significant 保持 `#A1A1A1`，大小仍为 5 |
| 点击撤销 | 恢复橙/青/灰填充色及对应边框色，大小仍为 5，重新生成图片 |
| 刷新页面 | 保存值与撤销后相同，本图对话仍可见 |

每次助手操作只提交一次绘图，图像哈希随实际调整变化。最终记录 `386362956742393856` 的四次任务均由本轮 task 消费并 ACK，消息 ID 集合一致；R 结果产物实际存在：Scatter.pdf 244046 字节、Scatter.png 127235 字节、Scatter.svg 3116004 字节。记录通过应用 API 删除成功，专用本地目录随后精确清理。未改动历史用户绘图。

必要截图和不含凭据的 JSON 证据另存于 [桌面验收目录](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202)。原始运行日志仍在本机临时目录，不将可能含业务内容或 R 命令的日志作为外发附件。

### 集成与工作区收尾

两份代码已逐次快进合入各自 master，检查最终 diff 和变更集 trailer。实际合入源码完成开发测试、构建及最终真实 E2E。前端后续仅调整 E2E，最终用例在最新合入提交执行通过。随后扩展为 19 项，再次在 `0e26f73` 合入结果全部通过。前端主仓库干净；Java 主仓库原有未跟踪的 Windows 风格目录保持原样，未纳入本次提交。

证据保存、登录恢复和服务关闭后，通过 `git worktree remove` 移除 `goto-web/feat/066-deepseek-plot-assistant`、`goto/feat/043-deepseek-plot-assistant` 的精确任务目录，未使用 force。文档任务 worktree `goto-docs/feat/046-deepseek-plot-assistant` 没有新增内容，HEAD 与目标基线一致，正常移除；本总结直接保存到规范指定的主文档仓库。三个任务分支均保留。

## 偏差、风险与遗留

- 本地启动准备遗漏既有账户流程要求的 HMAC 和站点 Origin，造成两次启动失败；启动日志明确显示配置校验错误。本次只在临时启动进程中补充随机密钥及允许的回环配置，不修改认证代码或生产配置。
- 初始环境检查确认了容器和 TCP 端口，但遗漏宿主机 Rserve 协议握手；task 启动暴露连接不可用。证据为容器内握手正常、宿主机无握手、docker0 缺失且现有容器 veth 没有 bridge master。用户明确授权后，仅恢复 docker0 的既有地址并接回 goto_rbase_wsl 对应接口，握手及真实 R 绘图恢复；未重启 Docker、未重建或删除容器。网桥原始消失原因待确认。
- 示例模板的 Label 标记与本机文件不一致，第一次真实绘图返回失败；仅通过本次新建图的真实选列界面取消可选标签标记后继续，未修改共享模板。该数据前提已写入可复用用例和手动复测说明。
- 早期配色断言假定数组位置代表分组，保存列标记后分组重排导致断言失真；已有绘图和模型调用仍有效。用例改为通过真实取色器按分组名称设置独立基线并逐组断言，保留“不显著组灰色不变”的要求。
- 取色器用例曾把上一个正在关闭的弹层当作当前就绪状态，提前输入导致默认红色覆盖；从失败截图和组件初始化状态定位后，改为等待当前输入框所属弹层和取色器初始化，再核验结果值。先完成仅界面的诊断，随后重新准备 R 环境并跑完整用例；界面诊断未计为真实绘图通过。
- 一次过宽的本地配置读取使已有数据库密码出现在工具输出中，这是本次操作偏差。未在代码、提交或本总结重复保存该值；后续改为选择性读取。建议更换受影响密码；本次未擅自轮换数据库凭据。用户提供的 DeepSeek 密钥未输出到工具日志或写入 Git。
- Rsession 远端未能核验，使用固定版本的现有本地源码构建；不声称它是远端最新版本。主流程全量构建和真实绘图已通过，源码版本记录如上。
- Maven 的 VPN 预检曾在默认短超时下失败，独立只读检查确认监听存在，增大预检超时后六层检查通过；具体短超时原因待确认，未为此改动 VPN 路由或防火墙。
- 本机 R 字体环境使示例坐标轴部分 Unicode 字符显示方框，截图可见；属于当前环境显示限制，本轮未改字体或算法。
- 目前只覆盖散点图样式。对话是浏览器会话记录，撤销不跨刷新；其他图形、分析流程、跨设备历史和线上部署未实施。本次未执行的 13 项既有受条件控制测试及生产环境验收不冒充通过。

## 关联资料

- [蓝紫配色实际截图](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/assistant-colors.png)、[撤销并刷新后截图](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/assistant-undo.png)、[五项验收结果](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/assistant-result.json)、[版本与构建证据索引](/mnt/h/Desktop/GOTO小助手真实接入验收-20261202/verification.json)。
- [可复用 E2E 用例](/mnt/f/IdeaProjects/goto-software/goto-web/tests/e2e/plotAssistant.playwright.cjs)、[悬浮助手组件](/mnt/f/IdeaProjects/goto-software/goto-web/src/views/goto/plot/type/components/PlotAssistant.vue)、[后端入口](/mnt/f/IdeaProjects/goto-software/goto/system/src/main/java/com/freedom/rest/PlotAssistantController.java)。
- goto-web 提交：`8501643` 接入助手，`3836723` 补充验收与认证保护，`6fe9ca9` 修复长标题布局，`36261a8` 完善失败清理，`86d3d81` 修正示例标签前提，`eca5114` 按名称准备配色，`11f85fd` 等待当前取色器初始化。
- goto-web 扩展测试提交：`f8d7559` 增加 19 项具名用例与 npm 命令，`0e26f73` 在执行前按既有空响应契约校验测试记录清理；均携带同一变更集 trailer。
- goto 提交：`1e1f8a28` 接入模型与权限校验，`355f5762` 精简默认说明回复。全部携带本变更集 trailer。
- 临时证据索引 `/tmp/goto-assistant-task.json`；网络修复快照 `/tmp/goto-assistant-r-network-snapshot-si5eusnu`。无独立设计或计划附件，沿用已确认的浮窗原型与真实绘图测试范围。

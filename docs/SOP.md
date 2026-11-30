# 销售操作与部署 SOP

## 每日使用

1. 双击项目中的 Open-JewelryCRM.command，打开销售工作台。核对页首的「本地 CRM / 飞书 CRM」、入口和模型；同一客户后续咨询使用原来的来源和编号。
2. 原样录入客户咨询。保留“预算是两件合计”“只想询问维修”“明天下午改约”等上下文。提交回执只证明收件，处理完成后客户栏会显示草稿。
3. 核对客户原话、预算口径、用途和时间。销售复制草稿并自行审阅发送。遇到“证据不支持”的作业，在“处理记录与异常复核”选择“人工核对字段”，每项填写本轮原话片段数组，未说明留空。如模型暂时未启动，恢复后点击“重新分析”。
4. 到期后在本地提醒箱或演示群跟进。关闭客户当前批次的待办；新的消息会开启新批次。若飞书返回不确定的送达状态，先查目标群，确认后在工作台选择“已核实送达”或“已核实未送达，重试”。

## 首次启用飞书

请使用专用的模拟业务租户或获准的演示表和演示群。以工作台当前数据库启用飞书后，后台会同步已处理客户，并扫描该目的地下到期的提醒；请先确认这些均为允许同步的模拟信息。

1. 在飞书开放平台创建企业自建应用，启用机器人。为应用开通目标多维表格的记录读取、新增和更新，以及字段列表读取、创建字段和“以应用身份发消息”权限，按租户要求使权限生效。
2. 创建专用多维表格及数据表，添加上述应用为文档应用并授予编辑权限；启用高级权限时检查该数据表。将机器人加入专用演示群。保存表格 app_token、table_id 和演示群 chat_id。
3. 在项目目录复制 .env.example 为 .env。将 CRM_TARGET 改为 feishu，填写 FEISHU_APP_ID、FEISHU_APP_SECRET、FEISHU_APP_TOKEN、FEISHU_TABLE_ID、FEISHU_CHAT_ID，再双击启动器。飞书 token 由服务换取并缓存。API Key 和 App Secret 只存本机。应用第一次写表时补齐 11 个业务字段，已有字段名称相同但类型冲突会报告错误；各列使用文本，只有“下次跟进时间”使用日期。
4. 要在授权演示群做一次实发验收，可在项目目录执行下面一条命令。它用本地真实 Ollama 模型，两次咨询生成并更新一行专用测试客户，将测试时钟前移，向配置的群发送一条提醒并返回记录 ID 和飞书消息 ID。保留测试行供核对。

_（运行指令略，完整部署脚本随本地演示环境提供）_

[应用访问凭证](https://open.feishu.cn/document/uAjLw4CM/ukTMukTMukTM/authentication-management/access-token/tenant_access_token) · [多维表格访问权限](https://open.feishu.cn/document/docs/bitable-v1/faq) · [机器人发送消息](https://open.feishu.cn/document/server-docs/im-v1/message/create)

## 选择提醒时钟

默认启动后即自动扫描。若要在 n8n 调整频率，导入 workflows/reminders.json，确认目标为 http://intake:8787/v1/reminders/run，点击 Publish。然后在 .env 加入 CRM_REMINDER_CLOCK=n8n，重新运行启动器。同一批次重复扫描会查 SQLite 已有的发送记录。Mac、业务容器及相应调度器运行期间可以准点提醒，设备休眠后会在恢复时补扫。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 浏览器里出现 webhook_not_ready / 404 | 在本机 n8n 确认导入的是 intake.json，工作流状态显示 Published，生产 URL 末尾为 /webhook/jewelry-inquiry。测试 URL 仅在监听期间可用 |
| 工作台出现 ollama_unreachable | 确认 Ollama 正在运行，Mac 上 ollama list 能看到 qwen3:4b；容器目标默认是 host.docker.internal:11434。可使用 README 中已经实测模型核心的本机直连模式独立演示 |
| Ollama 报 404 或模型缺失 | 将 OLLAMA_MODEL 指定为本机实际存在且支持结构化输出的模型，重启启动器，再点重新分析。示例机器已有 qwen3:4b |
| 飞书写入失败 | 核对应用发布版本、目标表编辑权、字段管理权限、11 个列名与列类型；检查 API 的错误码。纠正配置后重启并点击重试同步 |
| 草稿没出现，后续咨询也排队 | 在处理记录中查看该客户最早的待复核消息；系统按客户保护事件顺序。核对原文后提交修正，处理会继续 |
| 端口被其他程序占用 | 在 .env 改 CRM_DESK_PORT 或 N8N_LOCAL_PORT，重新运行启动器。本机直连模式默认使用 8788 |
| 想复现准确率 | 在已有缓存和依赖的 Mac 执行 python3.13 manage.py evaluate --backend cached。输出存入 .runtime/evaluation。使用 Ollama 时可运行 python3 manage.py evaluate --backend ollama，分别保留两次输出目录 |

## 运行检查

运行 `python3 -m unittest discover -s tests -v` 核对收件、并发、重试、复核、同步和提醒。运行 `python3 manage.py demo` 复现固定输入。工作台展示最近 100 条消息、客户和提醒，更多数据仍在 SQLite 中。演示结束使用 `docker compose stop` 保存容器卷。

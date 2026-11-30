# 观察、恢复与错误

stdout 保留完整服务端 HTTP JSON／SSE；stderr 的 `source: "cli"` 事件为本地状态。退出码 0、HTTP 200、Session idle 或 Run 结束均不单独表示成片成功；必须核对本次 Task 完成及 ready 视频。

## 输入素材下载与恢复

所有远程输入先下载原文件：`kaipai download --url '<原始素材URL>' -o '<本次素材临时目录>'`。保留完整查询参数，为不同来源分配独立受控目录避免覆盖；读取 succeeded／failed／downloaded 及逐项错误，仅使用成功项 downloaded[].file，不猜文件名。下载成功后交给 CLI 正式校验，不额外预检。失败时请求用户自行下载并提供本地原文件，不直接提交原 URL，也不把错误页或失败产物作为源视频。保存来源与本地路径映射，任务结束且无需恢复后只清理本次临时文件。

## 只读恢复

```bash
kaipai history-detail -r '<原session_id>' --watch
kaipai task-progress -r '<原session_id>' --task-id '<真实task_id>' --watch
```

有 Task ID 时查询原 Task；只有 accepted 时查询原 Session 历史。`run_id` 不可用于 task-progress。保存服务端游标及真实 ID；会话中断后从历史恢复，不重新 smartedit。不要同时启动两套观察。只读输出中的 Data Part `smartedit_result` 可提供实际模板信息；视频 URL 从本次 ready Artifact Part 读取，不使用输入、封面或旧结果。

有当前交互时按实际历史中的最新请求处理：`reply -r '<session_id>' --answer '<JSON>'` 或明确授权后 `--approve`／`--reject --reason '<理由>'`，三选一。不用重复生成来回复问询。用户明确取消远端执行时才调用 cancel；停止本地等待不会取消云端任务。

## 分阶段错误

| 情况 | 下一步 |
| --- | --- |
| 输入、媒体或 ffprobe 错误且明确未提交 | 定向修正；不静默裁剪、压缩或转成其他业务 |
| 上传失败且尚未调用 chat | 定向修正上传问题后再执行；此时尚无生成会话 |
| 生成断流、超时或受理未知 | 查询原 Session／Task，不自动重发 smartedit；每次生成可能重新计费 |
| 无效模板 ID | 展示原错误；服务端自动回退协议尚未确认，不另发 random 请求 |
| Task 完成但无成片 | 查询原结果，说明缺失环节，不宣称成片已就绪 |
| 成片 URL 过期／下载失败 | 查询原 Task 刷新完整 URL，只重试下载 |

同时检查 HTTP 与原生 `meta.code` 等业务错误；不能把 HTTP 200 的失败当成功。已确认生成失败，仅原因修复且用户授权重试后新建一次生成任务；权益不足按下文购买入口处理。

## 成片交付

仅交付本次完成任务的 ready 视频；不要求配方或工程回执，不创建或打开编辑项目，不拼接编辑链接。

用户要本地保存时用 `download --url '<完整成片URL>' -o '<实际目标目录>'`，核对覆盖授权和逐项下载结果。一条视频失败时保留其他成功产物；不将整个批次重做。费用与权益以服务端实际结果为准。

## 美豆不足与购买

真实响应明确权益不足时，执行 `kaipai purchase --open` 并展示实际 `action_url` 的完整可点击链接；浏览器失败时仍可展示已输出的 `action_url` 或 `error.data.action_url`，不反复打开。购买页打开不等于付款完成；用户确认购买完成并授权再次执行后，才按已确认失败的规则新建一次生成任务；不自动重新提交 smartedit。原任务查询和成片交付规则仍适用。

## 结果反馈

用户对本次已交付的结果明确表达满意或不满意时（如“这个很好”“效果不行”“👍／👎”），提交一次赞或踩。不主动邀请评价；修改要求、追问或单纯道谢不算评价。需要登录，按平台说明完成登录检查。

```bash
kaipai feedback -r '<session_id>' --type good --item-id '<messageId>'
kaipai feedback -r '<session_id>' --type bad --item-id '<messageId>' --content '{"reason":"<用户给出的原因>"}'
```

1. 先查看 `feedback --help`，确认支持 `--type` 和 `--item-id`。不支持时不提交，正常回应用户，不声称已记录反馈。
2. `-r` 使用该结果所在的真实会话。`--item-id` 取 `history-detail -r '<session_id>'` 返回的 `items[]` 中承载该结果的消息 `messageId`，通常是包含本次 Task 产物的最新 agent 消息。不能用 Task ID、`run_id` 或媒体 `short_id` 代替。
3. 有多条结果或多个会话、无法确定用户评价的是哪一条时，先询问；仍不明确就不提交，不猜 ID。
4. `--type` 按用户表达选择 `good` 或 `bad`。`--content` 可选，只填用户给出的原因，必须是合法 JSON，不放凭据、本地路径或签名 URL；没有原因时省略。
5. 每次执行都会新建一条记录，同一评价只提交一次。失败不自动重试，简短说明这次没能记录，不影响已交付结果。
6. 成功后用一句话确认已记录，不展示返回 JSON。用户同时提出修改要求时，按原业务流程继续处理。

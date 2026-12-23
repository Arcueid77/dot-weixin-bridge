# dot-weixin-bridge

[English](README.en.md)

把本人微信 iLink 私聊接到原来的 ChatGPT dot，并把 dot 的回答发回原私聊。与飞书、QQ 一样，通过官方 Secure MCP Tunnel 连接；共享运行服务由 `dot-bridge-core` 提供，总仓库统一安装和管理。

运行扫码接入命令，用本人微信确认后，程序会保存登录凭据和本人绑定。微信 iLink 与企业微信是两个独立渠道，账号可用性取决于微信当前提供的入口及该账号的登录结果。

可以收取文字、图片、语音和文件。dot 按需读取图片、语音和文件原件，每个附件最多 5 MiB；语音有网关转写时会同时保留。MP4／WebM 视频可按原附件读取，回发时可显式选择文件。只处理明确绑定的本人私聊。

回复可选择文字、图片、原生语音或文件。文字回答最多 20,000 字符；超过一条文字的 3,800 字符时，会把完整回答作为一份 `answer.txt` 文件回复，不截断或分成多次发送。附件回复不附带说明文字。

原生语音接受已有的 SILK 或 PCM16 单声道 WAV，最长 2 分钟；WAV 在本机转成 SILK，其他音频可作为文件发送。收到的常见 SILK 语音会在本机转成 WAV；解码后的内容也受 5 MiB 限制。Linux 上可分别启用本地语音合成与转写，先用 `check_weixin_speech` 核对合成环境。

[配置与运行](docs/setup.md) · [统一安装入口](https://github.com/Arcueid77/dot-bridge) · [开发说明](docs/development.md)

可以让 dot 把收到的图片、语音或文件直接发回原私聊，例如“把这张图发回来”。桥会按附件编号读取，不需要来回传递很长的编码文本。仍需符合本渠道的格式和大小限制；无法作为语音发送的已识别音频，可以明确选择作为文件回复。

TXT、Markdown、JSON、CSV 等文本附件会提供可读的文字摘录，支持 UTF-8 和带标记的 UTF-16；过长时明确标记为截断，原文件仍可读取。PDF／Office 摘录复用受保护的 Linux 处理环境；原文件继续保留。

长附件可用 `get_weixin_attachment` 续读。文本按 `text_offset` 读取，PDF 按页、Office 按 XML 部件读取。启用本地 Whisper 后，语音可按 `start_ms` 和 `duration_ms` 分段转写。保留原 `message_id` 和 `attachment_index`，将返回的 `next` 中的全部字段传给下一次调用。遇到授权过期或没有 `next` 时停止。

运行主机可使用持续开机的 Linux 或 Windows 电脑，Linux 支持 systemd。macOS 尚未验证，欢迎试用并反馈。

## 定时消息

支持已绑定本人私聊的主动文字和固定提醒，默认关闭。管理员批准后在私有环境文件中设置 `DOT_BRIDGE_OUTBOUND=owner-text`，重启本渠道与新版聚合器，并刷新原 dot 的工具目录。提醒保存在原加密数据库中，每条最多 2,000 字符，支持一次、每天、每周、工作日和固定间隔，可暂停与恢复。

独立发送只用现有微信登录凭据，不读取或复用入站会话令牌。首次启用要用本人账号确认实际接收结果；平台明确拒绝时记录为 `rejected` 并暂停该安排，网络结果不明时记录为 `uncertain`，两者都不自动重发。现有收消息和回复订阅继续沿用。[实现与平台验证说明 / English](docs/outbound.md)。

详见[定时消息使用指南](https://github.com/Arcueid77/dot-bridge/blob/main/docs/scheduled-messages.md)。

## 处理提示、上下文与聊天内管理

在私有环境文件里设置 `DOT_BRIDGE_INTERACTION_POLICY_FILE`，指向运行用户持有的 JSON 文件。Linux 目录 `0700`、文件 `0600`；Windows 使用私有 ACL。先以本人私聊配置开始：

```json
{
  "version": 1,
  "feedback": {"enabled": true, "reaction": false, "typing": true, "streaming": false, "lease_seconds": 60},
  "context": {"max_messages": 20, "max_chars": 12000},
  "replies": {"long_text": "file"},
  "management": {"enabled": true},
  "groups": []
}
```

微信通过官方 typing 显示实际处理；原 dot 读取消息或明确开始后启动有时限的提示。完成、取消、失败或到期后清理提示。`get_weixin_context` 提供同一会话、话题和成员范围内的保留历史及引用。

本人私聊可使用 `/help`、`/status`、`/queue`、`/subscription`、`/cancel [编号]`。取消作用于尚未发送的桥接回复；发送中和结果不明的记录保留核对。订阅由原 dot／平台按真实有效期续订。

`get_weixin_reply_status` 查询最终投递：`none` 表示尚未排队，`pending` 表示已排队，`processing` 表示最终消息正在写出，`sent` 表示平台确认。处理提示有独立的租约；开始处理后仍需提交本次最终回答。`uncertain` 保持人工核对，不自动补发。

微信使用官方 typing ticket。`get_weixin_message` 或 `begin_weixin_reply` 触发真实处理提示，最终以 `reply_to_weixin` 完成；长回答保留完整文件策略。`groups` 保持空数组。

## 选项、文件和提醒管理

支持用编号文字回复一组选项，直接回复编号即可继续对话。生成的图片、音频或文件可由具备程序文件读取能力的原 dot 分块上传，经大小与 SHA-256 校验后作为原消息的最终回复。单文件上限 5 MiB，仍需满足本渠道支持的媒体类型与格式。

固定文字提醒支持工作日、固定间隔、暂停、恢复和发送历史。先核对 `check_weixin_outbound` 的开关，再按提醒编号与当前版本操作。暂停期间的旧时间点在恢复时跳过。


## 长任务、连续消息与语音

长任务开始时，dot 可调用任务工具取得编号、被动回复截止时间及剩余秒数，再保存完整结果。本人在原私聊发送 `/tasks` 查看编号，用 `/result 编号` 读取已保存的文字。结果按原消息保留期清除。发送结果不明时保留 uncertain，已完成的回复沿用原记录。

受保护交互配置支持 `queue`，例如 `{"mode":"batch","window_ms":750,"max_messages":5}`。`mode` 可选 `independent`、`serial`、`batch`，默认 independent。合并保留每条来源，并以最后一条为回复锚点。附件、引用、已开始处理的来源各自处理，会话与成员范围沿用原隔离规则。

Linux 管理员可安装本地 eSpeak NG 和受保护音频环境，配置 `DOT_BRIDGE_SPEECH_SYNTHESIS=local-espeak`、`DOT_BRIDGE_SPEECH_VOICE=zh`。原 dot 使用 `check_weixin_speech` 和 `reply_weixin_speech`，单次最多 2000 字符、120 秒。完整文字同时保存在任务记录里。

平台明确拒绝的一次性主动发送，可在本人确认后通过 `retry_weixin_outbound` 重试同一编号和当前版本。主动发送开关继续按渠道配置，重复提醒保持原来的编辑和恢复流程。原 dot 任务的停止、重置和审批通过原平台管理。

## 会话诊断

`check_weixin_outbound` 的 `session` 返回是否需要重新登录、是否观察到本人输入上下文、最近独立发送的实际结果与脱敏数值错误码。旧记录缺少证据时显示 unverified。独立主动发送沿用账号实际资格和开关，始终不借用旧被动回复的 context token。已知拒绝与 uncertain 分别保留。

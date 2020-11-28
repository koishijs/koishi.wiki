### Session

- postType → eventType
- messageType/noticeType/... → subType
- message → content
- time → timestamp

### Bot

- sendxxxMsg → sendxxxMessage
- getMsg/deleteMsg(msgId) → getMessage/deleteMessage(chanId, msgId)
- getxxxInfo → getxxx
- getMemberMap → getGroupMemberMap

### Global API

- getContextId → session.channelId
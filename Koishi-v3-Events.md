### 消息类事件

- message：收到消息
  - message/group
  - message/private

为保证兼容性，下列两个将不触发 message 事件：

- message-edited：编辑消息
- message-deleted：删除消息（对应 x_recall 事件）

### 好友类事件

- friend-add：增加好友
- friend-delete：删除好友

### 群组类事件

- group-add：创建或加入群组
- group-delete：删除或离开群组
- group：群组更新
  - group/xxx：各类子事件（对应 group-increase 等事件）

### 频道类事件

- channel-add：创建或加入频道
- channel-delete：删除或离开频道
- channel-update：频道更新


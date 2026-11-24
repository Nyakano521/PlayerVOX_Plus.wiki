PlayerVOX Plus 在检测到 **PlayerRevive** 时，会额外启用两个触发器，对应「倒地」与「被救起」。

- 依赖：可选。未安装 PlayerRevive 时不会报错，仅不启用这两个触发器。
- 双端：服务端与客户端均需安装 PlayerVOX Plus；PlayerRevive 按该模组自身要求安装。

---

# 触发器一览

| 触发器名 | 文件名 | 触发时机 |
|----------|----------------|----------|
| `pr_downed` | `pr_downed.json` | 玩家受到本应致死的伤害，被 PlayerRevive **改成倒地/流血**（尚未真正死亡） |
| `pr_revived` | `pr_revived.json` | 玩家被队友（或其它方式）**成功救起** |

文件放在语音包内：

```text
data/<pack_id>/vox/triggers/pr_downed.json
data/<pack_id>/vox/triggers/pr_revived.json
```

## 与 `death` 的关系
仅在玩家真正流血死亡/主动长按左键放弃救援时，才会播放death，倒地状态不播放death。

# 全局占用（Cooldown）
* `pr_downed` 与 `death` 一样， **享有全局占用豁免** ：即使刚播过其它语音，倒地语音仍可插播，避免「刚受伤/换弹就被挡住」从而听不到倒地语音。
* `pr_revived` 按普通触发器处理（遵守全局占用与自身 cooldown）。  
JSON 里的 cooldown 仍然生效，推荐根据实际情况，适当调大`pr_revived`的`cooldown`，避免被`low_heath_warn`抢播。

# 示例
## pr_downed.json
```json
{
  "trigger": "pr_downed",
  "cooldown": 40,
  "entries": [
    {
      "sound": "<pack_id>:downed_1",
      "weight": 1,
      "text": ""
    }
  ]
}
```
## pr_revived.json
```json
{
  "trigger": "pr_revived",
  "cooldown": 40,
  "entries": [
    {
      "sound": "<pack_id>:revived_1",
      "weight": 1,
      "text": ""
    }
  ]
}
```
`conditions` 可不写或留空；当前版本这两个触发器**没有**额外专用条件字段
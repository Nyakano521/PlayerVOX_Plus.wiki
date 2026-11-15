# Superb Warfare 联动

PlayerVOX Plus 在检测到 **Superb Warfare（卓越前线）** 已加载时，会自动启用本页两个触发器。未安装 SBW 时不会报错，只是这两个触发器不会生效。

---

## 触发器一览

| 触发器名 | 触发时机 | 条件字段 |
|----------|----------|----------|
| `sbw_reload` | 开始换弹（ReloadEvent.Pre，按下换弹并进入换弹流程时） | `gun_id` |
| `sbw_shoot` | 完成一次射击（ShootEvent.Post） | `gun_id` |

说明： 
`gun_id` 一般为枪械的**物品注册名**，格式类似 `superbwarfare:xxx`（与游戏内物品 ID 一致）。

---

## sbw_reload

换弹开始时触发。适合写换弹相关语音。

### 示例：所有枪共用一句

```json
{
  "trigger": "sbw_reload",
  "cooldown": 40,
  "entries": [
    {
      "conditions": {},
      "sound": "<pack_id>:reload",
      "weight": 1
    }
  ]
}
```
### 示例：指定枪 + 兜底
```json
{
  "trigger": "sbw_reload",
  "cooldown": 40,
  "entries": [
    {
      "conditions": {
        "gun_id": "superbwarfare:ak_47"
      },
      "sound": "<pack_id>:reload_ak",
      "weight": 1
    },
    {
      "conditions": {},
      "sound": "<pack_id>:reload",
      "weight": 1
    }
  ]
}
```
`gun_id` 请改成你实际使用的物品 ID。可在游戏中按 F3 + H 显示高级提示，查看物品注册名。

***
## sbw_shoot  
每次开火后触发。
### 示例
```json
{
  "trigger": "sbw_shoot",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {},
      "sound": "<pack_id>:shoot",
      "weight": 1
    }
  ]
}
```
按枪区分时，写法与 `sbw_reload` 相同，使用 `"gun_id": "superbwarfare:xxx"` 即可。
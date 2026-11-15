主手物品发生变化时触发（切换快捷栏、从物品栏拿出物品到手等）。

与 TACZ 的 `tacz_draw` 无关，不依赖 TACZ，适用于任意物品。

## 触发条件

- 主手物品**换成了另一个物品**时触发
- 换成**空手**时不触发
- 物品未实际变化时不触发（避免重复）

## 与 tacz_draw 的区别

不需要安装TACZ，且两者可同时存在。切 TACZ 枪时，有机会同时激活两个触发器；实际是否播放受冷却与全局占用规则影响。

## 条件字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `item` | 字符串 或 字符串数组 | 匹配的物品。支持单个 ID、物品标签、或多个 ID |

### `item` 写法

| 写法 | 含义 |
|------|------|
| `"minecraft:diamond_sword"` | 精确匹配单个物品 |
| `"#swords"`, `"#forge:foods"` | 匹配物品标签 |
| `["minecraft:diamond_sword", "minecraft:iron_sword"]` | 匹配多个物品（满足任意一个即可） |  

物品标签请按照实际游戏内道具显示的标签填写，推荐使用 [Tag Tooltips](https://modrinth.com/mod/tag-tooltips) 模组查看标签

## 示例
### 精准匹配单个物品
```json
{
  "trigger": "draw",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {"item": "minecraft:bow"},
      "sound": "<pack_id>:draw_bow",
      "weight": 1
    }
  ]
}
```
### 精准匹配多个物品
```json
{
  "trigger": "draw",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {
        "item": [
          "minecraft:diamond_sword",
          "minecraft:iron_sword",
          "minecraft:netherite_sword"
        ]
      },
      "sound": "<pack_id>:draw_sword",
      "weight": 1,
      "text": ""
    }
  ]
}
```
### 按标签匹配物品
```json
{
  "trigger": "draw",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {
        "item": "#swords"
      },
      "sound": "<pack_id>:draw_any_sword",
      "weight": 1
    },
  ]
}
```
### 精准匹配+标签匹配
```json
{
  "trigger": "draw",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {
        "item": 
        "minecraft:bow",
        "#swords"
      },
      "sound": "<pack_id>:draw_weaponds",
      "weight": 1
    },
  ]
}
```

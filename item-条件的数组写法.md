# item 条件的数组写法

本Mod除原有的「单个 ID」和「物品标签」外，现已支持**数组**：一次指定多个物品 ID，满足其中任意一个即匹配成功。

`item` 条件用于匹配触发时的物品（如 `pickup`、`draw`）。

## 三种写法对照

| 写法 | 示例 | 含义 |
|------|------|------|
| 单个 ID | `"item": "minecraft:diamond"` | 仅匹配该物品 |
| 物品标签 | `"item": "#swords"` | 匹配该标签下所有物品 |
| **数组（多 ID）** | `"item": ["id1", "id2", "id3"]` | 匹配列表中任意一个 ID |

数组使用 **OR（或）** 逻辑：当前物品等于数组里任意一项即通过。

## 适用触发器

凡是把物品 ID 作为 `extraString` 传入的触发器均可使用，目前包括：

- `pickup`（拾取）
- `draw`（切换主手物品）

`tacz_*` 系列仍使用 `gun_id` 字段，写法与原先一致（单个字符串）。

## 示例

### 1. 拾取多种矿物时播放同一语音

```json
{
  "trigger": "pickup",
  "cooldown": 40,
  "entries": [
    {
      "conditions": {
        "item": [
          "minecraft:diamond",
          "minecraft:emerald",
          "minecraft:netherite_ingot"
        ]
      },
      "sound": "my_pack:pickup_rare",
      "weight": 1
    },
    {
      "conditions": {},
      "sound": "my_pack:pickup_generic",
      "weight": 1
    }
  ]
}
```
### 2. 抽出多种剑时播放同一语音

```json
{
  "trigger": "draw",
  "cooldown": 30,
  "entries": [
    {
      "conditions": {
        "item": [
          "minecraft:wooden_sword",
          "minecraft:stone_sword",
          "minecraft:iron_sword",
          "minecraft:golden_sword",
          "minecraft:diamond_sword",
          "minecraft:netherite_sword"
        ]
      },
      "sound": "my_pack:draw_sword",
      "weight": 1
    }
  ]
}
```

# 注意事项

1. 按标签匹配

   可以通过在数组元素里写 `#标签`来支持大多数模组的武器或道具。只需要在conditions里使用字符串形式的 `"item": "#..."`即可。

2. 顺序与优先级

   条件组仍按 `entries` 书写顺序匹配。更具体的条件（数组、单个 ID）应写在通用条件（`{}`）前面。

3. 兼容性

   旧的单字符串写法完全保留，原有语音包无需修改即可继续使用。

## 简要对照
```
// 旧：单个物品
"item": "minecraft:diamond_sword"

// 旧：标签
"item": "#minecraft:swords"

// 新：多个物品
"item": [
  "minecraft:diamond_sword",
  "minecraft:iron_sword",
  "minecraft:netherite_sword"
]

// 新：多个物品+标签
"item": [
  "minecraft:diamond_sword",
  "minecraft:iron_sword",
  "minecraft:netherite_sword",
  "#sword"
]
```

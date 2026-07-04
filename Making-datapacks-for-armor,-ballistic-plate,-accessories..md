# 📦 ZeroContact Custom Datapack Tutorial

本指南介绍如何在 `ZeroContact` 模组/框架中编写和使用数据驱动的装备定义。通过配置 JSON 文件，你可以轻松向游戏添加护甲，插板，头盔等，无需编写 Java 代码。  

This guide aims to defining protections in `ZeroContact` using data-driven feature. By configuring JSON files, you can easily add armors, helmets, plates without writing any java code.  
**声明**：**你得将此包作为MC能识别的数据包/资源包, 教程参见[MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**  
**Claim**:  **you need to make this as the format of Minecraft Resourcepacks/datapacks to name and texturing your items, See [MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**.

## 📁 数据包结构概览/ Overview of the Datapack Structure
```
 config/
└── zerocontact/
  └── packs/
      └── example_pack/
          ├── manifest.json ← Your ZeroContact Pack manifest. It will be mainly used for creating Tabs and translation Keys
          ├── pack.mcmeta← 数据包元信息/ Your metadata of the pack
          └── data/
              └── zerocontact/  
                  └── items/
                      └── exmaple_item.json ← 物品定义文件（驱动模板）/Your json file

```
manifest.json

```
{
  "pack_name": "zero_contact", //ZeroContact will create a Tab from this id, here showing is the default pack
  "author": "TuDouNi92/PotatoCraft92",
  "version": "1.0.0"
}
```

```
pack.mcmeta
```
{
  "pack": {
    "pack_format": 15,
    "description": ""
  }
}
```
example_plate.json
```
{
    //You have two options,"armor" and "plate".  Armor is used to create body armor, uniforms. When you set it to armor, check the format below this one.
    //你有两个可选，armor与plate,armor类型用于创建护甲，制服，头盔等，如果设置为armor，格式参见除本例外下方。
    "type":"plate",

    //The identifier resource location that will be registered into Minecraft registry.
    //注册进Forge注册表的id    
    "id":"example_plate_1",

    //Put random string, the correct way to add custom localization in your pack is vanilla Resourcepack.
    //此项随意，请在资源包中定义语言文件
    "language_name":"Example plate",
    
    //The Vanilla armor defense only for show.
    //原版护甲值，有没有无所谓,展示用
    "defense":8,

    //The actual bullet damage this item could handle.
    //实际参与计算的保护值    
    "protection_class":22,

    //Movement correction of this item, negitive nubmer means lowering the movement speed.
    //移动速度修正，负数代表减速    
    "movement_fix":-0.03,
    
    "hurt_modifier":
        {
            //When system determines the shot, the damage get multiplies by this.
            //系统会将这些参数乘算进对应的情况，依次为：跳弹， 穿透， 钝伤
            "ricochet_multiplier":0.05,    
            "penetrate_multiplier":0.7,
            "blunt_multiplier":0.1
        },

    //The amount of the durability loss when getting hit
    //耐久度扣除值
    "durability_loss_modifier":"1"     
}
```
example_armor.json for accessories.    对于装饰用armor的示例

```
{
  "type":"armor",
  "id": "arctic_civil",
  "defense": 0,
  "absorb":0,
  "equipment_slot": "UNIFORM_PANTS",    //Available curios slots:  [PLATE_CARRIER, ARMOR, UNIFORM_TOP, UNIFORM_PANTS] Curios饰品栏位可选值
  "default_durability": 64,    //The durability of this item. 物品耐久度
  "texture": "textures/armor/arctic_uniform.png",    //Resource location of the item.  资源文件路径
  "model": "geo/uniform_arctic.geo.json",    //Resource location of the item, only supports Geockolib format.  模型仅支持Geckolib格式
  "animation": ""
}
```
Another exmaple for practical armor.    对于具有保护能力的armor的示例
```
{
  "type":"armor",
  "id": "exmaple_armor",
  "defense": 8,
  "absorb":6,
  "equipment_slot": "PLATE_CARRIER",
  "default_durability": 64,
  "texture": "textures/armor/avs.png",
  "model": "geo/example_avs_armor.geo.json",
  "animation": "",
  "hurt_modifier":
  {
    "ricochet_multiplier":0.05,
    "penetrate_multiplier":0.7,
    "blunt_multiplier":0.1
  },
  "durability_loss_modifier":1
}
```
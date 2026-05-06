# 📦 ZeroContact Custom Datapack Tutorial

本指南介绍如何在 `ZeroContact` 模组/框架中编写和使用数据驱动的装备定义。通过配置 JSON 文件，你可以轻松向游戏添加护甲，插板，头盔等，无需编写 Java 代码。  

This guide aims to defining ballistic plates in `ZeroContact` using data-driven feature. By configuring JSON files, you can easily add armors, helmets, plates without writing any java code.  
**声明**：**你得将此包作为MC能识别的数据包/资源包, 教程参见[MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**  
**Claim**:  **you need to make this as the format of Minecraft Resourcepacks/datapacks to name and texturing your items, See [MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**.

## 📁 数据包结构概览/ Overview of the Datapack Structure
```
 config/
└── zerocontact/
  └── packs/
      └── example_pack/
          ├── pack.mcmeta← 数据包元信息/ Your metadata of the pack
          └── assets/
              └── zerocontact/  
                  └── items/
                      └── exmaple_item.json ← 物品定义文件（驱动模板）/plates json file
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
    "type":"plate",    //You have two options,"armor" and "plate".  Armor is used to create body armor, uniforms. When you set it to armor, check the format below.
    "id":"example_plate_1",    //The identifier resource location that will be registered into Minecraft registry.
    "language_name":"Example plate",    //Ignore this, add custom localization in your pack in vanilla Resourcepack way.
    "defense":8,    //The Vanilla armor defense.
    "protection_class":22,    //The actual bullet damage this item could handle.
    "movement_fix":-0.03,    //Movement correction of this item, negitive nubmer means lowering the movement speed.
    "hurt_modifier":
        {
            "ricochet_multiplier":0.05,    //When system determines the shot is ricocheted, the damage get multiplies by this.
            "penetrate_multiplier":0.7,
            "blunt_multiplier":0.1
        },
    "durability_loss_modifier":"1"     //The amount of the durability loss when getting hit
}
```
example_armor.json for accessories.

```
{
  "type":"armor",
  "id": "arctic_civil",
  "defense": 0,
  "absorb":0,
  "equipment_slot": "UNIFORM_PANTS",    //Available curios slots:  [PLATE_CARRIER, ARMOR, UNIFORM_TOP, UNIFORM_PANTS]
  "default_durability": 64,    //The durability of this item.
  "texture": "textures/armor/arctic_uniform.png",    //Resource location of the item.
  "model": "geo/uniform_arctic.geo.json",    //Resource location of the item, only supports Geockolib format.
  "animation": ""
}
```
Another exmaple for practical armor.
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
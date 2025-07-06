# This is an outdated Tutorial! Wait for new one
# 📦 ZeroContact DataPack Tutorial

本指南介绍如何在 `ZeroContact` 模组/框架中编写和使用数据驱动的装备定义。通过配置 JSON 文件，你可以轻松添加游戏中的插板，无需编写 Java 代码。  

This guide aims to defining ballistic plates in `ZeroContact` using data-driven feature. By configuring JSON files, you can easily add plates without writing any java code.  
**声明**：**你得将此包作为MC能识别的数据包/资源包, 教程参见[MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**  
**Claim**:  **you need to define this as Resourcepacks/datapacks to name and texturing your items, See [MinecraftWiki](https://minecraft.wiki/w/Resource_pack)**.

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
    "id":"example_plate",
    "language_name":"Example plate",
    "defense":8,
    "absorb":10,
    "movement_fix":-0.03,
    "hurt_modifier":
        {
            "ricochet_multiplier":0.05,
            "penetrate_multiplier":0.7,
            "blunt_multiplier":0.1
        },
    "durability_loss_modifier":"1"
}
```

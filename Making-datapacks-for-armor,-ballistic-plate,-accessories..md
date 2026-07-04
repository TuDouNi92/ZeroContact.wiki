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
    //You have two options,"armor" and "plate".  Armor is used to create armor, uniforms. When you set it to armor, check the format below this one.
    //你有两个可选，armor与plate,armor类型用于创建护甲，制服，头盔等，如果设置为armor，格式参见除本例外下方。
    "type":"plate",

    //The identifier resource location that will be registered into Minecraft registry.
    //注册进Forge注册表的id    
    "id":"example_plate_1",
    
    //The Vanilla armor defense.
    //原版护甲值.
    "defense":8,

    //The actual bullet damage level this item could handle.
    //实际参与计算的保护等级   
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

    //The factor of the durability loss when getting hit
    //耐久度扣除系数
    "durability_loss_modifier":"1",

    "texture": "textures/models/plate/plate_cult_locust.png",   //Plate Item resources 插板的模型材质资源，如果没有自己的资源可以采用这里的内置模型材质。
    "model": "geo/plate/plate_cult_locust.geo.json",
    "animation": "",     
}
```
example_armor.json for accessories.    对于装饰用armor的示例

```
{
  "type":"armor",
  "id": "arctic_civil",
  "defense": 0,
  "protection_class":0,
  "equipment_slot": "UNIFORM_PANTS",    //Available curios slots:  [PLATE_CARRIER, ARMOR, UNIFORM_TOP, UNIFORM_PANTS, ARMBAND] Curios饰品栏位可选值[防弹背心（插板），护甲，制服上衣，裤子]
  "default_durability": 64,    //The durability of this item. 物品耐久度
  "texture": "textures/armor/arctic_uniform.png",    //Resource location of the item.  资源文件路径
  "model": "geo/uniform_arctic.geo.json",    //Resource location of the item, only supports Geockolib format.  模型仅支持Geckolib格式
  "animation": ""
}
```
Another exmaple for practical plate-carrier.  创建防弹背心的示例
```
{
  "type":"armor",
  "id": "armor_jpc_v1",
  "defense": 0,
  "protection_class":0,
  "equipment_slot": "PLATE_CARRIER",
  "movement_fix": 0.05,
  "default_durability": 32,
  "texture": "textures/models/armorrig/armorrig_jpc_1v_tan.png",
  "model": "geo/armorrig/armorrig_jpc_1v_tan.geo.json",
  "hurt_modifier":
  {
    "ricochet_multiplier":0.15,
    "penetrate_multiplier":0.95,
    "blunt_multiplier":0.25
  },
  "durability_loss_modifier":1
}
```
Another example for practical body armor 创建无需插板的护甲的示例
```
{
  "type":"armor",
  "id": "armor_6b43",
  "defense": 7,
  "protection_class":12,
  "equipment_slot": "ARMOR",
  "movement_fix": -0.08,
  "default_durability": 72,
  "texture": "textures/models/vest/vest_6b43_flora.png",
  "model": "geo/vest/vest_6b43_flora.geo.json",
  "hurt_modifier":
  {
    "ricochet_multiplier":0.05,
    "penetrate_multiplier":0.7,
    "blunt_multiplier":0.05
  },
  "durability_loss_modifier":1
}
```
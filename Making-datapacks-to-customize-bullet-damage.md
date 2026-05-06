## Custom damage intercepter 自定义伤害拦截

请先确保游戏中`/expermentialBallistic true` 来开启此功能

Make sure you have set `/experimentalBallistic true` first

## 📁 数据包结构概览/ Overview of the Datapack Structure
```
 config/
└── zerocontact/
  └── packs/
      └── example_pack/
          ├── pack.mcmeta← 数据包元信息/ Your metadata of the pack
          └── assets/
              └── zerocontact/  
                  └── ammoDefinitions/
                      └── example_ammo.json ← 物品定义文件（驱动模板）/ammo override
```

```
{
  //子弹的id,用于识别弹药并修改
  //The ammo id for intercept its damage
  "ammo_id": "tacz:762x39",

  //伤害平衡系数，默认值4相对均衡
  //Balance factor for guns using same caliber
  "base_damage_factor": 4,

  //穿透力数值，与护甲保护值相关联，越高的数值越能穿透
  //Associated with protection level of the plate, higher amount represents high pen probabilities
  "penetration_class": 7,

  //穿透后应该造成的肉伤
  //literally
  "flesh_damage": 4
}
```
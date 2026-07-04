请先确保游戏中`/expermentialBallistic true` 来开启此功能

Make sure you have set `/experimentalBallistic true` first

## 📁 数据包结构概览/ Overview of the Datapack Structure
```
 config/
└── zerocontact/
  └── packs/
      └── example_pack/    ←Your Pack name
          ├── pack.mcmeta← 数据包元信息/ Your Minecraft metadata of the pack
          ├── manifest.json ← Your ZeroContact Pack manifest. It will be mainly used for creating Tabs and translation Keys
          └── data/
              └── zerocontact/  
                  └── ammoDefinitions/
                      └── example_ammo.json ← 弹种定义文件（驱动模板）/ammo override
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
{
  //The existed TaCZ ammo id to put, If A Gunpack added their own ammo, you can set in with it's id
  //填入你需要增加弹种所属的tacz子弹Id,通过枪包添加的子弹id也可以

  "ammo_id": "tacz:308",

  //The cartridge type you want to create, name it without namespace since ZeroContact auto complete it, e.g "zerocontact:308_sp"
  //填入你要制作的弹种，不带命名空间,其将作为新子弹注册ID注册进游戏

  "variant": "308_sp",

  //这个先别管，写个4留这儿
  //[Deprecated]Balance factor for guns using same caliber

  "base_damage_factor": 4,

  //穿甲值，伤害计算中重要的权重之一
  //Penetration value. Associated with protection level of the plate, higher amount represents high pen

  "penetration_class": 5,

  //The factor to possibly damage the armor item
  //护甲损伤系数

  "armor_damage": 0.06,

  //肉伤，穿透护甲后对躯体造成的伤害，不同于不穿甲的直伤，无防护直伤依旧采用枪械本体数据，所以推荐搭配`FirstAidCompat`提供的碰撞箱使用
  //Literally the flesh damage after penetration. More effective for armor-protected entity, `FirstAidComat` is recommended for custom hitboxes
  //Besides it's not appliable for non-protection entities, the mod will take weapon data instead.

  "flesh_damage": 8,

  //子弹堆叠数
  "stack_size": 60
}
```
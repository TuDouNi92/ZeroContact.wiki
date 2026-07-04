## 📁 数据包结构概览/ Overview of the Datapack Structure
Make sure you aim to edit the recipes from `thoughbook` workbench XD
```
 config/
└── zerocontact/
  └── packs/
      └── example_pack/
          ├── manifest.json ← Your ZeroContact Pack manifest. It will be mainly used for creating Tabs and translation Keys
          ├── pack.mcmeta← 数据包元信息/ Your metadata of the pack
          └── data/
              └── zerocontact/  
                  └── gear_recipes/
                      └── exmaple_override.json ← 笔记本配方定义文件（驱动模板）/ workbench recipe override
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
  "recipes": [
    {
      "gear_id": "zerocontact:plate_steel",    //The registry id to mod  你要添加配方的物品id

      //Obviously this key contains a wrapped array with objects. If you don't know, check JSON tutorial   很明显此键对应值内含一个数组包围着很多配方对象，如果不明白请了解JSON的用法
      "ingredient_items": [                    
        {
          "itemId": "minecraft:iron_ingot",    //The ingredient id, You can have multi-items as they can fit in GUI  配方物品的id，只要你能在GUI里看得到，都能继续加
          "count": 4                           //需要的数量
        }
      ]
    }
  ]
}
```
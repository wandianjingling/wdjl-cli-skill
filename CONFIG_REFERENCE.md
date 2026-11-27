> 本文档是 [SKILL.md](./SKILL.md) 的配套参考文档，包含上货配置参数的详细说明。
> 仅在处理 `config set/get` 相关操作时需要读取本文档。

## 上货配置参数参考

上货配置通过 `config set -k <KEY> -v <VALUE>` 命令设置，KEY 即配置键名，VALUE 为 JSON 字符串（复杂类型）或简单值（布尔/数字/字符串）。`-v` 省略时进入交互式设置。

> **设置复杂类型时**：PowerShell 中传 JSON 需用单引号包裹或转义双引号，建议优先用简单类型配置项，复杂 JSON 在 PowerShell 中易出编码或引号问题。

```
wdjlcli config set -k <KEY> -v <VALUE> -s <店铺ID>
```

---

### A. 商品过滤配置

#### `FilterBasic` — 基础过滤

过滤不符合条件的商品（满足任一条件即过滤）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `Copyed` | bool | 过滤已复制过的商品（默认 true） |
| `HasBrand` | bool | 过滤有品牌的商品 |
| `Customized` | bool | 过滤定制商品 |
| `No7Return` | bool | 过滤不支持7天无理由退货的商品 |
| `TitleWithProhibitedWords` | bool | 过滤标题含禁用词的商品 |
| `PreSale` | bool | 过滤预售商品 |
| `NoFreeShipping` | bool | 过滤不包邮商品 |
| `NoEncryptOrder` | bool | 过滤不支持密文下单的商品 |
| `NoOnePSale` | bool | 过滤不支持一件代发的商品 |
| `NoVideo` | bool | 过滤没有视频的商品 |

```
# 示例：过滤有品牌、预售、不包邮的商品
wdjlcli config set -k FilterBasic -v {"Copyed":true,"HasBrand":true,"PreSale":true,"NoFreeShipping":true} -s <店铺ID>
```

---

#### `FilterIds` — 商品ID过滤

字符串值，商品ID列表，多个用逗号（中英文均可）或换行分隔。命中 ID 的商品直接跳过不上货。

```
wdjlcli config set -k FilterIds -v "123456789,987654321" -s <店铺ID>
```

---

#### `FilterKeyword` — 关键词过滤

过滤标题/品牌/类目/店铺名/发货地含有指定关键词的商品。子字段（`Brand`/`Title`/`CategoryName`/`ShopName`/`Location`）结构相同：

| 字段 | 类型 | 说明 |
|------|------|------|
| `Enabled` | bool | 是否启用此项过滤（默认 true） |
| `Keywords` | string[] | 关键词列表 |

```
wdjlcli config set -k FilterKeyword -v {"Title":{"Enabled":true,"Keywords":["旗舰店","品牌"]},"Brand":{"Enabled":true,"Keywords":["nike","adidas"]}} -s <店铺ID>
```

---

#### `FilterAttrs` — 属性过滤

过滤包含指定属性值的商品，格式：`属性名=属性值`，多个用逗号（中英文均可）或换行分隔。

```
wdjlcli config set -k FilterAttrs -v 材质=陶瓷,颜色=红色 -s <店铺ID>
```

---

#### `FilterGoodsPriceStock` — 商品价格库存过滤

| 字段 | 类型 | 说明 |
|------|------|------|
| `PriceLessThan` | decimal? | 过滤价格 ≤ 此值的商品 |
| `PriceGreaterThan` | decimal? | 过滤价格 ≥ 此值的商品 |
| `TotalStockLessThan` | int? | 过滤总库存 < 此值的商品 |
| `TotalStockGreaterThan` | int? | 过滤总库存 > 此值的商品 |

```
wdjlcli config set -k FilterGoodsPriceStock -v {"PriceLessThan":5,"PriceGreaterThan":9999,"TotalStockLessThan":10} -s <店铺ID>
```

---

#### `FilterSkuValueKeyword` — SKU规格值过滤

过滤规格值含有指定关键词的SKU，结构：`{"Enabled": bool, "Keywords": string[]}`。

```
wdjlcli config set -k FilterSkuValueKeyword -v {"Enabled":true,"Keywords":["预售","定制"]} -s <店铺ID>
```

---

#### `FilterSkuPriceStock` — SKU价格库存过滤

| 字段 | 类型 | 说明 |
|------|------|------|
| `PriceLessThan` | decimal? | 过滤SKU价格 ≤ 此值 |
| `PriceGreaterThan` | decimal? | 过滤SKU价格 ≥ 此值 |
| `SkuStockLessThan` | int? | 过滤SKU库存 < 此值 |
| `SkuStockGreaterThan` | int? | 过滤SKU库存 > 此值 |
| `MiniPriceSku` | bool | 是否过滤最低价SKU |

```
wdjlcli config set -k FilterSkuPriceStock -v {"PriceLessThan":1,"SkuStockLessThan":5} -s <店铺ID>
```

> 注：旧版本的 `FilterNoImgSku`（过滤无图SKU）配置已从代码中移除，请改用 `SkuImgMiss`（`MissingHandleMode=3` 过滤无图SKU）。

---

### B. 商品基础配置

#### `Category` — 类目配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `CategoryType` | int | 0=智能匹配（默认），1=手动选择 |
| `CustomCategories` | 数组 | CategoryType=1 时必填，各平台手动类目，元素结构见下 |

`CustomCategories` 元素字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `PlatformEnum` | int | 平台（1=淘宝，2=天猫，3=拼多多，4=抖店，5=京东，6=快手，7=微信小店，8=阿里，9=小红书） |
| `Cids` | string[] | 类目ID集合，索引0为顶级类目，依次往下 |
| `CNames` | string[] | 类目名称集合，索引0为顶级类目，依次往下（必填） |

> 建议通过 `wdjlcli config set -k cat.manual -s <店铺ID>` 交互式选择类目，而非手动构造 JSON。

---

#### `Brand` — 品牌配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `BrandMode` | int | 0=自动（使用上家品牌），1=无品牌（默认），2=不设置，3=自定义 |
| `UseNoBrand` | bool | 品牌匹配失败时设为无品牌（默认 true） |
| `BrandWord` | string? | 自定义品牌名（BrandMode=3 时填写） |

```
wdjlcli config set -k Brand -v {"BrandMode":1,"UseNoBrand":true} -s <店铺ID>
```

---

#### `GoodState` — 商品上架状态

| 字段 | 类型 | 说明 |
|------|------|------|
| `GoodState` | int | 0=立即上架，1=放入仓库（默认），2=草稿箱，3=定时上架 |
| `ToSaleTime` | DateTime? | 定时上架时间（GoodState=3），格式：`2026-06-01T10:00:00` |
| `UpFailToDraft` | bool? | 上货失败时是否将商品放入草稿箱（默认 false） |

```
wdjlcli config set -k GoodState -v {"GoodState":1} -s <店铺ID>
```

---

#### `GoodsCode` — 商家编码

| 字段 | 类型 | 说明 |
|------|------|------|
| `CodeType` | int | 0=自定义，1=上家商家编码/无则用ID（默认），2=上家商家编码/无则留空，3=上家货号/无则用ID，4=上家货号/无则留空，5=上家ID，6=不设置 |
| `CusttomCode` | string? | 自定义编码（CodeType=0） |
| `AddPrefix` | string? | 添加前缀 |
| `AddSuffix` | string? | 添加后缀 |

---

#### `GoodsNum` — 货号配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `NumType` | int | 0=上家货号/无则用ID（默认），1=上家货号/无则留空，2=上家ID，3=平台+货号，4=平台+货号+批发价，5=平台+上家ID，6=平台+上家ID+批发价，7=自定义，8=随机，9=空 |
| `AddPrefix` | string? | 添加前缀 |
| `AddSuffix` | string? | 添加后缀 |
| `CusttomValue` | string? | 自定义值（NumType=7） |

---

#### `UpIntervalSeconds` — 上货间隔秒数

默认 30 秒。

```
wdjlcli config set -k UpIntervalSeconds -v 5 -s <店铺ID>
```

---

#### `ReduceType` — 减库存类型

```
wdjlcli config set -k ReduceType -v 1 -s <店铺ID>
# 1=拍下减库存（代码默认值），2=付款减库存
```

---

#### `RandomModelEnabled` — 随机型号

启用后自动生成随机型号（格式 `M-` + 8位大写字母数字，如 `M-AB12CD34`）写入"型号"属性。

```
wdjlcli config set -k RandomModelEnabled -v 1 -s <店铺ID>
# 0=未启用（默认），1=启用
```

---

#### `RandomModelGenerateEnabled` / `BrandAddRandomCharEnabled` / `RandomSeriesGenerateEnabled` — 随机值生成开关

| 配置键 | 说明 |
|--------|------|
| `RandomModelGenerateEnabled` | 随机生成型号值（int?，0=未启用（默认），1=启用） |
| `BrandAddRandomCharEnabled` | 品牌名加随机字符（int?，0=未启用（默认），1=启用） |
| `RandomSeriesGenerateEnabled` | 随机生成系列值（int?，0=未启用（默认），1=启用） |

```
wdjlcli config set -k RandomModelGenerateEnabled -v 1 -s <店铺ID>
wdjlcli config set -k BrandAddRandomCharEnabled -v 1 -s <店铺ID>
wdjlcli config set -k RandomSeriesGenerateEnabled -v 1 -s <店铺ID>
```

---

### C. 标题配置

#### `TitleReBuild` — 重新生成标题

使用分词库随机打乱重组标题。

```
wdjlcli config set -k TitleReBuild -v true -s <店铺ID>
```

---

#### `TitleClearOption` — 标题清除配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `RemoveTitileKeyword` | string? | 删除指定关键词，多个以 `\n` 分隔（默认使用内置敏感词表） |
| `ClearEn` | bool | 去除英文 |
| `ClearNum` | bool | 去除数字 |
| `ClearSpace` | bool | 去除空格 |
| `ClearEnsymbol` | bool | 去除英文符号 |
| `ClearGoodsNum` | bool | 去除货号 |
| `ClearBrackets` | bool | 去除括号 |
| `ClearComma` | bool | 去除逗号 |

```
wdjlcli config set -k TitleClearOption -v {"RemoveTitileKeyword":"限时\n促销","ClearEn":true,"ClearSpace":true} -s <店铺ID>
```

---

#### `TitleAddPrefixs` — 标题前缀（随机选一）

```
wdjlcli config set -k TitleAddPrefixs -v ["新款","爆款","热销"] -s <店铺ID>
```

---

#### `TitleAddSuffixs` — 标题后缀（随机选一）

```
wdjlcli config set -k TitleAddSuffixs -v ["包邮","特惠"] -s <店铺ID>
```

---

#### `TitleReplaceKeyword` — 标题替换关键词

Key=源词，Value=替换词（替换为空字符串即为删除）。

```
wdjlcli config set -k TitleReplaceKeyword -v {"正品":"","特价":"优惠"} -s <店铺ID>
```

---

#### `TitleAutoPadding` — 标题自动补齐

标题长度不足时自动补齐（仅在平台按最小长度取标题时生效）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `AutoPaddingType` | int | 0=不补齐（默认），1=用商品属性值补齐，2=用商品SKU值补齐，3=自定义补齐 |
| `CusutomPaddingValue` | string? | 自定义补齐内容（AutoPaddingType=3），多个片段可用换行/逗号/分号/竖线/斜杠分隔 |

```
wdjlcli config set -k TitleAutoPadding -v {"AutoPaddingType":3,"CusutomPaddingValue":"夏季,透气,百搭"} -s <店铺ID>
```

---

#### `TitleLengthLimit` — 标题长度限制

0=平台默认限制，≥1=自定义长度上限。

```
wdjlcli config set -k TitleLengthLimit -v 60 -s <店铺ID>
```

---

#### `ShortTitle` — 短标题配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `ShortTitleType` | int | 0=不设置（默认），1=使用上家短标题，2=自动生成，3=自定义 |
| `IsFirstUseSource` | bool | 优先使用源商品短标题（默认 true） |
| `CusutomShortTitle` | string | 自定义短标题（ShortTitleType=3） |

```
wdjlcli config set -k ShortTitle -v {"ShortTitleType":1,"IsFirstUseSource":true} -s <店铺ID>
```

---

#### `TitleCustom` — 自定义标题（按商品）

字符串值，格式：`源商品ID=新标题`，多条以 `&` 或换行分隔。仅对 ID 匹配的源商品生效。

```
wdjlcli config set -k TitleCustom -v "123456789=全新自定义标题A&987654321=全新自定义标题B" -s <店铺ID>
```

---

#### `TitleRemoveRange` — 标题范围清除

删除标题中起止字符串之间的内容（含起止字符串本身）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `StartStr` | string | 起始字符串 |
| `EndStr` | string | 结束字符串 |

```
# 示例：删除标题中【...】之间的内容
wdjlcli config set -k TitleRemoveRange -v {"StartStr":"【","EndStr":"】"} -s <店铺ID>
```

> ⚠️ 注意：该配置的处理器在当前版本暂未生效（源码中已禁用），设置后不会影响上货结果。

---

### D. 属性配置

#### `AttrAutoFillRequired` — 自动补齐必填属性

```
wdjlcli config set -k AttrAutoFillRequired -v true -s <店铺ID>
```

---

#### `ModifyAttrs` — 固定/修改属性值

Key=属性名，Value=`{"AttrValue": string, "ApplyMode": int}`。

| ApplyMode | 说明 |
|-----------|------|
| 0 | 匹配不上时应用（默认） |
| 1 | 强制应用 |

```
# 示例：材质匹配不上时设为纯棉，风格强制设为简约
wdjlcli config set -k ModifyAttrs -v {"材质":{"AttrValue":"纯棉","ApplyMode":0},"风格":{"AttrValue":"简约","ApplyMode":1}} -s <店铺ID>
```

---

#### `RemoveAttributeKeyword` — 清除属性值关键字

```
wdjlcli config set -k RemoveAttributeKeyword -v {"Enabled":true,"Keywords":["产地","品牌"]} -s <店铺ID>
```

---

#### `AttrReplacKeyword` — 属性值替换关键词

Key=源文字，Value=替换后文字。

```
wdjlcli config set -k AttrReplacKeyword -v {"旧值":"新值"} -s <店铺ID>
```

---

#### `ClearAttrNames` — 删除属性名列表

多个属性名用逗号分隔。

```
wdjlcli config set -k ClearAttrNames -v 品牌,产地 -s <店铺ID>
```

---

#### `AttrNameMatchMap` — 上下游属性名映射

Key=上游属性名，Value=下游属性名。

```
wdjlcli config set -k AttrNameMatchMap -v {"颜色分类":"颜色","尺码":"尺寸"} -s <店铺ID>
```

---

### E. 价格配置

#### `PriceSource` — 价格源

```
wdjlcli config set -k PriceSource -v 2 -s <店铺ID>
# 1=折扣价/批发价，2=代发价/原价（默认）
```

---

#### `PriceHandle` — 价格处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `PriceMode` | int | 0=不处理（默认），1=统一价，2=按货源价加价 |
| `FixedPrice` | decimal? | 统一价金额（PriceMode=1） |
| `PriceItem` | 对象 | 加价参数（PriceMode=2），见下 |
| `SkuMiniPriceItem` | 对象? | SKU最低价单独加价参数（可选，结构同 PriceItem） |
| `DecimalsMode` | int? | 1=抹零，2=四舍五入1位，3=四舍五入2位（默认），4=固定尾数 |
| `FixedDecimalsValue` | decimal? | 固定尾数值（DecimalsMode=4，如0.99） |

**PriceItem 字段**（支持两步加价操作）：

| 字段 | 类型 | 说明 |
|------|------|------|
| `Operator1Mode` | int? | 0=加金额，1=加百分比，2=乘，3=除，4=减金额 |
| `Operator1Value` | decimal? | 第一步操作数值 |
| `Operator2Mode` | int? | 第二步操作类型（同上，可选） |
| `Operator2Value` | decimal? | 第二步操作数值 |
| `MinPrice` | decimal? | 最低价格保护（保留字段，当前版本暂未生效） |

```
# 示例：货源价×1.3再+5元，小数四舍五入2位
wdjlcli config set -k PriceHandle -v {"PriceMode":2,"PriceItem":{"Operator1Mode":2,"Operator1Value":1.3,"Operator2Mode":0,"Operator2Value":5},"DecimalsMode":3} -s <店铺ID>

# 示例：统一价99.9元
wdjlcli config set -k PriceHandle -v {"PriceMode":1,"FixedPrice":99.9} -s <店铺ID>
```

---

#### `PddSingleBuyPrice` — 拼多多单买价

仅拼多多店铺生效，且仅在拼多多 Http/Api 上货提交阶段生效。单买价 = 拼单价应用 `PriceItem` 第一段加价后的结果；倍差上限来自类目规则（不落配置）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `PriceItem` | 对象 | 单买价加价参数，仅使用第一段（`Operator1Mode`/`Operator1Value`），取值语义同上文 `PriceHandle` 的 PriceItem 字段 |
| `AutoReduceWhenExceedMultiple` | bool | 单买价与拼单价超过类目倍差上限时，是否自动降价到上限以内 |

```
# 示例：单买价 = 拼单价 × 1.2，超过倍差时自动降价
wdjlcli config set -k PddSingleBuyPrice -v {"PriceItem":{"Operator1Mode":2,"Operator1Value":1.2},"AutoReduceWhenExceedMultiple":true} -s <店铺ID>
```

---

#### `PricePostCost` — 邮费加价

上家商品不包邮时，给所有SKU价格和商品价格加上指定邮费。JSON 为键值对对象：`Key`=1 启用 / 0 不启用，`Value`=加价金额。

```
# 示例：上家不包邮时加价5元
wdjlcli config set -k PricePostCost -v {"Key":1,"Value":5} -s <店铺ID>
```

---

#### `PriceDiscount` — 折扣设置

```
wdjlcli config set -k PriceDiscount -v 9.5 -s <店铺ID>
# 默认9.9（即9.9折）
```

---

#### `SkuPriceMultiple` — SKU价格倍差过大处理

```
wdjlcli config set -k SkuPriceMultiple -v 1 -s <店铺ID>
# 0=不处理（默认），1=对最低价加价，2=对最高价减价，3=删除超高价SKU，4=删除超低价SKU
```

---

### F. SKU配置

#### `SkuStock` — SKU库存处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `StockProcessType` | int | 0=不处理（默认），1=统一库存，2=加库存 |
| `UnifiedStockValue` | int? | 统一库存数值（StockProcessType=1） |
| `AddStockValue` | int? | 加库存数值（StockProcessType=2） |
| `IgnoreZeroStock` | bool | 不修改库存为0的SKU（默认 true） |

```
# 示例：全部SKU统一库存999
wdjlcli config set -k SkuStock -v {"StockProcessType":1,"UnifiedStockValue":999,"IgnoreZeroStock":true} -s <店铺ID>
```

---

#### `SkuLowStock` — SKU低库存处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `ProcessType` | int | 0=不处理（默认），1=修改库存为目标值，2=删除该SKU |
| `ThresholdValue` | int? | 触发阈值（库存小于此值时处理） |
| `TargetStockValue` | int? | 目标库存数值（ProcessType=1） |

```
# 示例：库存<5时改为100
wdjlcli config set -k SkuLowStock -v {"ProcessType":1,"ThresholdValue":5,"TargetStockValue":100} -s <店铺ID>
```

---

#### `SkuCode` — SKU商家编码

| 字段 | 类型 | 说明 |
|------|------|------|
| `CodeType` | int | 0=不设置，1=上家商家编码（默认），2=自定义 |
| `IsFirstUseSourceCode` | bool | 优先使用上家SKU商家编码（默认 true，仅 CodeType=2 时有效） |
| `BuildType` | int | 0=商品ID+规格1+规格2（默认），1=商品ID+规格拼接，2=商家编码+规格，3=商家编码+规格拼接，4=仅规格 |
| `SplitCharType` | int | 0=/，1=_（默认），2=-，3=\|，4=空格，5=#，6=无 |
| `ChineseHandleType` | int | 0=不处理，1=转首字母（默认），2=删除中文 |

```
wdjlcli config set -k SkuCode -v {"CodeType":2,"BuildType":0,"SplitCharType":1,"ChineseHandleType":1} -s <店铺ID>
```

---

#### `SkuSpecRemoveDirection` — SKU数量超限删除方向

平台限制SKU数量时，超出部分的删除方向。

```
wdjlcli config set -k SkuSpecRemoveDirection -v 1 -s <店铺ID>
# 0=按货源顺序从前至后删除，1=按货源顺序从后往前删除（默认）
```

---

#### `SkuValueReplaceMap` — SKU规格值替换

Key=源规格值，Value=替换值。

```
wdjlcli config set -k SkuValueReplaceMap -v {"均码":"ONE SIZE","藏青":"深蓝"} -s <店铺ID>
```

---

#### `SkuSpecMap` — SKU规格名转换

Key=上游规格名，Value=下游规格名。

```
wdjlcli config set -k SkuSpecMap -v {"颜色分类":"颜色","尺码":"尺寸"} -s <店铺ID>
```

---

#### `SkuMergeRules` — SKU规格合并

格式：`规格1+规格2=合并后规格名`，多条用逗号分隔。

```
wdjlcli config set -k SkuMergeRules -v 颜色+尺码=款式 -s <店铺ID>
```

---

#### `SkuPrefixSuffix` — SKU值前后缀

| 字段 | 类型 | 说明 |
|------|------|------|
| `AddPrefixs` | string[]? | 前缀列表（随机选一） |
| `AddSuffixs` | string[]? | 后缀列表（随机选一） |
| `ScopeType` | int | 0=全部规格（默认），1=指定规格 |
| `TargetSpecNames` | string? | 指定规格名，逗号分隔（ScopeType=1） |

```
wdjlcli config set -k SkuPrefixSuffix -v {"AddSuffixs":["新款"],"ScopeType":1,"TargetSpecNames":"颜色"} -s <店铺ID>
```

---

#### `SkuSpecValueDelKeyword` — SKU规格值清除关键词

多个关键词逗号分隔。

```
wdjlcli config set -k SkuSpecValueDelKeyword -v 预售,定制 -s <店铺ID>
```

---

#### `SkuPadding` — SKU缺失自动补齐

| 字段 | 类型 | 说明 |
|------|------|------|
| `IsAutoPadding` | bool | 是否开启（默认 false） |
| `SkuPaddingMap` | dict? | Key=规格名，Value=预设规格值（逗号分隔） |

```
wdjlcli config set -k SkuPadding -v {"IsAutoPadding":true,"SkuPaddingMap":{"颜色":"红色,蓝色,黄色","尺码":"S,M,L,XL"}} -s <店铺ID>
```

---

#### `DiySku` — 自定义SKU

添加额外规格项（规格名须在上游存在，重复项不处理）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `SpecName` | string | 规格名称（如"颜色"）— 必填 |
| `SpecValues` | string | 规格选项，逗号分隔（如"红色,蓝色"）— 必填 |
| `PriceMode` | int | 0=随机价格，1=SKU最高价（默认），2=SKU最低价 |
| `RandomPriceMin` | decimal? | 随机价最小值（PriceMode=0） |
| `RandomPriceMax` | decimal? | 随机价最大值（PriceMode=0） |
| `Stock` | int | 统一库存 — 必填 |
| `ImageMode` | int | 0=第一张主图（默认），1=自定义图片，2=其他SKU图，3=不添加 |
| `CustomImageUrl` | string? | 自定义图片URL（ImageMode=1） |

```
wdjlcli config set -k DiySku -v {"Items":[{"SpecName":"颜色","SpecValues":"红色,蓝色","PriceMode":1,"Stock":100,"ImageMode":0}]} -s <店铺ID>
```

---

### G. 主图与视频配置

#### `MainImgDel` — 主图删除

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeleteMode` | int | 0=不删除（默认），1=仅保留X张，2=删除第X张，3=删除前X张+后Y张 |
| `KeepCount` | int? | 保留张数（DeleteMode=1） |
| `DeleteSpecificIndex` | int? | 删除第几张（DeleteMode=2，从1计数） |
| `DeleteHeadCount` | int? | 删除前几张（DeleteMode=3） |
| `DeleteTailCount` | int? | 删除后几张（DeleteMode=3） |

```
# 示例：仅保留前5张主图
wdjlcli config set -k MainImgDel -v {"DeleteMode":1,"KeepCount":5} -s <店铺ID>
```

---

#### `MainImgOrder` — 主图顺序

| 字段 | 类型 | 说明 |
|------|------|------|
| `MainImgOrderMode` | int | 0=不修改（默认），1=随机打乱，2=自定义顺序 |
| `CustomOrderList` | int[]? | 自定义顺序索引列表（如[3,1,2]，拼多多支持6-10张） |

```
wdjlcli config set -k MainImgOrder -v {"MainImgOrderMode":1} -s <店铺ID>
```

---

#### `MainImgReplace` — 主图替换

| 字段 | 类型 | 说明 |
|------|------|------|
| `ReplaceMode` | int | 0=不替换（默认），1=用SKU图替换，2=指定位置替换自定义图 |
| `CustomReplaceImages` | dict? | Key=主图索引(1-10)，Value=图片URL |

```
# 示例：将第1张主图替换为自定义图片
wdjlcli config set -k MainImgReplace -v {"ReplaceMode":2,"CustomReplaceImages":{"1":"https://example.com/img1.jpg"}} -s <店铺ID>
```

---

#### `MainImgAdd` — 主图添加

在指定位置插入自定义图片，原主图位置依次后移（1:1 与 3:4 主图同时插入）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `CustomImages` | dict? | Key=插入位置索引(1-10)，Value=图片URL |

```
# 示例：在第1张位置插入自定义图片
wdjlcli config set -k MainImgAdd -v {"CustomImages":{"1":"https://example.com/logo.jpg"}} -s <店铺ID>
```

---

#### `MainImgPaddingMode` — 补齐主图

```
wdjlcli config set -k MainImgPaddingMode -v 1 -s <店铺ID>
# 0=不补齐（默认），1=复制主图补齐，2=复制SKU图补齐
```

---

#### `MainImgSize` — 主图1:1尺寸处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `SizeOption` | int | 0=800x800（默认），1=1440x1440 |
| `ProcessMode` | int | 0=填充（默认），1=裁剪，2=拉伸 |

---

#### `MainImg34Size` — 主图3:4尺寸处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `SourceMode` | int | 0=不上传，1=使用上家（默认），2=从1:1生成 |
| `SizeOption` | int | 0=1440x1920（默认），1=750x1000 |
| `ProcessMode` | int | 0=填充（默认），1=裁剪，2=拉伸 |

---

#### `MainImgFlipMode` — 主图翻转

| 字段 | 类型 | 说明 |
|------|------|------|
| `FlipMode` | int | 0=不翻转（默认），1=全部翻转，2=指定主图翻转 |
| `FlipIndices` | int[]? | 指定翻转的主图索引(1-10)，FlipMode=2时有效 |

```
# 示例：翻转第1、3张主图
wdjlcli config set -k MainImgFlipMode -v {"FlipMode":2,"FlipIndices":[1,3]} -s <店铺ID>
```

---

#### `MainVideoCopy` — 主图视频

| 字段 | 类型 | 说明 |
|------|------|------|
| `VideoMode` | int | 0=使用上家视频（默认），1=不上传，2=自定义视频 |
| `CustomVideoUrl` | string? | 视频URL（VideoMode=2，时长10s~10min，宽高比9:16，≤300MB） |

---

#### `ExplainVideoCopy` — 讲解视频

仅拼多多店铺生效。

| 字段 | 类型 | 说明 |
|------|------|------|
| `VideoMode` | int | 0=使用上家讲解视频，1=不上传（默认），2=自定义视频 |
| `CustomVideoUrl` | string? | 视频URL（仅 VideoMode=2 时有效） |

```
# 示例：使用上家讲解视频
wdjlcli config set -k ExplainVideoCopy -v {"VideoMode":0,"CustomVideoUrl":""} -s <店铺ID>
```

---

### H. 详情图配置

#### `DescClearOption` — 详情文字清除

| 字段 | 类型 | 说明 |
|------|------|------|
| `ClearKeyword` | string? | 删除指定关键词，多个以 `\n` 分隔 |

```
wdjlcli config set -k DescClearOption -v {"ClearKeyword":"厂家直销\n批发联系"} -s <店铺ID>
```

---

#### `DetailImgDel` — 删除详情图

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeleteIndex` | int? | 删除第X张（从1计数） |
| `DeleteHeadCount` | int? | 删除前X张 |
| `DeleteTailCount` | int? | 删除后X张 |
| `KeepCount` | int? | 仅保留X张 |

```
# 示例：删除前1张和后2张
wdjlcli config set -k DetailImgDel -v {"DeleteHeadCount":1,"DeleteTailCount":2} -s <店铺ID>
```

---

#### `DetailImgLinkImgMode` — 有链接详情图处理

```
wdjlcli config set -k DetailImgLinkImgMode -v 1 -s <店铺ID>
# 0=不处理（默认），1=删除有链接的详情图，2=保留但去除链接
```

---

#### `DetailCustomHeads` / `DetailCustomTails` — 自定义详情首尾图

```
wdjlcli config set -k DetailCustomHeads -v ["https://example.com/head.jpg"] -s <店铺ID>
wdjlcli config set -k DetailCustomTails -v ["https://example.com/tail.jpg"] -s <店铺ID>
```

---

#### `IgnoreSourceDetailImgs` — 不使用上家详情图

```
wdjlcli config set -k IgnoreSourceDetailImgs -v true -s <店铺ID>
```

---

#### `DetailImgInsert` — 插入详情图

| 字段 | 类型 | 说明 |
|------|------|------|
| `InsertMode` | int | 0=不插入（默认），1=全部SKU图，2=全部主图，3=指定主图 |
| `InsertMainIndices` | int[]? | 指定插入的主图索引(1-10)，InsertMode=3时有效 |
| `InsertPositionMode` | int? | 0=从第一张插入（默认），1=从最后插入，2=随机 |

---

#### `DetailImgHeight` — 详情图高度切片

详情图高度超过切片高度时自动切成多张。

| 字段 | 类型 | 说明 |
|------|------|------|
| `SplitMode` | int | 0=以平台限制高度为准（默认），1=自定义高度 |
| `CustomeSplitHeight` | int? | 自定义切片高度px（SplitMode=1）；不合法（为空/≤0/超过平台限制）时回退为平台限制高度 |

```
# 示例：按 1000px 自定义高度切片
wdjlcli config set -k DetailImgHeight -v {"SplitMode":1,"CustomeSplitHeight":1000} -s <店铺ID>
```

---

#### `DetailImgWidthMode` — 详情图宽度

```
wdjlcli config set -k DetailImgWidthMode -v 1 -s <店铺ID>
# 0=不处理（默认），1=设为750px，2=设为790px
```

---

#### 其他详情图开关

```
wdjlcli config set -k DetailImgFilterSmallImgs -v true -s <店铺ID>  # 过滤小图
wdjlcli config set -k DetailImgShuffle -v true -s <店铺ID>          # 随机打乱详情图顺序
wdjlcli config set -k DetailImgFlip -v true -s <店铺ID>             # 翻转详情图
wdjlcli config set -k DetailImgAutoMerge -v true -s <店铺ID>        # 超限时自动合并（当前版本上货流程未生效）
wdjlcli config set -k NoUploadTaobaoMobile -v true -s <店铺ID>      # 不上传淘宝手机端详情
wdjlcli config set -k NoUploadTaobaoPC -v true -s <店铺ID>          # 不上传淘宝PC端详情
wdjlcli config set -k DelText -v true -s <店铺ID>                   # 删除详情文字，只保留图片
```

---

### I. 素材图配置

#### `WhiteImgBuild` — 白底图

```
# 0=不上传，1=使用货源白底图（默认），2=从主图第X张生成
wdjlcli config set -k WhiteImgBuild -v {"WhiteBgMode":1} -s <店铺ID>
wdjlcli config set -k WhiteImgBuild -v {"WhiteBgMode":2,"WhiteBgFromIndex":1} -s <店铺ID>
```

---

#### `RectangleImgBuild` — 长图/导购图

```
# 0=不上传，1=使用货源长图（默认），2=从主图第X张生成
wdjlcli config set -k RectangleImgBuild -v {"RectangleImgMode":1} -s <店铺ID>
```

| 字段 | 类型 | 说明 |
|------|------|------|
| `RectangleImgMode` | int | 0=不上传，1=使用货源长图/导购图（默认），2=从主图生成 |
| `RectangleImgFromIndex` | int? | 来源主图索引（RectangleImgMode=2，注意：从0开始计数，优先取3:4主图） |

---

#### `ImgSpace` — 图片空间配置

各平台图片空间上传时的目录设置（不支持图片空间的平台按默认方式处理）。

| 字段 | 类型 | 说明 |
|------|------|------|
| `BuildDirMode` | int | 0=平台默认（默认），1=按日期生成子文件夹（yyyyMMdd），2=自定义 |
| `CustomDir` | string? | 自定义子目录名称（BuildDirMode=2） |
| `RootDir` | string | 图片空间根目录名称（默认"万店精灵"，不支持中文目录的平台用 wandianjingling） |

```
wdjlcli config set -k ImgSpace -v {"BuildDirMode":1,"RootDir":"万店精灵"} -s <店铺ID>
```

---

#### `Qualification` — 资质图配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `Items` | 数组 | 资质图片列表，元素结构见下 |

`Items` 元素字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `Name` | string | 资质名称（如"食品生产许可证"） |
| `ImageUrls` | string[]? | 资质图片URL列表 |
| `UseFirstMainImg` | bool | 是否使用第一张主图作为资质（默认 false，为 true 时忽略 ImageUrls） |

```
wdjlcli config set -k Qualification -v {"Items":[{"Name":"食品生产许可证","ImageUrls":["https://example.com/cert.jpg"],"UseFirstMainImg":false}]} -s <店铺ID>
```

---

### J. SKU图片配置

#### `SkuImgMiss` — SKU图片缺失处理

| 字段 | 类型 | 说明 |
|------|------|------|
| `MissingHandleMode` | int | 0=用其他SKU图补充（默认），1=用指定主图，2=自定义图片，3=过滤无图SKU |
| `MainImageIndex` | int? | 主图索引(1-10)，MissingHandleMode=1时有效 |
| `CustomImageUrl` | string? | 自定义图片URL，MissingHandleMode=2时有效 |

```
# 示例：缺图时用第1张主图替代
wdjlcli config set -k SkuImgMiss -v {"MissingHandleMode":1,"MainImageIndex":1} -s <店铺ID>
```

---

#### `SkuImgSize` — SKU图片尺寸

| 字段 | 类型 | 说明 |
|------|------|------|
| `EnableResize` | bool | 是否启用尺寸处理（默认 true） |
| `SizeOption` | int | 0=800x800（默认） |
| `ProcessMode` | int | 0=填充（默认），1=裁剪，2=拉伸 |

---

#### `SkuEnableFlip` — SKU图翻转

```
wdjlcli config set -k SkuEnableFlip -v true -s <店铺ID>
```

---

### K. 水印配置

#### `Watermark` — 图片水印

| 字段 | 类型 | 说明 |
|------|------|------|
| `SkuImgWaterOption` | bool | SKU图加水印 |
| `DescImgWaterOption` | bool | 详情图加水印 |
| `MainImgWater` | int? | null/0=不加，1=全部主图，2=首图，3=指定主图 |
| `MainImgWaterIndexList` | int[]? | 指定水印主图索引（MainImgWater=3时有效） |
| `WaterType` | string | `text`=文字水印，`image`=图片水印，`border`=边框水印 |
| `WaterItemConfig` | 对象 | 水印详细参数 |

> 注：实际生效的水印类型取 `WaterItemConfig.WaterType`，设置时建议顶层 `WaterType` 与其保持一致。

**WaterItemConfig 字段**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `WaterType` | string | `text`（默认）/`image`/`border`，实际生效的水印类型 |
| `Position` | string | `lefttop`/`leftbottom`/`righttop`/`rightbottom`（默认）/`center`/`topcenter`/`bottomcenter`/`full`/`random` |
| `Text` | string? | 文字内容（WaterType=text） |
| `FontName` | string | 字体：`黑体`（默认）/`楷体`/`等线`等 |
| `FontSize` | float? | 字体大小（默认12） |
| `FontColorRgba` | string? | 颜色，格式`R,G,B,A`，如`255,255,255,180` |
| `IsBold` | bool | 是否加粗 |
| `IsTilt` | bool | 是否倾斜 |
| `ImageOpacity` | float | 图片透明度（0.1~1，默认1） |
| `ImageUrl` | string? | 图片水印URL（WaterType=image） |
| `BorderWaterUrl` | string? | 边框水印URL（WaterType=border） |

```
# 示例：首图右下角加文字水印
wdjlcli config set -k Watermark -v {"MainImgWater":2,"WaterType":"text","WaterItemConfig":{"WaterType":"text","Position":"rightbottom","Text":"我的店铺","FontName":"黑体","FontSize":20,"FontColorRgba":"255,255,255,180","IsBold":true}} -s <店铺ID>
```

---

### L. 平台与店铺配置

#### `GeneralService` — 通用售后设置

| 字段 | 类型 | 说明 |
|------|------|------|
| `DamageReturn` | bool | 破损包退 |
| `WarrantyService` | bool | 保修服务 |
| `SevenDayReturn` | bool | 7天无理由退货 |
| `SevenDayReturnOption` | int? | 1=支持（默认），2=包装未破损，3=安装后不支持，4=激活后不支持，5=使用后不支持，6=定制不支持，7=合约不支持 |

```
wdjlcli config set -k GeneralService -v {"SevenDayReturn":true,"SevenDayReturnOption":1,"DamageReturn":true} -s <店铺ID>
```

---

#### `TaobaoService` — 淘宝售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `AppraisalCommitment` | bool | 鉴定承诺 |
| `AfterSalesService` | bool | 售后服务 |
| `AfterSalesServiceOption` | int? | 0=全国联保，1=店铺保修，2=店铺三包（默认），3=其他 |

---

#### `PinduoduoService` — 拼多多售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `FakeCompensateTen` | bool | 假一赔十 |
| `ShortageReturn` | bool | 缺重包退 |
| `NationalWarranty` | bool | 全国联保 |
| `ReplaceOnly` | bool | 只换不修 |
| `SecretDelivery` | bool | 保密发货 |
| `BrandNew` | bool | 全新商品（默认 true） |

---

#### `DouyinService` — 抖音售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `AllergyReturn` | bool | 过敏包退 |
| `CustomerPhone` | string? | 客服电话 |

---

#### `WxShopService` — 微信小店售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `FakeCompensateThree` | bool | 假一赔三 |
| `ExchangeSupport` | bool | 支持换货 |

---

#### `KsService` — 快手售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `DamageReturn` | bool | 坏了包退 |
| `AllergyReturn` | bool | 过敏包退 |

---

#### `AlibabaService` — 1688售后配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `Shbt` | bool | 少货必退 |
| `Cjbz` | bool | 材质保障 |
| `Hdbp` | bool | 坏单包赔 |
| `Qtbh` | bool | 7天包换 |
| `Zchp` | bool | 支持混批 |

---

#### `TaobaoSkuDisplayMode` — 淘宝规格展示模式

```
wdjlcli config set -k TaobaoSkuDisplayMode -v 1 -s <店铺ID>
# 0=单层展示（自定义填写），1=分层展示（匹配标准属性，默认）
```

---

#### `DouyinLimit` — 抖音限购配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `LimitEnabled` | bool | 是否开启限购 |
| `MaxCountByUser` | int? | 每用户累计限购数（件） |
| `MaxCountByOrder` | int? | 每单最多购买数（件） |
| `MinCountByOrder` | int? | 每单最少购买数（件） |

```
wdjlcli config set -k DouyinLimit -v {"LimitEnabled":true,"MaxCountByUser":2,"MaxCountByOrder":1} -s <店铺ID>
```

---

#### `KsLimit` — 快手限购配置

字段同 `DouyinLimit`：`LimitEnabled`、`MaxCountByUser`（累积限购）、`MaxCountByOrder`（每单限购）、`MinCountByOrder`（每单至少购买）。

```
wdjlcli config set -k KsLimit -v {"LimitEnabled":true,"MaxCountByUser":10,"MaxCountByOrder":2} -s <店铺ID>
```

---

#### `WxShopLimit` — 微信小店限购配置

| 字段 | 类型 | 说明 |
|------|------|------|
| `LimitEnabled` | bool | 是否开启限购 |
| `LimitType` | int? | 1=每日（默认），2=每周，3=每月，4=每年 |
| `MaxBuyCount` | int? | 限购件数 |

```
wdjlcli config set -k WxShopLimit -v {"LimitEnabled":true,"LimitType":1,"MaxBuyCount":5} -s <店铺ID>
```

---

#### `ShopDeliveryConfs` — 店铺发货与运费配置

> 建议通过 `wdjlcli config set -k shop.freight -s <店铺ID>` 交互式选择运费模板，而非手动构造 JSON。

JSON 数组，每个店铺一项。公共字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `ShopID` | string | 店铺ID（必填） |
| `ShopName` | string | 店铺名称（必填） |
| `PlatformEnum` | int | 平台：1=淘宝，2=天猫，3=拼多多，4=抖店，5=京东，6=快手，7=微信小店，8=阿里，9=小红书，11=TikTok |
| `ShippingTemplateId` | string? | 运费模板ID |
| `ShippingTemplateName` | string? | 运费模板名称 |
| `ShippingTemplateMode` | int? | 0=店铺默认运费模板（默认），1=自定义运费模板 |
| `PlatExten` | 对象 | 平台扩展配置（发货时间/预售/尺码模板等），字段随平台不同，见下 |

> 注意：旧版本的平铺字段 `DeliveryMode`/`SpotDeliveryHour`/`SizeChartTemplate` 已移入 `PlatExten`，按平台分别定义。

**PlatExten — 淘宝/天猫（TbPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `SpotDeliveryHour` | int? | 现货发货时间：1=当日，24=24h，48=48h（默认），72/120/168/240/360=3/5/7/10/15天 |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `Location` | 对象? | 发货地 `{"Text":"杭州","Value":"330100"}`（默认杭州） |

**PlatExten — 拼多多（PddPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeliveryMode` | int | 0=现货发货（默认），1=时段预售，2=定时预售 |
| `SpotDeliveryHour` | int? | 现货发货时间（DeliveryMode=0）：1=当日，24=24h，48=48h（默认） |
| `PeriodPreSaleDeliveryDays` | int? | 时段预售发货天数（DeliveryMode=1，默认11） |
| `TimedPreSaleEndTime` | DateTime? | 定时预售结束时间（DeliveryMode=2） |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartTemplateId` | string? | 尺码模板ID |
| `IsLogisticsDelivery` | bool | 是否物流发货（适用可无物流发货的类目） |
| `VirtualGoodsSpotDeliveryHour` | int? | 虚拟商品发货时间（虚拟卡券类目 goodsType 15/19 优先使用该值，未设置时回退 SpotDeliveryHour） |

**PlatExten — 抖店（DouyinPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeliveryMode` | int | 0=现货发货（默认），1=全款预售 |
| `SpotDeliveryHour` | int? | 现货发货时间（DeliveryMode=0）：1=当日，24=24h，48=48h（默认） |
| `PreSaleEndMode` | int | 预售结束方式（DeliveryMode=1）：0=指定日期（默认），1=指定天数后结束，2=无结束时间 |
| `PreSaleEndTime` | DateTime? | 预售结束时间（PreSaleEndMode=0） |
| `PreSaleEndAfterDays` | int? | 指定天数后结束（PreSaleEndMode=1，默认5） |
| `PreSaleDeliveryDays` | int? | 预售发货天数（默认2） |
| `PreSaleDeliveryTiming` | int | 预售发货时机：0=预售结束后发货，1=支付完成后发货（默认） |
| `SizeChartMode` | int? | 尺码模板选择方式：0=尺码模板名称（默认），1=自定义尺码模板图片 |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartImg` | string? | 尺码模板图片（SizeChartMode=1） |

**PlatExten — 京东（JdPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `SpotDeliveryHour` | int? | 现货发货时间：24=24h，48=48h（默认） |
| `MainImgMode` | int? | 主图模式：0=一套主图（默认），1=多套主图 |

**PlatExten — 快手（KuaishouPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeliveryMode` | int | 0=现货发货（默认），1=买家付款后N天发货 |
| `SpotDeliveryHour` | int? | 现货发货时间（DeliveryMode=0）：24=24h，48=48h（默认），72=72h |
| `PaidAfterDeliveryDays` | int? | 买家付款后发货天数（DeliveryMode=1） |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartTemplateId` | string? | 尺码模板ID |

**PlatExten — 微信小店（WxShopPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeliveryMode` | int | 0=现货发货（默认），1=买家付款后N天发货，2=预售结束后N天发货 |
| `SpotDeliveryHour` | int? | 现货发货时间（DeliveryMode=0）：1=当日，24=24h，48=48h（默认） |
| `PaidAfterDeliveryDays` | int? | 买家付款后发货天数（DeliveryMode=1，通常3-15天） |
| `PreSaleEndTime` | DateTime? | 预售结束时间（DeliveryMode=2） |
| `PreSaleEndAfterDeliveryDays` | int? | 预售结束后发货天数（DeliveryMode=2，默认2，通常2-3天） |
| `PreSaleEndHandleMode` | int | 预售结束后处理：0=商品下架（默认），1=转为现货销售 |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartTemplateId` | string? | 尺码模板ID |
| `AfterSaleAddressId` | string? | 售后地址ID |
| `AfterSaleAddressName` | string? | 售后地址名称 |

**PlatExten — 小红书（XhsPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `DeliveryMode` | int | 0=现货发货（默认），1=时段预售，2=定时预售 |
| `SpotDeliveryHour` | int? | 现货发货时间（DeliveryMode=0）：1=当日，24=24h，48=48h（默认） |
| `PeriodPreSaleDeliveryDays` | int? | 时段预售发货天数（DeliveryMode=1，默认11） |
| `TimedPreSaleEndTime` | DateTime? | 定时预售结束时间（DeliveryMode=2） |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartTemplateId` | string? | 尺码模板ID |

**PlatExten — 1688/阿里（AlibabaPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `SpotDeliveryHour` | int? | 现货发货时间（默认48） |
| `SizeChartTemplate` | string? | 尺码模板名称 |
| `SizeChartTemplateId` | string? | 尺码模板ID |
| `SendAddressId` | string? | 发货地址ID |
| `MinBuyCountMode` | int | 最低起订量取值：1=同步上家（默认；店铺互传 SourceBeginAmount / API 采集 minOrderQuantity），0=自定义 |
| `MinBuyCount` | int | 自定义最小起订量（Mode=0 使用；Mode=1 无上家值时回退；默认0→上货按1） |
| `SkuWeight` | int? | SKU重量（克），填写后同一值应用到全部SKU |

**PlatExten — TikTok（TKPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `SizeChartTemplate` | string? | 尺码模板名称（与店铺后台模板名称匹配） |

**PlatExten — 闲鱼（XianyuPlatExten）**：

| 字段 | 类型 | 说明 |
|------|------|------|
| `SendAddress` | string? | 发货地址 |
| `SpotDeliveryHour` | int? | 发货时间：0=不选择（默认），24=24小时，48=48小时 |

```
# 示例：拼多多店铺 + 抖音店铺
wdjlcli config set -k ShopDeliveryConfs -v [{"ShopID":"SHOP002","ShopName":"拼多多店铺","PlatformEnum":3,"ShippingTemplateMode":0,"PlatExten":{"DeliveryMode":0,"SpotDeliveryHour":48}},{"ShopID":"SHOP003","ShopName":"抖音店铺","PlatformEnum":4,"ShippingTemplateMode":0,"PlatExten":{"DeliveryMode":1,"PreSaleEndMode":1,"PreSaleEndAfterDays":5,"PreSaleDeliveryDays":2,"PreSaleDeliveryTiming":1,"SizeChartMode":0,"SizeChartTemplate":"通用尺码表"}}] -s <店铺ID>
```

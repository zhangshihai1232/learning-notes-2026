# 营销活动计算引擎设计指南

## 一、核心概念总览

计算引擎采用**配置驱动**的方式，将业务规则从代码中分离。核心概念如下：

| 概念 | 职责 | 配置位置 |
|------|------|---------|
| **计算路径（Path）** | 定义完整的算价链路 | `rules/{region}/paths/` |
| **计算器（Calculator）** | 单个活动类型的计算规则 | `rules/{region}/calculators/` |
| **互斥规则（Mutex Rule）** | 定义活动之间的互斥关系 | `rules/{region}/mutexRules/` |
| **基线价格（Benchmark Price）** | 计算门槛和优惠的价格基准 | `BenchmarkPriceEnum` |

---

## 二、核心概念详解

### 2.1 计算路径（Path）

**定义**：从开始到结束的一条完整算价链路。

**配置示例**（`HK/paths/GuideDefault.json5`）：
```json5
{
  "pathName": "GuideDefault",
  "description": "导购默认算价",
  "calculators": [
    "DiscountFoodCalculator",           // 1. 折扣菜
    "FullDiscountCalculator",          // 2. 门店满折
    "FullReduceAndDiscountStrategyCalculator",  // 3. 满折满减择优
    "UserCouponCalculator"             // 4. 优惠券
  ]
}
```

**执行顺序**：按 `calculators` 数组顺序依次执行。

---

### 2.2 计算器（Calculator）

**定义**：单个活动类型的计算规则，包含：
- 门槛基线（baseSillPrice）：判断是否满足活动条件
- 优惠基线（basePromPrice）：计算优惠金额的价格基准
- 择优策略（chooseBestStrategy）：多个同类活动选哪个

**两种类型**：

| 类型 | 含义 | 示例 |
|------|------|------|
| SINGLE_TYPE | 单一活动类型 | DiscountFoodCalculator（只算折扣菜） |
| MULTI_TYPE | 多活动类型择优 | ShippingFeeStrategyCalculator（运费择优） |

**配置示例**（SINGLE_TYPE）：
```json5
{
  "calculatorName": "DiscountFoodCalculator",
  "description": "折扣菜算子",
  "calculatorType": "SINGLE_TYPE",
  "activityType": 18,                    // 活动类型：折扣菜
  "baseSillPrice": "",                   // 门槛基线：空（折扣菜无门槛）
  "basePromPrice": "OriginPriceMainSku", // 优惠基线：主SKU原价
  "chooseBestStrategy": "channel_price_ulabel_activity_id"  // 择优策略
}
```

**配置示例**（MULTI_TYPE）：
```json5
{
  "calculatorName": "ShippingFeeStrategyCalculator",
  "description": "运费择优算子",
  "calculatorType": "MULTI_TYPE",
  "calculators": [
    "GoodsFreeShippingCalculator",   // 商品免运
    "ShippingReduceCalculator"       // 门店减运
  ],
  "optStrategy": "goodsFreeFeeFirst"  // 商品免运优先
}
```

---

### 2.3 互斥规则（Mutex Rule）

**定义**：某些活动不能同时使用。

**配置示例**（`HK/mutexRules/mutexRules.json5`）：
```json5
[
  {
    "name": "券与门店活动互斥",
    "description": "优惠券与折扣菜/满折/满减互斥",
    "level": "L3",
    "activityType": 9,              // 优惠券
    "mutexWith": [18, 920, 2, 3]  // 折扣菜、平台折扣菜、满减、满折
  },
  {
    "name": "券与运费活动互斥",
    "description": "优惠券与减运/免运互斥",
    "level": "L3",
    "activityType": 9,              // 优惠券
    "mutexWith": [4, 32]         // 减运、免运
  }
]
```

**互斥等级**：
- L1：静态规则（配置写死，不变）
- L2：动态规则（根据用户上下文决定）
- L3：实例规则（根据活动实例决定）

---

### 2.4 基线价格（Benchmark Price）

**定义**：计算门槛和优惠的价格基准。

| 枚举值 | 含义 | 说明 |
|---------|------|------|
| OriginPriceMainSku | 主SKU原价 | 单品折扣菜的优惠基准 |
| ActivityPriceAllOrderItemExcludeProductPromoOrderItem | 剔除折扣菜后的活动价 | 满折满减的门槛基准 |
| ActivityPriceAllOrderItemAndDiffMiniNeedPrice | 加购项活动价+最小起送补差 | 优惠券门槛基准 |
| OriginPriceShippingFee | 运费原价 | 运费活动的优惠基准 |

---

## 三、具体场景：香港用户导购下单

### 3.1 场景设定

**用户**：香港用户，在外卖APP导购页面下单

**购物车内容**：

| 商品 | 原价 | 数量 |
|------|------|------|
| 寿司A（折扣菜） | 30 HKD | 2 |
| 炒饭B | 25 HKD | 1 |

**配送费**：10 HKD
**最小起送价**：50 HKD

**可用活动**：
- 折扣菜：8折（寿司A）
- 门店满折：满70享8.5折
- 门店满减：满70减10
- 优惠券：满50减8（与门店活动互斥）

---

### 3.2 计算路径拆分

由于**优惠券与门店活动互斥**，`GuideDefault` 路径被拆分为 **2条子路径**：

```
基础路径 GuideDefault：
  DiscountFoodCalculator
  FullDiscountCalculator
  FullReduceAndDiscountStrategyCalculator
  UserCouponCalculator
        ↓ 根据互斥规则拆分
        ↓
┌─────────────────┬─────────────────┐
│   子路径 1      │   子路径 2      │
│ (有券，无门店)  │ (无券，有门店)  │
├─────────────────┼─────────────────┤
│ UserCoupon      │ DiscountFood    │
│                 │ FullDiscount    │
│                 │ FullReduceDiscount│
│                 │ UserCoupon(不执行)│
└─────────────────┴─────────────────┘
```

**拆分后的配置**（`HK/pathsChecked/GuideDefault.json5`）：
```json5
[
  {
    "pathName": "GuideDefault",
    "calculators": [
      {
        "calculatorName": "UserCouponCalculator",
        "conditions": ["couponMutexWithShopActivityCondition"],
        "conditionMatchType": "ALL_MATCH"  // 存在互斥条件才执行
      }
    ]
  },
  {
    "pathName": "GuideDefault",
    "calculators": [
      "DiscountFoodCalculator",
      "FullDiscountCalculator",
      "FullReduceAndDiscountStrategyCalculator",
      {
        "calculatorName": "UserCouponCalculator",
        "conditions": ["couponMutexWithShopActivityCondition"],
        "conditionMatchType": "ALL_NOT_MATCH"  // 不存在互斥条件才执行
      }
    ]
  }
]
```

---

### 3.3 子路径1：有券，无门店活动

**计算过程**：

| 步骤 | 计算器 | 计算 | 结果 |
|------|--------|------|------|
| 1 | UserCouponCalculator | 满足条件：存在互斥的门店活动（折扣菜、满折、满减） | 进入券计算 |
| 2 | UserCouponCalculator | 门槛基线：ActivityPriceAllAddItemAndDiffMiniNeedPrice<br/>= 30×2 + 25 + max(0, 50-85) = 85<br/>满足：85 ≥ 50 | 优惠：-8 HKD |

**最终价格**：
- 商品总价：85 HKD
- 配送费：10 HKD
- 优惠券：-8 HKD
- **合计**：87 HKD

---

### 3.4 子路径2：无券，有门店活动

**计算过程**：

| 步骤 | 计算器 | 计算 | 结果 |
|------|--------|------|------|
| 1 | DiscountFoodCalculator | 折扣菜：寿司A 30×0.8 = 24 | 寿司A原价：60 → 折后：48 |
| 2 | FullDiscountCalculator | 门槛基线：ActivityPriceAllAddItemExcludeProductPromoAddItem<br/>= 25（剔除折扣菜）<br/>不满足：25 < 70 | 无优惠 |
| 3 | FullReduceCalculator | 门槛基线：ActivityPriceAllAddItemExcludeProductPromoAddItem<br/>= 25<br/>不满足：25 < 70 | 无优惠 |
| 4 | UserCouponCalculator | 条件不满足（存在门店活动） | 不执行 |

**最终价格**：
- 商品总价：48（折扣菜）+ 25 = 73 HKD
- 配送费：10 HKD
- **合计**：83 HKD

---

### 3.5 最终结果

| 路径 | 金额 | 优惠 | 总价 |
|------|------|------|------|
| 子路径1（有券） | 87 HKD | -8 HKD | 87 HKD |
| 子路径2（无券） | 83 HKD | -12 HKD（折扣菜） | 83 HKD |

**最优选择**：子路径2（无券，用折扣菜）

---

## 四、配置文件结构

```
calculate-application/src/main/resources/rules/
├── HK/                                      # 香港地区
│   ├── calculators/                            # 计算器定义
│   │   ├── DiscountFoodCalculator.json5
│   │   ├── FullDiscountCalculator.json5
│   │   ├── FullReduceCalculator.json5
│   │   ├── FullReduceAndDiscountStrategyCalculator.json5
│   │   ├── UserCouponCalculator.json5
│   │   ├── GoodsFreeShippingCalculator.json5
│   │   └── ShippingReduceCalculator.json5
│   ├── mutexRules/                             # 互斥规则
│   │   └── mutexRules.json5
│   ├── paths/                                  # 基础路径定义
│   │   ├── GuideDefault.json5
│   │   ├── onlyDiscountFood.json5
│   │   ├── shopWithCoupon.json5
│   │   └── shopWithOutCoupon.json5
│   └── pathsChecked/                           # 拆分后的子路径（生成后缓存）
│       ├── GuideDefault.json5                    # 包含 2 条子路径
│       └── onlyDiscountFood.json5                # 包含 1 条子路径
├── BR/                                      # 巴西地区
├── SA/                                      # 沙特地区
└── ...
```

---

## 五、活动类型映射

| activityType | 活动名称 | 计算器 |
|-------------|---------|--------|
| 2 | 门店满减 | FullReduceCalculator |
| 3 | 门店满折 | FullDiscountCalculator |
| 4 | 门店减运 | ShippingReduceCalculator |
| 9 | 优惠券 | UserCouponCalculator |
| 18 | 折扣菜 | DiscountFoodCalculator |
| 32 | 商品免运 | GoodsFreeShippingCalculator |
| 920 | 平台营销折扣菜 | FurtherReductionCalculator |

---

## 六、配置加载流程

```
应用启动
  ↓
RulesResourceLoader.init()
  ↓
┌─────────────────────────────────┐
│ 1. 扫描 rules/*/calculators/  │
│    发现所有地区代码           │
│    (HK, BR, SA, ...)        │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────────┐
│ 2. 对每个地区加载：          │
│    - mutexRules.json5        │
│    - calculators/*.json5     │
│    - paths/*.json5          │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────────┐
│ 3. 根据互斥规则拆分路径     │
│    生成 pathsChecked/         │
│    中的子路径配置           │
└────────────┬────────────────┘
             ↓
┌─────────────────────────────────┐
│ 4. 缓存到内存：              │
│    PromotionRulesConfig        │
│    promotionRulesConfigMap    │
│    .put(region, config)      │
└─────────────────────────────┘
```

---

## 七、计算执行流程

```
1. 接收请求
   ├─ 用户信息
   ├─ 订单信息（购物车商品）
   ├─ 门店信息（配送费、起送价）
   └─ 地区代码（HK, BR, ...）

2. 构建计算上下文
   ├─ 召回可用活动
   ├─ 获取地区配置
   └─ 选择计算路径

3. 执行计算路径
   ├─ 路径 1: DiscountFood → FullDiscount → Coupon
   ├─ 路径 2: DiscountFood → FullReduce → Coupon
   └─ ...（根据互斥规则拆分）

4. 每条路径执行
   ├─ 对每个计算器：
   │  ├─ 获取对应的活动列表
   │  ├─ 按条件过滤（互斥等）
   │  ├─ 择优策略选择最优活动
   │  └─ 计算优惠金额
   └─ 汇总所有计算器的结果

5. 路径择优
   ├─ 比较各路径的总优惠
   ├─ 选择最优路径
   └─ 返回最优结果
```

---

## 八、关键设计特性

### 8.1 配置驱动

通过修改 JSON5 配置即可调整计算逻辑，无需改代码。

### 8.2 多路径支持

同一场景根据互斥规则拆分多条路径，自动选择最优结果。

### 8.3 地区隔离

不同国家（HK, BR, SA 等）有独立配置，同一套代码适配多地区。

### 8.4 预生成路径

`pathsChecked/` 目录缓存拆分后的子路径，避免运行时性能开销。

---

## 九、常见问题

### Q1: 为什么路径需要拆分？

**A**: 因为存在互斥关系。例如：
- 优惠券与门店活动互斥
- 满折与满减互斥

拆分为多条路径后，每条路径只包含兼容的活动，最后选择最优路径。

### Q2: SINGLE_TYPE 和 MULTI_TYPE 有什么区别？

**A**:
- SINGLE_TYPE：处理单一活动类型，如 DiscountFoodCalculator 只算折扣菜
- MULTI_TYPE：处理多个活动类型的择优，如 ShippingFeeStrategyCalculator 在商品免运和门店减运中选择

### Q3: baseSillPrice 和 basePromPrice 有什么区别？

**A**:
- baseSillPrice（门槛基线）：判断是否满足活动条件
- basePromPrice（优惠基线）：计算优惠金额的价格基准

例如：满减 "满70减10"
- baseSillPrice: 订单金额 ≥ 70 满足条件
- basePromPrice: 订单金额 × 10% 计算优惠

### Q4: paths/ 和 pathsChecked/ 有什么区别？

**A**:
- `paths/`：基础路径定义，由人工配置
- `pathsChecked/`：拆分后的子路径，由系统生成并缓存

---

## 十、文件位置速查

| 概念 | 文件路径 |
|------|---------|
| 规则加载器 | `calculate-application/.../RulesResourceLoader.java` |
| 配置文件 | `calculate-application/src/main/resources/rules/{region}/` |
| 计算引擎入口 | `calculate-engine/.../PromoCalcEngine.java` |
| 计算上下文 | `calculate-engine/.../CalculateContext.java` |
| 基线价格枚举 | `calculate-engine/.../BenchmarkPriceEnum.java` |

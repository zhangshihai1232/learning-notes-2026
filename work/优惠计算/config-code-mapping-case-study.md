# 配置与代码关系案例研究

## 一、完整的数据流转链路

```
JSON5 配置文件
    ↓ (启动时加载)
RulesResourceLoader.loadCalculators()
    ↓
DefinedCalculator (配置层对象)
    ↓
PathDetailConfigService.convertToCalculatorDetail()
    ↓
CalculatorDetail (详情层对象，含枚举转换)
    ↓
PathSplitDetailService.splitPathDetail()
    ↓
List<PathDetail> (拆分后的子路径)
    ↓
写入 pathsChecked/*.json5 (缓存)
    ↓
运行时查询
    ↓
PathBuildForEngineService.getSplitPaths()
    ↓
返回 List<PathDetail> (用于上层业务逻辑)
```

---

## 二、具体案例：DiscountFoodCalculator（折扣菜算子）

### 2.1 配置文件

**文件位置**: `calculate-application/src/main/resources/rules/HK/calculators/DiscountFoodCalculator.json5`

```json5
{
  "calculatorName": "DiscountFoodCalculator",
  "description": "B营销折扣菜算子",
  "calculatorType": "SINGLE_TYPE",
  "activityType": 18,
  "baseSillPrice": "",
  "basePromPrice": "OriginPriceMainSku",
  "chooseBestStrategy": "channel_price_ulabel_activity_id"
}
```

### 2.2 配置加载与转换

#### 步骤 1：JSON5 解析为 DefinedCalculator

**文件**: `RulesResourceLoader.java:170-200`

```java
private void loadCalculators(String region, PromotionRulesConfig config) throws IOException {
    String calcPath = String.format("classpath*:rules/%s/calculators/*.json5", region);
    Resource[] resources = RESOLVER.getResources(calcPath);
    List<DefinedCalculator> calculators = Lists.newArrayList();

    for (Resource resource : resources) {
        String content = loadResourceContent(resource);
        // JSON5 字符串 -> DefinedCalculator 对象
        DefinedCalculator calculator = Json5.parseJson(content, DefinedCalculator.class);
        calculators.add(calculator);
    }
    config.setDefinedCalculators(calculators);
}
```

#### 步骤 2：DefinedCalculator 转换为 CalculatorDetail

**文件**: `PathDetailConfigService.java:223-278`

```java
private CalculatorDetail convertToCalculatorDetail(
        PromotionRulesConfig config,
        DefinedCalculator definedCalculator) {

    // 关键：字符串价格名称 -> 枚举对象
    BenchmarkPriceEnum baseSillPrice = findDefinedPrice(config, definedCalculator.getBaseSillPrice());
    BenchmarkPriceEnum basePromPrice = findDefinedPrice(config, definedCalculator.getBasePromPrice());

    // 构建详情对象，字段全部拷贝
    return CalculatorDetail.builder()
            .calculatorName(definedCalculator.getCalculatorName())
            .calculatorType(definedCalculator.getCalculatorType())
            .activityType(definedCalculator.getActivityType())
            .baseSillPrice(baseSillPrice)        // String -> Enum
            .basePromPrice(basePromPrice)            // String -> Enum
            .chooseBestStrategy(definedCalculator.getChooseBestStrategy())
            // ...
            .build();
}
```

**关键转换**：`findDefinedPrice()` 方法（第 288-304 行）

```java
private BenchmarkPriceEnum findDefinedPrice(PromotionRulesConfig config, String priceName) {
    if (priceName == null || priceName.isEmpty()) {
        return null;  // 空值允许（表示无门槛）
    }

    // 从配置的 definedPrices Map 中查找
    BenchmarkPriceEnum benchmarkPrice = config.getDefinedPrices().get(priceName);
    if (benchmarkPrice == null) {
        throw new IllegalArgumentException(String.format("价格定义 [%s] 不存在", priceName));
    }

    return benchmarkPrice;
}
```

#### 步骤 3：价格名称到枚举的映射

**配置**中 `"basePromPrice": "OriginPriceMainSku"` 对应：

**枚举定义**: `BenchmarkPriceEnum.java:13`

```java
public enum BenchmarkPriceEnum {
    OriginPriceMainSku(100000, "主SKU原价", ""),
    // ... 其他价格类型
}
```

**对应关系**：

| 配置中的字符串 | 枚举值 | 用途 |
|--------------|--------|------|
| `OriginPriceMainSku` | `OriginPriceMainSku(100000)` | 折扣菜的优惠基准 |
| `ActivityPriceAllOrderItemExcludeProductPromoOrderItem` | `ActivityPriceAllOrderItemExcludeProductPromoOrderItem(500000)` | 满折满减的门槛基准 |
| `ActivityPriceAllOrderItemAndDiffMiniNeedPrice` | `ActivityPriceAllOrderItemAndDiffMiniNeedPrice(600000)` | 优惠券的门槛基准 |

### 2.3 最终的 CalculatorDetail 结构

**文件**: `CalculatorDetail.java:27-73`

```java
@Data
@Builder
public class CalculatorDetail {
    // 基础字段
    private String calculatorName;           // "DiscountFoodCalculator"
    private String description;              // "B营销折扣菜算子"
    private CalculatorType calculatorType;   // SINGLE_TYPE
    private Integer activityType;            // 18

    // 价格字段（已从 String 转换为 BenchmarkPriceEnum）
    private BenchmarkPriceEnum baseSillPrice;   // null（折扣菜无门槛）
    private BenchmarkPriceEnum basePromPrice;   // OriginPriceMainSku(100000)

    // 策略字段（仍为字符串，由其他组件解析）
    private String chooseBestStrategy;        // "channel_price_ulabel_activity_id"
    private String chooseBenefitsStrategy;     // null

    // 互斥规则
    private List<DefinedMutexRule> mutexRules;  // 自动填充全局规则
}
```

---

## 三、具体案例：FullReduceAndDiscountStrategyCalculator（满折满减择优）

### 3.1 配置文件

**文件位置**: `calculate-application/src/main/resources/rules/HK/calculators/FullReduceAndDiscountStrategyCalculator.json5`

```json5
{
  "calculatorName": "FullReduceAndDiscountStrategyCalculator",
  "description": "满减满折算子",
  "calculatorType": "MULTI_TYPE",
  "calculators": [
    "FullDiscountCalculator",
    "FullReduceCalculator"
  ],
  "optStrategy": "fullDiscountFirst"
}
```

### 3.2 递归转换过程

**文件**: `PathDetailConfigService.java:227-239`

```java
private CalculatorDetail convertToCalculatorDetail(
        PromotionRulesConfig config,
        DefinedCalculator definedCalculator) {

    List<CalculatorDetail> dependentCalculators = null;

    // 策略算子（MULTI_TYPE）：递归转换依赖的算子
    if (definedCalculator.isMultiActivity()
            && !CollectionUtils.isEmpty(definedCalculator.getCalculators())) {

        dependentCalculators = definedCalculator.getCalculators().stream()
                .map(name -> {
                    // 查找依赖的算子定义
                    DefinedCalculator dependency = config.getCalculator(name);

                    // 递归调用：深度优先遍历
                    return convertToCalculatorDetail(config, dependency.deepCopy());
                })
                .collect(Collectors.toList());
    }

    return CalculatorDetail.builder()
            .calculatorName(definedCalculator.getCalculatorName())
            .calculatorType(definedCalculator.getCalculatorType())
            .dependentCalculators(dependentCalculators)  // 填充依赖列表
            .optStrategy(definedCalculator.getOptStrategy())  // "fullDiscountFirst"
            .build();
}
```

**转换后的结构**：

```
FullReduceAndDiscountStrategyCalculator (MULTI_TYPE)
  ├─ dependentCalculators:
  │   ├─ FullDiscountCalculator (SINGLE_TYPE)
  │   │   ├─ activityType: 3
  │   │   ├─ baseSillPrice: ActivityPriceAllOrderItemExcludeProductPromoOrderItem
  │   │   └─ chooseBestStrategy: "byUserLabels"
  │   └─ FullReduceCalculator (SINGLE_TYPE)
  │       ├─ activityType: 2
  │       ├─ baseSillPrice: ActivityPriceAllOrderItemExcludeProductPromoOrderItem
  │       └─ chooseBestStrategy: "NewShopUserFirst"
  └─ optStrategy: "fullDiscountFirst"
```

---

## 四、路径拆分案例：GuideDefault

### 4.1 基础路径配置

**文件位置**: `calculate-application/src/main/resources/rules/HK/paths/GuideDefault.json5`

```json5
{
  "pathName": "GuideDefault",
  "description": "导购默认算价",
  "calculators": [
    "DiscountFoodCalculator",
    "FullDiscountCalculator",
    "FullReduceAndDiscountStrategyCalculator",
    "UserCouponCalculator"
  ]
}
```

### 4.2 互斥规则配置

**文件位置**: `calculate-application/src/main/resources/rules/HK/mutexRules/mutexRules.json5`

```json5
[
  {
    "name": "券与门店活动互斥",
    "activityType": 9,
    "condition": "couponMutexWithShopActivityCondition",
    "mutexWith": [18, 920, 2, 3]
  }
]
```

### 4.3 拆分逻辑

**拆分规则**：
1. 识别有互斥规则的算子：`UserCouponCalculator`（activityType=9）
2. 根据 `mutexWith` 列表拆分条件组合
3. 生成 2^n 条子路径（n = 互斥类型数量）

**拆分结果**（简化版）：

| 子路径 | DiscountFood | FullDiscount | UserCoupon | 条件 |
|--------|--------------|---------------|-------------|--------|
| 路径 1 | 执行 | 执行 | 执行 | 存在互斥活动时执行 |
| 路径 2 | 执行 | 执行 | 不执行 | 不存在互斥活动时执行 |

### 4.4 拆分后的配置文件

**文件位置**: `calculate-application/src/main/resources/rules/HK/pathsChecked/GuideDefault.json5`

```json5
[
  {
    "pathName": "GuideDefault",
    "calculators": [
      {
        "calculatorName": "UserCouponCalculator",
        "conditions": ["couponMutexWithShopActivityCondition"],
        "conditionMatchType": "ALL_MATCH",
        "dropPathWhenNoValidActivities": true
      }
    ]
  },
  {
    "pathName": "GuideDefault",
    "calculators": [
      {
        "calculatorName": "DiscountFoodCalculator",
        "dropPathWhenNoValidActivities": false
      },
      {
        "calculatorName": "FullDiscountCalculator",
        "dropPathWhenNoValidActivities": false
      },
      {
        "calculatorName": "FullReduceAndDiscountStrategyCalculator",
        "dropPathWhenNoValidActivities": false
      },
      {
        "calculatorName": "UserCouponCalculator",
        "conditions": ["couponMutexWithShopActivityCondition"],
        "conditionMatchType": "ALL_NOT_MATCH",
        "dropPathWhenNoValidActivities": false
      }
    ]
  }
]
```

**关键字段说明**：

| 字段 | 值 | 含义 |
|------|------|------|
| `conditions` | `["couponMutexWithShopActivityCondition"]` | 需要满足的条件 |
| `conditionMatchType` | `ALL_MATCH` | 所有条件满足时执行 |
| `conditionMatchType` | `ALL_NOT_MATCH` | 所有条件不满足时执行 |
| `dropPathWhenNoValidActivities` | `true`/`false` | 无有效活动时是否丢弃路径 |

---

## 五、配置字段到代码逻辑的映射总结

| 配置字段 | 配置类型 | 代码类型 | 转换位置 | 用途 |
|----------|----------|----------|----------|------|
| `calculatorName` | String | String | 直接拷贝 | 唯一标识算子 |
| `calculatorType` | `"SINGLE_TYPE"` | `CalculatorType.SINGLE_TYPE` | Enum 解析 | 区分单活动/策略算子 |
| `activityType` | `18` | `Integer` | 直接拷贝 | 活动类型ID |
| `baseSillPrice` | `"OriginPriceMainSku"` | `BenchmarkPriceEnum` | `PathDetailConfigService.java:257` | 门槛价格基准 |
| `basePromPrice` | `"ActivityPriceAllAddItem..."` | `BenchmarkPriceEnum` | `PathDetailConfigService.java:258` | 优惠价格基准 |
| `chooseBestStrategy` | `"byUserLabels"` | `String` | 直接拷贝 | 择优策略名称（由引擎解析） |
| `chooseBenefitsStrategy` | `"maxReduceAndLowestSill"` | `String` | 直接拷贝 | 权益择优策略名称 |
| `optStrategy` | `"fullDiscountFirst"` | `String` | 直接拷贝 | 策略算子选择策略 |
| `mutexWith` | `[18, 920, 2, 3]` | `List<Integer>` | 自动填充 | 互斥活动类型列表 |
| `conditionMatchType` | `"ALL_MATCH"` | `ConditionMatchType` | 拆分时填充 | 条件组合逻辑 |

---

## 六、核心类职责

| 类名 | 职责 | 所在模块 |
|------|------|---------|
| `DefinedCalculator` | JSON5 解析结果，包含字符串字段 | application（配置层） |
| `CalculatorDetail` | 详情对象，包含枚举转换和深拷贝逻辑 | application（配置层） |
| `BenchmarkPriceEnum` | 价格类型枚举定义 | engine（核心层） |
| `PromotionRulesConfig` | 地区配置容器，包含所有配置 | application（配置层） |
| `RulesResourceLoader` | 启动时加载 JSON5 配置 | application（配置层） |
| `PathDetailConfigService` | 配置转换和校验 | application（配置层） |
| `PathSplitDetailService` | 根据互斥规则拆分路径 | application（配置层） |

---

## 七、关键代码位置速查

| 功能 | 文件路径 |
|------|---------|
| JSON5 加载 | `calculate-application/.../RulesResourceLoader.java:170-200` |
| String 到 Enum 转换 | `calculate-application/.../PathDetailConfigService.java:288-304` |
| 递归转换策略算子 | `calculate-application/.../PathDetailConfigService.java:227-239` |
| 价格枚举定义 | `calculate-engine/.../BenchmarkPriceEnum.java` |
| CalculatorDetail 定义 | `calculate-application/.../dto/CalculatorDetail.java` |
| 路径拆分逻辑 | `calculate-application/.../PathSplitDetailService.java` |
| 互斥规则定义 | `calculate-application/.../domain/DefinedMutexRule.java` |
| 条件匹配类型 | `calculate-application/.../enums/ConditionMatchType.java` |

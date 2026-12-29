# Flutter / Dart 规则

## 偏好与选型

- **UI 组件**：优先使用 Cupertino 风格组件（iOS 为主）。
- **网络客户端**：默认使用 **Dio**。

## 资源路径（强制：禁止字符串拼接）

- 图片、字体、JSON、Lottie 等资源路径**必须写成完整字面量**，禁止动态拼接（如 `'assets/icons/$name.png'`、`"ic_" + type + ".png"`）。
- **原因**：`flutter_asset_cleaner` 等工具通过静态字符串扫描判断引用，拼接路径会被误判为未使用而删除。
- 集中定义在资源常量类 / 枚举中（如 `AppAssets.iconHome = 'assets/icons/ic_home.png'`）。

## UI 文案（强制：禁止分段拼接）

- 界面展示的字符串保持完整字面量（推荐使用整句模板如 `'订单号：$orderId，金额：$amount 元'`），禁止 `"订单号：" + orderId + "，金额：" + amount + "元"` 这类分段拼接，便于出问题时全局搜索定位。
- 多语言场景走 i18n key，禁止分词拼装。

## 文本样式（强制）

- 所有 `TextStyle` **必须显式设置 `color`**（取自主题 / 设计 Token，如 `AppColors.textPrimary`），禁止依赖默认色或硬编码 `Color(0xFF...)`，避免深色模式下展示异常或不可见。

## JSON 解析（强制使用 `g_json`）

- 用法：`JSON.parse(str)` / `JSON(map)` 入口；取值 `json['a']['b'].stringValue` / `.integerValue` / `.booleanValue`；Model 用 `factory X.fromJson(JSON json)`。
- **禁止** `jsonDecode` 直接解析业务数据、手动 `Map<String, dynamic>` 取值、`as` 强制类型转换。

## 原生桥接（iOS / Android）

- Channel name 全局唯一并集中维护（如 `AppChannels` 常量类）。
- 原生侧入口集中在专用 `*Plugin.swift`（iOS，`FlutterError` 回传错误）和 `*Plugin.kt`（Android，`MethodChannel.Result.error(...)` 回传错误）。
- Dart 侧包装为业务接口，调用方不直接持有 `MethodChannel`。

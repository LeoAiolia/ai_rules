# Android 规则

- **UI**：新增 UI 优先 **Jetpack Compose**；已有 XML 视图保持现状，不做无收益重写。
- **架构与 DI**：MVVM + Jetpack（`ViewModel` + `StateFlow`）+ **Hilt**；新代码优先 `Flow` 而非 `LiveData`。
- **数据存储**：结构化数据用 **Room**，轻量配置用 **DataStore**；敏感信息用 **Android Keystore**（配合 **Tink**），**`EncryptedSharedPreferences` 已废弃，禁止使用**。

> 与 Flutter 桥接的约定见 `flutter.md` 的「原生桥接」一节。

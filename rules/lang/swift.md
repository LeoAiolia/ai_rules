# Swift / iOS 规则

- 基线：**Swift 6+**，最低支持 **iOS 16+**。
- **UI 与架构**：优先 **SwiftUI**，兼容已有 UIKit；采用 **MVVM**。
- **状态管理**：新代码使用 **Observation（`@Observable`，需 iOS 17+）**，兼容 iOS 16 时用 `ObservableObject`。**Combine 仅限维护已有代码，新代码不再引入**。
- **结构化存储**：优先 **SwiftData / CoreData**（已有项目）或 **GRDB**（新项目按需选型）。
- **包管理**：优先 **SPM**；已有 CocoaPods 工程保持现状，不做无收益迁移。

> 与 Flutter 桥接的约定见 `flutter.md` 的「原生桥接」一节。

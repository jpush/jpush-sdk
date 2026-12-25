# JPush 6.4.0 静态 Framework · UTS 集成测试

本分支提供 normal 版 Release 静态库，供 UTS 集成测试使用。请同时添加并链接以下两个仓库的产品。

| 产品 | 仓库 | 分支 |
| --- | --- | --- |
| JCore | https://github.com/jpush/jcore-sdk.git | `customer/uts-static-framework-5.7.0` |
| JPush | https://github.com/jpush/jpush-sdk.git | `customer/uts-static-framework-6.4.0` |

## CocoaPods

在应用的 Podfile 中显式指定两个分支，避免解析到其他渠道的 JCore。

```ruby
pod 'JCore', :git => 'https://github.com/jpush/jcore-sdk.git', :branch => 'customer/uts-static-framework-5.7.0'
pod 'JPush', :git => 'https://github.com/jpush/jpush-sdk.git', :branch => 'customer/uts-static-framework-6.4.0'
```

JPush 的 Podspec 保留 `JCore > 5.5.0` 约束。本次测试使用上表中的版本组合。

## Swift Package Manager 与手动集成

Swift Package Manager 需要分别添加两个包并选择对应分支。JPush 的 Package.swift 不会自动引入 JCore。保留两边的 Wrapper 以提供系统链接设置和隐私清单。

手动集成时请使用仓库根目录下的 `JPush.xcframework`。真机支持 arm64，模拟器支持 arm64 和 x86_64。两个切片都包含公开头文件、模块声明和隐私清单。JPush 另含三个目标架构的公开 Swift 接口。

同一应用只链接一种包型，避免同时引入 normal、noidfa 或 pure 造成重复符号。此分支未提供 Extension 产品，也未发布正式版本或 Tag。请在目标 UTS 工程中验证运行效果。

# Glamourer-CN

适用于《最终幻想 XIV》国服的 Glamourer 简体中文版。基于 [Ottermandias/Glamourer 1.7.1.3](https://github.com/Ottermandias/Glamourer/tree/1.7.1.3)，面向 Dalamud API 15。正式版请从 [Endfish 插件源](https://github.com/endfish/DalamudPlugins) 安装。先启用兼容的 Penumbra，再启用 Glamourer-CN。请先备份配置和设计，并停用其他版本的 Glamourer。

## 使用开发版

1. 备份已有的 Glamourer 配置和设计。启用兼容的 Penumbra 或 Penumbra-CN，在卫月中停用原有的 Glamourer，保留安装文件和配置。
2. 在 `/xlsettings` 中将开发版 `Glamourer.dll` 的完整路径添加为开发插件，然后在 `/xlplugins` 的开发插件列表中启用。
3. 输入 `/glamourer` 打开窗口，确认标题含有 **Glamourer-CN**，检查设计、文件夹和自动化绑定。如列表异常为空，先停用开发版，检查配置目录。
4. 切回时先停用开发版，再启用原插件。两者读写同一份配置和设计，切换版本不会撤销编辑。

程序集、`Name` 和 `InternalName` 均保留为 `Glamourer`。请同时只启用一个版本。此版本使用 Glamourer IPC 1.8、Penumbra API 5.19 和第一版 GameState、ModManager、CollectionManager 适配器。

旧设计中的 Customize+ 关联字段仅在本地保存时保留，不会应用或通过 IPC 转发。此版采用上游功能范围，未移植其他分支的坐骑替换或召唤物自动化。

## 构建

使用 .NET 10 SDK 和国服卫月开发程序集。将 `DALAMUD_HOME` 设为开发程序集所在目录，在仓库根目录执行以下 PowerShell 命令。

```powershell
git -c url.https://github.com/.insteadOf=git@github.com: submodule update --init --recursive
dotnet build Glamourer/Glamourer.csproj -c Debug -p:Platform=x64 -p:DalamudLibPath="$env:DALAMUD_HOME/"
```

产物位于 `Glamourer/bin/Debug`。使用固定开发路径时，需一并复制该目录中的清单和全部依赖。

## 本地化与兼容性

- `Cn/zh-CN` 按项目和源文件组织简体中文词条。每条记录包含原文字面量、译文、预期出现次数以及可选的出现序号（从零开始）。
- `Cn/Localizer` 使用 Roslyn 检查插值、占位符、控件标记和匹配数量，在 `obj` 目录生成编译副本。同步上游时需要复核匹配失败的词条并检查新增文案。
- `Cn/GameData` 处理国服角色名、服务器识别和动态文本。命令参数、数据键、接口名称、用户设计及外部模组提供的内容保留原文。

感谢 [Glamourer 上游作者及贡献者](https://github.com/Ottermandias/Glamourer) 和各依赖项目。部分中文译文参考并沿用自 [MeowZWR/Glamourer-CN](https://github.com/MeowZWR/Glamourer-CN/tree/1.7.1.7-cn)，共用组件的译文和构建工具沿用自 Penumbra-CN。原项目采用 [Apache License 2.0](LICENSE)。

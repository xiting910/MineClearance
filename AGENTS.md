# AGENTS.md

本文件面向在本仓库工作的 AI agent. 开始改动前先读本文件, 并遵守其中的要求.

## 工作区说明

MineClearance 是基于 Avalonia UI 12 和 .NET 11 (C# 15) 的跨平台扫雷游戏, 采用 Clean Architecture 和 MVVM (CommunityToolkit.Mvvm). 主要功能包括多种难度与自定义种子、无猜体验、失败复盘、存档恢复、历史记录、主题与背景、自动更新和单实例运行.

目录结构:

- `srcs/MineClearance.Core/` — 领域层. 游戏核心 (`Game`, `GameManager`), 棋盘 (`MineField`, `GameBoardDictionary`), 雷区生成 (`MineGenerator`), 无猜求解 (`MineSolver`), 计时 (`GameTimer`), 模型/枚举/接口和 `AddCore()` DI 注册.
- `srcs/MineClearance.Infrastructure/` — 基础设施层. 存档与历史 (`GameDataRepository`), 更新 (`UpdateService`, `BootstrapUpdateHelper`), 日志 (`FileLoggerProvider`), 单实例 (`SingleInstanceServer`), 未处理异常 (`UnhandledExceptionHelper`) 和 `AddInfrastructure()` DI 注册; 引用 Core.
- `srcs/MineClearance.UI/` — 表现层. `Views/` 为 Avalonia 视图, `ViewModels/` 为视图模型, 另有 UI 模型和转换器; 入口是 `Program.cs` / `App.axaml.cs`, 主窗口是 `ShellWindow.axaml`; 引用 Infrastructure, 并通过 `AddCore()` + `AddInfrastructure()` 组装服务.
- `tests/` — 三个测试项目 `MineClearance.Core.Tests`, `MineClearance.Infrastructure.Tests`, `MineClearance.UI.Tests`, 使用 xUnit v3 + Moq 和 Microsoft.Testing.Platform.
- `docs/` — `Architecture.html` 交互式架构图和 README 截图.
- `.github/` — CI, CodeQL, dependency review, release 等 workflow 和 Issue / PR 模板.
- `.agents/skills/` — 仓库级技能, 版本锁定在 `skills-lock.json` (来源 dotnet/skills, MIT).

根目录的构建配置: `MineClearance.slnx` 是解决方案; `Directory.Build.props` 统一构建属性和版本; `Directory.Packages.props` 集中管理 NuGet 版本 (CPM); `.editorconfig` 是代码风格规则; `global.json` 固定 SDK 版本和测试运行器. README.md 为中文主文档, README.en.md 为英文版.

## 常用命令

在仓库根目录运行:

```bash
dotnet build
dotnet test
dotnet run --project srcs/MineClearance.UI
```

## 开发约定

- **代码风格以 `.editorconfig` 为准**: 根目录 `.editorconfig` 是该仓库代码风格的唯一权威, 其中的规则非常多 (缩进, 命名, 修饰符, 表达式风格, 括号, 空白, 分析器严重级别等), 必须逐条遵守.
- `.editorconfig` 中的每一条规则都是强制的, 即使它的严重级别写的是 `suggestion`; 不要因为规则没有让构建报错就忽略. 不要只依据本文件或现有代码的例子推断风格, 与 `.editorconfig` 不一致时以 `.editorconfig` 为准.
- 同时遵守 `Directory.Build.props` 中的现有设置; 构建时会执行代码风格检查 (`EnforceCodeStyleInBuild`), 不要削弱分析器或警告设置.
- 包版本统一写在 `Directory.Packages.props` (CPM), 不在 `.csproj` 里写 `Version`.
- 修改行为时同步新增或更新对应测试, 确保 `dotnet build` 和 `dotnet test` 通过.
- 提交信息使用 Conventional Commits; 重要变更记录到 `CHANGELOG.md` 的 `[Unreleased]` 部分.

## XML 文档注释 (强制)

适用于仓库内所有 C# 源码. 新增或修改代码时, 同时补齐或更新对应的 XML 文档注释.

1. **全覆盖**: 每个类型 (class / struct / record / interface / enum / delegate, 含嵌套类型) 和每个成员 (字段, 常量, 属性, 索引器, 构造函数, 方法, 事件, 枚举成员等), 不论访问级别和成员类型, 都必须有 IDE 可识别的 XML 文档注释 (声明前的 `///` 注释).
2. **语言**: 注释正文用中文; 标点用英文半角 (`,`, `.`, `:`, `;`, `()` 等), 不用全角标点.
3. **简短**: 用 `<summary>` 简短说明; 默认不写 `<remarks>`, 除非确有必要.
4. **按签名补标签**:
   - 有参数: 每个参数写 `<param name="参数名">说明</param>`.
   - 有返回值: 返回类型不是 `void` 且不是非泛型 `Task` / `ValueTask` 时写 `<returns>说明</returns>`; `Task<T>` / `ValueTask<T>` 等有结果的异步返回类型要写, 纯 `Task` 或 `ValueTask` 不写.
   - 会抛出异常: 写 `<exception cref="异常类型">说明</exception>`.
   - 有泛型参数: 写 `<typeparam name="T">说明</typeparam>`.
5. **引用写法**: 引用类型或成员用 `<see cref="类型或成员"/>`, 引用关键字用 `<see langword="null"/>` / `<see langword="true"/>` 等, 引用参数用 `<paramref name="参数名"/>`, 引用泛型参数用 `<typeparamref name="T"/>`; 不要只写纯文本.
6. **继承文档**: 实现接口成员或重写基类成员时优先用 `<inheritdoc/>`; 没有可继承的文档时按上述要求写完整.
7. **方法体内少注释**: 让代码自解释, 默认不写行内注释; 只在解释不明显的意图或原因时写必要的注释, 不复述代码.

示例:

```csharp
/// <summary>
/// 获取指定位置的相邻地雷数量.
/// </summary>
/// <param name="position">要检查的格子位置.</param>
/// <returns>相邻地雷数量; 没有相邻地雷时返回 <c>0</c>.</returns>
/// <exception cref="ArgumentOutOfRangeException">当 <paramref name="position"/> 超出棋盘范围时抛出.</exception>
public int GetAdjacentMineCount(Position position)
```

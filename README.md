# Splash 简体中文版（基于 apple7-m1-1.9.1）

## 文件说明

| 文件 | 用途 |
|---|---|
| `translation.patch` | 完整补丁（29 个文件），相对上游 `apple7-m1-1.9.1` |
| `L10n.swift` | 新增文件：翻译表 + `L()` / `LTitle()` 函数 |
| `chat.html` | 浏览器聊天页面（已翻译） |

## 一、界面翻译

- 新增 `L10n.swift`：约 625 条中英对照词典
- 所有 SwiftUI 界面文案改为 `L(...)` 调用
- 聊天 transcript 网页（`Transcript/*.html|js`）按钮文字改中文
- 浏览器聊天页面 `server/chat.html` 全文改中文

### 语言切换

- 窗口工具栏右侧地球图标按钮
- 菜单栏面板底部「界面语言」行
- 存 UserDefaults 的 `language` 键，默认简体中文

### 启动选项英文提示

中文模式下显示「中文 (English)」，英文模式下纯英文：

- 标题：`LTitle("Context length")` → 「上下文长度 (Context length)」
- 下拉框选项同样处理
- 采样选项（Temperature、Top P/K、各类 penalty）也带英文提示

实现要点：`LaunchOption` 的 `main`/`memory`/`cache`/`inference`/`network`/`api`/`requests`
和 `Sampling.main`/`more` 都从 `static let` 改成 `static var` 计算属性，
否则语言切换后标题不会重新求值。`LaunchOptions` 视图读取 `@Environment(\.language)`
触发重建。

### 数字单位跟随语言

`Format.count` 用 `L10n.numberLocale`（中文 `zh_CN`，英文 `en_US`）：

| 数值 | 中文 | 英文 |
|---|---|---|
| 647,000 | 64.7万 | 647K |
| 1,200,000 | 120万 | 1.2M |
| 3,400,000,000 | 34亿 | 3.4B |

加 `precision(.fractionLength(0...1))` 是因为中文按「万」进位，
不加精度 `647000` 会显示成 `65万`。

## 二、DeepSeek Harness 集成

### 命令名

注册名为 `dsh`（与可执行文件一致），不是 `deepseek-harness`：

```python
INSTALL_URLS = { ..., "dsh": "https://www.deepseek.com/" }
```

Swift 端 `Agent.commandName` 返回 `"dsh"`（枚举 case 名是 `deepseekHarness`，
两者不同所以单独声明）。

### 写配置逻辑

```python
def _deepseek_harness(path, server, environment, arguments):
    for profile in _dsh_profiles(environment):
        _write_dsh_provider(profile, server, environment)
    environment["SPLASH_API_KEY"] = server.api_key
    return [path, "--profile", DSH_WEB_PROFILE, *arguments]
```

- **web profile 始终写**，不存在就创建（`dsh` 首次启动本来也会建，
  先建好可省一次运行）
- **desktop profile 有就写，没有就跳过**，不报错
- **启动始终 `dsh --profile web`**

为什么启动用 web：DSH 源码里硬编码拒绝命令行加载 desktop profile：

```js
function rejectElectronProfile(program, profile) {
    if (profile.toLowerCase() === "desktop")
        program.error("error: profile \"desktop\" is managed exclusively by the Electron application");
}
```

desktop profile 仍会写入配置，供桌面版自己读取。

### 写入方式

按文本拼接而非 YAML 往返序列化，保留用户的注释和条目。
用首尾标记定位自己那一段，重复运行幂等：

```
# Splash provider, written by `splash dsh`.
...
# End Splash provider.
```

生成的配置：

```yaml
- id: llm-pi-ai
  name: "@deepseek-ai/dsh-llm-pi-ai"
  config:
    providers:
      splash:
        displayName: Splash
        api: openai-responses
        baseURL: "http://127.0.0.1:8000/v1"
        apiKeyEnv: SPLASH_API_KEY
        models:
          - id: "<模型 ID>"
            contextWindow: <上下文长度>
            maxTokens: 32768
            input: [text, image]
```

模型 ID、上下文长度、输入模态都从 `/v1/models` 实时读取，不写死。
API key 只写变量名 `SPLASH_API_KEY`，值走环境变量，不进配置文件也不进命令行。

## 三、构建

```bash
git clone -b apple7-m1-1.9.1 https://github.com/paperniuk/splash && cd splash
git apply /path/to/translation.patch

# 沙箱环境下 SwiftTerm 的 Metal 着色器编译不过，改一行：
sed -i '' 's/\.process("Apple\/Metal\/Shaders\.metal")/.copy("Apple\/Metal\/Shaders.metal")/' \
  .build/checkouts/SwiftTerm/Package.swift

cd app && swift build -c release --arch arm64 --product Splash --disable-sandbox
```

打包时替换这些文件（**Python 运行时必须一起换**，否则新命令不生效）：

```
Contents/MacOS/Splash                                    ← Swift 可执行文件
Contents/Resources/Splash_Splash.bundle/.../Transcript/   ← transcript 网页
Contents/Resources/splash/install/clients.py              ← Python
Contents/Resources/splash/install/launcher.py
Contents/Resources/splash/server/chat.html
```

替换后清掉 `install/__pycache__` 再签名：

```bash
codesign --force --sign - --timestamp=none Splash.app
codesign --verify --deep --strict Splash.app
```

## 四、1.9.1 适配说明

相比 1.8.2（ddce98d8），上游 1.9.1（4d7c15be）有 609 个文件变更。适配要点：

- **LaunchOptions.swift**：保留新增的 `ConcurrencyNote`/`LanesCostNote`/`shortTitle` 逻辑 + 翻译
- **Preferences.swift**：保留新增的 `--expert-file-cache`/`--ple-file-cache`/`--sparse-kv-memory` 选项 + 翻译
- **ServerView.swift**：恢复冲突解决时丢失的 `findingModels` 计算属性
- **L10n.swift**：新增 `"File cache"` → `"文件缓存"` 等 2 条翻译
- **CI workflow**：无需修改，动态查找最新 `apple7-m1-X.Y.Z` 分支

## 五、验证过的行为

- 补丁可对干净的 `apple7-m1-1.9.1` 检出干净应用
- `splash dsh --port 8000` 解析正常
- 六种 profile 布局下写配置行为正确（全新机器 / 只有 desktop / 多个桌面 profile / 显式指定）
- 重复运行幂等，用户注释和条目保留
- 中英两种语言下数字单位正确
- 签名通过，app 正常启动

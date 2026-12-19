# Splash 简体中文版（基于 apple7-m1-1.8.2 分支）

## 修改内容

### 1. 界面翻译
- 新增 `L10n.swift`：中文词典（约 620 条）与 `L()`、`LTitle()` 翻译函数
- 所有 SwiftUI 界面源码中的英文文案改为 `L(...)` 或 `LTitle(...)` 调用
- 聊天页面（WKWebView）：`Transcript/{transcript.html,transcript.js,markdown.js}` 中的按钮提示文字改为中文
- 浏览器聊天页面：`server/chat.html` 中的文字改为中文

### 2. 语言切换
- 窗口工具栏右侧添加地球图标按钮，点击可切换中文/英文界面
- 菜单栏面板底部也有语言切换选项
- 语言设置保存在 UserDefaults 的 `language` 键，默认简体中文

### 3. 启动选项英文提示
- 中文模式下，启动选项标题显示为「中文 (English)」格式
  - 例如：「上下文长度 (Context length)」「内存上限 (Memory limit)」
- 英文模式下，所有文本为纯英文，无中文
- 下拉框选项也显示「中文 (English)」格式
  - 例如：「自动 (Auto)」「关闭 (Off)」「无 (None)」

### 4. DeepSeek Harness 支持
- 新增 `deepseek-harness` 编程智能体，排在第一位
- `clients.py` 中添加了 `_deepseek_harness` 函数，会：
  - 在 `~/.dsh/profiles/splash/cordis.patch.yml` 写入 Splash provider 配置
  - 使用 `openai-completions` API 连接 Splash 服务器
  - 自动配置模型、上下文窗口、输入模态等
- 更新了 bash/fish/zsh 补全脚本
- 更新了测试文件

### 5. 数字格式化
- `Format.count` 函数使用英文 locale，确保数字显示为 "3.3M" 而不是 "326 万"

## 文件说明

- `L10n.swift`：翻译表和翻译函数
- `chat.html`：浏览器聊天页面（已翻译）
- `translation.patch`：相对上游 `apple7-m1-1.8.2` 分支的完整补丁

## 构建方法（需要 Xcode 27、macOS 26.4+）

```bash
git clone https://github.com/paperniuk/splash && cd splash
git checkout apple7-m1-1.8.2
git apply /path/to/translation.patch

# 注：沙箱环境中 SwiftTerm 的 Metal 着色器无法编译时，可把
# .build/checkouts/SwiftTerm/Package.swift 里的 .process("Apple/Metal/Shaders.metal") 改为 .copy(...)

cd app && swift build -c release --arch arm64 --product Splash
```

然后按 `dev/tools/package_app.py` 的方式组装 Splash.app 并 `codesign --force --sign - Splash.app`。

## 本机改动

- 中文版已替换 `/Users/hauntek/Downloads/mian/Splash.app`
- 已做 ad-hoc 重新签名（`codesign --verify --deep --strict` 通过）

## 注意事项

- 首次从 Finder 打开若提示"无法验证开发者"，在 系统设置 → 隐私与安全性 里点「仍要打开」
- DeepSeek Harness 需要已安装 `dsh` 命令行工具，且 `~/.dsh/profiles/` 目录可写
- 语言切换按钮在窗口工具栏右侧（地球图标），点击可切换中文/英文界面

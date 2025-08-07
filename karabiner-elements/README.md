# Karabiner-Elements Configuration

这是我的 Karabiner-Elements 键盘映射配置文件。

## 功能特性

### 🔤 输入法切换
- **单独按 Shift** → 切换中英文输入法

### 🪟 任务切换
- **Alt + Tab** → macOS 原生任务切换器 (Command + Tab)
- **Alt + Shift + Tab** → 反向切换

### 📝 文本操作

#### 所有应用
- **Ctrl + A** → 全选 (Command + A)

#### 非终端应用
- **Ctrl + C** → 复制 (Command + C)
- **Ctrl + V** → 粘贴 (Command + V)

#### 终端应用 (支持 Warp, iTerm2, Terminal.app, Kitty, Alacritty, WezTerm)
- **Ctrl + C** → 发送 SIGINT (保持原有功能)
- **Ctrl + Shift + C** → 复制 (Command + C)
- **Ctrl + Shift + V** → 粘贴 (Command + V)

## 安装方式

1. 安装 Karabiner-Elements:
   ```bash
   brew install --cask karabiner-elements
   ```

2. 复制配置文件到 Karabiner 配置目录:
   ```bash
   cp karabiner.json ~/.config/karabiner/
   ```

3. 重启 Karabiner-Elements 或打开应用程序界面使配置生效

## 支持的终端应用

- Terminal.app (macOS 默认终端)
- iTerm2
- Warp
- WezTerm
- Kitty
- Alacritty
- MacVim
- Visual Studio Code

## 配置原理

- 使用 `frontmost_application_unless` 条件排除终端应用
- 使用 `frontmost_application_if` 条件仅在终端应用中生效
- 使用 `to_if_alone` 实现单独按 Shift 切换输入法的功能

## 更新日期

最后更新: 2025-08-07

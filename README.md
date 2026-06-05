# Mac 中/英键（Caps Lock）无法切换回中文输入法问题排查与修复

## 问题现象

在 macOS 中开启：

> 系统设置 → 键盘 → 输入法 → 使用“中/英”键切换“ABC”输入法

后出现异常：

- 中文输入法 → 按中/英键 → ABC（正常）
- ABC → 再按中/英键 → 无法切换回中文输入法
- `Ctrl + Space` 仍然可以正常切换输入法
- 关闭该选项后，Caps Lock 大小写功能正常
- 键盘硬件没有故障

本人遇到该问题时：

- 最初系统版本：macOS 26.5
- 升级至 macOS 26.6 后问题依旧
- 曾安装过第三方输入法（豆包输入法）
- 卸载第三方输入法后问题仍然存在

---

# 排查过程

## 1. 判断是否为键盘硬件故障

测试方法：

关闭：

> 使用“中/英”键切换“ABC”输入法

然后测试 Caps Lock：

- 大小写是否正常切换
- 指示灯是否正常亮灭

结果：

如果大小写切换完全正常，则基本可以排除：

- 键盘损坏
- Caps Lock 按键故障
- 键盘线路故障

---

## 2. 判断是否为输入法本身故障

测试：

使用：

```text
Ctrl + Space
```

切换输入法。

结果：

如果可以正常切换：

```text
ABC ↔ 中文输入法
```

说明：

- 中文输入法正常
- 输入法框架正常

问题只发生在“中/英键切换逻辑”中。

---

## 3. 查看系统记录的输入法状态

终端执行：

```bash
defaults read com.apple.HIToolbox AppleEnabledInputSources
```

以及：

```bash
defaults read com.apple.HIToolbox AppleSelectedInputSources
```

我的异常结果类似：

```text
SCIM.ITABC
```

而不是正常的：

```text
ABC
简体拼音
```

说明：

系统记录的输入法状态已经异常。

---

# 根本原因

问题最终定位到：

```text
com.apple.HIToolbox.plist
```

配置损坏。

这是 macOS 保存输入法相关状态的配置文件。

它负责记录：

- 当前输入法
- 上一个输入法
- 输入法切换历史
- 中/英键切换规则
- Caps Lock 关联状态
- 输入法启用顺序

配置损坏后可能出现：

```text
中文 → ABC     √
ABC → 中文     ×
```

系统已经不知道应该切换回哪个输入法。

因此看起来就像：

```text
中/英键失效
```

实际上是输入法状态记录错误。

---

# 修复方法

## 方法一（推荐）

删除 HIToolbox 配置文件。

### 1. 打开终端

执行：

```bash
rm ~/Library/Preferences/com.apple.HIToolbox.plist
```

### 2. 刷新配置缓存

执行：

```bash
killall cfprefsd
```

### 3. 重启 Mac

重启后系统会自动重新生成配置。

---

## 方法二（更安全）

先备份再删除：

```bash
cp ~/Library/Preferences/com.apple.HIToolbox.plist \
~/Desktop/HIToolbox_backup.plist
```

然后执行：

```bash
rm ~/Library/Preferences/com.apple.HIToolbox.plist
killall cfprefsd
```

最后重启。

---

# 重启后的操作

重新添加输入法：

- ABC
- 简体拼音

然后开启：

> 使用“中/英”键切换“ABC”输入法

测试：

```text
中文 → ABC → 中文
```

如果恢复正常，则问题已经解决。

---

# 如果担心是第三方输入法导致

不一定。

第三方输入法可能：

- 触发该问题
- 暴露已有问题

但不一定是根本原因。

因为：

- 卸载第三方输入法后问题依旧存在
- 删除 HIToolbox 配置后立即恢复

说明真正出问题的是：

```text
HIToolbox 输入法配置数据库
```

而不是输入法程序本身。

---

# 如何进一步确认

创建一个新的 macOS 用户。

只添加：

- ABC
- 简体拼音

测试中/英键。

结果：

- 新用户正常 → 当前账户配置损坏
- 新用户异常 → 可能是系统 Bug

---

# 最终结论

本案例中：

✅ 不是键盘硬件问题

✅ 不是 Caps Lock 损坏

✅ 不是中文输入法损坏

✅ 不是 ABC 输入法损坏

✅ 不一定是第三方输入法导致

真正原因是：

```text
com.apple.HIToolbox.plist
输入法配置异常
```

通过删除该配置文件并重建输入法状态后，问题完全解决。

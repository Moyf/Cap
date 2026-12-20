# Moy 的 Cap 分支

`origin` 指向 Moyf/Cap，`upstream` 指向 CapSoftware/Cap。
`main` 只快进同步上游。每项功能从干净的 `main` 创建独立分支，
用 `git merge --no-ff <功能分支>` 合入 `moy`。维护文档只在 `moy` 单独提交。

## 在文件夹中显示导出文件

桌面编辑器完成单文件导出后，可直接在文件管理器中定位文件。
多轨导出保留原有的打开文件夹操作。

- 功能分支为 `feat/reveal-export`，功能提交为 `69d21020f`。
- 合入 `moy` 的提交为 `dd2dca48f`。
- 上游 PR 为 [CapSoftware/Cap#6083](https://github.com/CapSoftware/Cap/pull/6083)。
- 修复提交 `868dfac21` 通过 `12bdff5b3` 合入 `moy`。文件不可用时，定位错误随界面语言更新。
  文件恢复后重试成功，只清除定位错误，保留剪贴板等其他错误。

## Ctrl 拖动复制缩放片段

Windows 上按住 Ctrl 拖动缩放片段本体，松开后选中新副本。
副本保留原时长和缩放参数，遵循时间线边界和吸附规则。
按 Esc 取消或落点与已有缩放片段重叠时，不会生成副本。

- 功能分支为 `feat/ctrl-drag-zoom`，功能提交为 `df6afc658`。
- 合入 `moy` 的提交为 `025a39876`。
- 尚未提交 PR。

## C 键定位播放头

鼠标停在时间尺或轨道内容区时，按 C 暂停播放并定位到鼠标所在时间。
按住 C 左右移动即可连续预览，也可以按住左键拖动。松开 C、移出区域或窗口失焦后停止跟随。
分割片段可用 Ctrl+K 或 Ctrl+B（macOS 用 ⌘），S 仍切换剪刀工具。

- 功能分支为 `feat/timeline-c-scrub`，功能提交为 `aabb2e32a`。
- 合入 `moy` 的提交为 `38474d8e3`。
- 尚未提交 PR。

## 范围吸附

时间线右键菜单中的「范围吸附」默认关闭，切换后会记住设置。
开启后，R 拖选、Ctrl 拖动时间尺和 I/O 标记的范围端点可吸附到时间线首尾、
视频片段边界和可见缩放轨道的片段边界。

- 功能分支为 `feat/range-snapping`，功能提交为 `3193a607f`。
- 合入 `moy` 的提交为 `0d59fad6d`。
- 尚未提交 PR。

## 同步上游

工作区干净时依次执行以下命令。若无法快进，先检查分叉原因。

```sh
git fetch upstream main
git switch main
git merge --ff-only upstream/main
git switch moy
git merge main
```

同步后检查功能是否已被上游采纳，验证导出行为并更新记录。
如需提 PR，从独立功能分支向 CapSoftware/Cap 的 `main` 发起。

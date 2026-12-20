# Moy 的 Cap 分支

`origin` 指向 Moyf/Cap，`upstream` 指向 CapSoftware/Cap。
`main` 只快进同步上游。每项功能从干净的 `main` 创建独立分支，
用 `git merge --no-ff <功能分支>` 合入 `moy`。维护文档只在 `moy` 单独提交。

## 在文件夹中显示导出文件

桌面编辑器完成单文件导出后，可直接在文件管理器中定位文件。
多轨导出保留原有的打开文件夹操作。

- 功能分支为 `feat/reveal-export`，功能提交为 `69d21020f`。
- 合入 `moy` 的提交为 `dd2dca48f`。
- 尚未提交 PR。上游 `e288c0029` 尚未采纳此功能。

## Ctrl 拖动复制缩放片段

Windows 上按住 Ctrl 拖动缩放片段本体，松开后选中新副本。
副本保留原时长和缩放参数，遵循时间线边界和吸附规则。
按 Esc 取消或落点与已有缩放片段重叠时，不会生成副本。

- 功能分支为 `feat/ctrl-drag-zoom`，功能提交为 `df6afc658`。
- 合入 `moy` 的提交为 `025a39876`。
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

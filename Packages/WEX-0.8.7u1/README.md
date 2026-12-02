# WhateverXe 0.8.7(u1)（qqaoshi888 构建）

来源：https://github.com/qqaoshi888/WhateverXe/releases/tag/0.8.7(u1)（2026-12-02）

## 内容

- 基于 **WhateverXe 0.8.7**
- 含三个 TGL 开关：
  - `-wex-edp-fix-training`（冷启动点亮）
  - `-wex-edp-optional-rate`（可选链路速率）
  - `-wex-edp-wake-cycle`（熄屏唤醒重放）
- 另含 WebGL 回归修复（对应上游 #276）

## 校验

| 项目 | 值 |
|---|---|
| kext 版本 | 0.8.7 |
| kext sha256（前缀） | `b8af7f22dab8c1d1…` |
| zip 文件 | `qqaoshi888-WhateverXe-0.8.7u1.kext.zip`（624 KB） |

## 配套

必须与 **WhateverXe Graphics 0.4.6** 搭配（见 `updates/0.8.7/Graphics-0.4.6.pkg`）。

## 注意

- 上游 **#279** 报告：0.8.7 + Graphics 0.4.6 在 Alder Lake-U 上出现熄屏唤醒黑屏
  → 本机构（TGL-H35 9A49）**未验证**，测试前请备份 EFI
- 亮度最低黑屏问题**未修**（本构建不含我们的地板补丁）

## 建议 boot-args

```
keepsyms=1 -vi2c-force-polling alcid=38 alcverbs=1 -allow3d
-disablegfxfirmware -wex-edp-fix-training -wex-edp-wake-cycle
-v debug=0x100
```

# Colorful GTX750Ti UEFI GOP BIOS

为七彩虹网驰 GTX750Ti 2GD5（GM107）添加 UEFI GOP 支持的 VBIOS 文件。

通过 GOPupd 插入 GOP 0x10036，并已在关闭 CSM、启用 Secure Boot 的环境下完成验证。

---

## 测试环境

显卡信息：

- 型号：Colorful 网驰 GTX750Ti 2GD5
- GPU：GM107-A2
- 显存：Hynix GDDR5 2GB
- Device ID：10DE-1380
- Subsystem ID：7377-0000
- 原始 BIOS：82.07.25.00.3E

主板环境：

- UEFI Only
- CSM Disabled
- Secure Boot Enabled

---

## 仓库文件说明

### GM107_original.rom

GPU-Z 导出的原始 BIOS。

特点：

- Legacy VBIOS
- 无 GOP
- GPU-Z 中 UEFI 未勾选

---

### GM107_updGOP.rom

使用 GOPupd 插入 GOP 后生成。

GOP 版本：

```text
0x10036
```

验证结果：

- UEFI GOP 支持
- 关闭 CSM 正常启动
- UEFI Only 正常启动
- Secure Boot 正常工作
- 开机阶段可正常显示

---

## 操作流程

### 1. 备份原始 BIOS

```cmd
nvflash64 --save backup.rom
```

### 2. 插入 GOP

将：

```text
GM107.rom
```

拖拽到：

```text
GOPupd.bat
```

根据提示选择：

```text
5 = GM1xx
```

生成：

```text
GM107_updGOP.rom
```

---

### 3. 刷写 BIOS

关闭写保护：

```cmd
nvflash64 --protectoff
```

刷入 BIOS：

```cmd
nvflash64 -6 GM107_updGOP.rom
```

完成后重启。

---

## 已知问题

### NVFlash 可能导致显示器黑屏

部分 GTX750Ti 在执行：

```cmd
nvflash64 --compare xxx.rom
```

或：

```cmd
nvflash64 -6 xxx.rom
```

时会导致显示器暂时黑屏。

建议：

- 提前安装 ToDesk、RustDesk 等远程控制软件
- 或使用核显输出画面
- 或准备第二台设备进行远程观察

---

### BIOS 文件体积变化

本仓库中：

```text
GM107_original.rom   ≈ 97KB
GM107_updGOP.rom     ≈ 165KB
```

属于正常现象。

新增 GOP 后 BIOS 文件体积增加并不代表刷写失败。

---

## 相关文章

详细教程：

https://blog.csdn.net/zztttww/article/details/161624262

文章内容包括：

- GOPupd 使用方法
- GTX750Ti GOP 插入过程
- NVFlash 5.590 刷写
- UEFI 启动验证
- Secure Boot 测试
- 实际踩坑记录

---

## 下载工具

GOPupd：

https://github.com/YTEC-info/GOP_Updater

NVFlash 5.590（Board ID Mismatch Disabled）：

https://www.techpowerup.com/download/nvidia-nvflash-with-board-id-mismatch-disabled/

---

## 风险提示

本仓库中的 BIOS 仅在以下型号上验证通过：

```text
Colorful 网驰 GTX750Ti 2GD5
GM107-A2
Hynix GDDR5 2GB
Subsystem ID：7377-0000
```

不同品牌、不同 PCB 版本、不同显存颗粒可能存在差异。

刷写前请务必备份原始 BIOS。

因刷写 BIOS 导致的任何问题，请自行承担风险。

---

## License

仅用于技术研究与学习交流。

请勿用于商业用途。

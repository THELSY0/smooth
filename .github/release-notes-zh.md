Smooth 0.5.0 简体中文版（个人 fork）

这是 [THELSY0/smooth](https://github.com/THELSY0/smooth) 基于 [fursonek/smooth](https://github.com/fursonek/smooth) `v0.5.0` 制作的简体中文版本，新增了完整的简体中文界面、中文日期与星期、中文量词，以及“设置 → 常规 → 语言 → 简体中文”选项。

## 下载

- `smooth.exe`：Windows 11 x64 单文件程序
- `smooth.exe.sha256`：可执行文件的 SHA-256 校验值

## 验证构建来源

发布包中的 `smooth.exe` 由 GitHub Actions 从本仓库对应标签的源码构建，并使用 GitHub/Sigstore 生成了 SLSA 构建来源证明。安装 GitHub CLI 后可运行：

```powershell
gh attestation verify smooth.exe --repo THELSY0/smooth
```

这是一份**构建来源证明，不是 Windows Authenticode 发布者签名**。它证明文件来自本仓库的 GitHub Actions 工作流及对应源码，但 Windows 仍可能显示“未知发布者”，SmartScreen 提示也未必会消失。

## 使用

建议先以试用模式启动，不替换现有任务栏：

```powershell
.\smooth.exe --try
```

若界面没有自动显示中文，请先退出旧的 Smooth 进程，再在新版中打开“设置 → 常规 → 语言 → 简体中文”。

## 说明

- 仅支持 Windows 11 x64。
- 这是独立的社区 fork，不是上游作者的官方发布，也不是 Microsoft 的产品。
- 界面文案、日期和复数形式已汉化；搜索快捷指令（如 `timer 10`、`yt`、`gh`）及自然语言解析仍保留英文输入。

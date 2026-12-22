# 漫游浙师 · 校园精修模型

[下载 campus_refined.blend](https://github.com/Qgnay-opus/zjnu-campus-blender/raw/refs/heads/main/campus_refined.blend)（约 1.37 GB），用 **Blender 5.2.5 LTS** 打开。文件内已打包参考底图及场景贴图，共 157 张。

在 Blender 顶栏的场景列表中选择 `Scene` 浏览全校，或切换到 `实拍内景 · 局部复原` 查看室内细节。在实体视图右上角展开着色选项，将「颜色」设为「纹理」即可查看贴图。

## 用 Git 获取工程

模型由 Git LFS 管理。安装 Git LFS 并登录有仓库权限的 GitHub 账号后，运行以下命令。

```sh
git lfs install
git clone https://github.com/Qgnay-opus/zjnu-campus-blender.git
cd zjnu-campus-blender
git lfs pull
```

如果本地的 `.blend` 只有几百字节，请在仓库目录运行 `git lfs pull` 获取完整文件。

## 文件核对

本版基于 2026 年 12 月 21 日的精修主工程，保留 2 个场景、14,698 个对象、4,690 个网格和 463 个材质。工程使用米作为单位，南大门为坐标原点，X 轴向东，Y 轴向北。

完整文件为 1,365,428,664 字节。在 PowerShell 中运行 `Get-FileHash .\campus_refined.blend -Algorithm SHA256`，结果应与 [SHA256SUMS](SHA256SUMS) 一致。

# 漫游浙师 · 浙江师范大学校园模型

**[进入校园漫游](https://qgnay-opus.github.io/zjnu-campus-blender/walk/)**　·　**[在线浏览校园图册](https://qgnay-opus.github.io/zjnu-campus-blender/)**　·　[逐楼对照](https://qgnay-opus.github.io/zjnu-campus-blender/tour/)　·　[校道与街口](https://qgnay-opus.github.io/zjnu-campus-blender/streets/)

**[下载 Blender 工程（1.63 GB）](https://github.com/Qgnay-opus/zjnu-campus-blender/raw/refs/heads/main/campus_refined.blend)**　·　**[下载单文件图册（14.8 MB）](https://github.com/Qgnay-opus/zjnu-campus-blender/raw/refs/heads/main/index.html)**　·　[看 18 张精选图](images/)　·　[浏览对照页](#浏览对照页)

[![从南门上空望向中轴、孔子像广场和图文信息中心](images/axis.jpg)](https://qgnay-opus.github.io/zjnu-campus-blender/)

从南门进入金华校区，沿广场向北走到图文信息中心。进馆先过闸，右前方的主楼梯通往二楼回廊，再往西可以上三楼。

2026 年 12 月 28 日版接通了多栋建筑的入口、楼梯与走廊，调整了图文信息中心的门厅。校道补齐了断口，重新衔接了一些转角、坡面和沿街铺装。图中展示的是模型渲染效果，资料不足的室内布局和尺寸含有估计。

## 在线漫游

[从南大门出发](https://qgnay-opus.github.io/zjnu-campus-blender/walk/)，也可以直接到[图文信息中心](https://qgnay-opus.github.io/zjnu-campus-blender/walk/#library)、[正阳湖畔](https://qgnay-opus.github.io/zjnu-campus-blender/walk/#lake)或[北商业街](https://qgnay-opus.github.io/zjnu-campus-blender/walk/#market)。用支持 WebGL 2 的浏览器打开，附近的校园模型会随移动自动载入，无需安装 Blender。

- 电脑用 **WASD** 行走，拖动画面环视，按 **Shift** 加速。按 **M** 选地点，按 **H** 回南门。
- 按 **F** 切换飞行，空格上升，**Q** 下降。手机用左侧摇杆移动，在画面上滑动转向，点左上角地点名切换位置。
- 漫游版沿用 12 月 28 日的校园模型，简化了远景、树叶、玻璃和光照。可进入已打通的室内区域。

## 校园图册

[打开在线图册](https://qgnay-opus.github.io/zjnu-campus-blender/)，用左右方向键或在手机上滑动翻页。点击图片右下角可以放大、保存原图。

离线浏览时，将 [index.html](index.html) 保存到本地，用浏览器打开。18 张精选图和 8 组同机位对照都嵌在文件里。

如果浏览器直接显示 HTML 源码，请在上方的「下载单文件图册」链接上右键选择「链接另存为」，保留 `.html` 后缀。

| 校园全景 | 南大门 | 孔子像广场 |
|:---:|:---:|:---:|
| [![校园全景](images/campus.jpg)](images/campus.jpg) | [![南大门](images/gate.jpg)](images/gate.jpg) | [![孔子像广场](images/plaza.jpg)](images/plaza.jpg) |
| **入馆闸道** | **主楼梯与浮雕** | **二楼回望入口** |
| [![图文门厅](images/entry.jpg)](images/entry.jpg) | [![图文楼梯](images/stairs.jpg)](images/stairs.jpg) | [![图文回廊](images/balcony.jpg)](images/balcony.jpg) |
| **精益书房** | **科技馆** | **北商业街** |
| [![精益书房](images/reading.jpg)](images/reading.jpg) | [![科技馆](images/science.jpg)](images/science.jpg) | [![北商业街](images/street.jpg)](images/street.jpg) |

## 浏览对照页

在线打开 [从入口到楼内](https://qgnay-opus.github.io/zjnu-campus-blender/tour/) 或 [校道与街口](https://qgnay-opus.github.io/zjnu-campus-blender/streets/)，无需下载工程。

如需离线浏览，[下载仓库 ZIP](https://github.com/Qgnay-opus/zjnu-campus-blender/archive/refs/heads/main.zip) 并解压，保留目录结构，双击以下文件。

| 本地入口 | 可以查看的内容 |
| --- | --- |
| [tour/index.html](tour/index.html) | **从入口到楼内**。可按楼名或区域查找，查看通行路线、楼层剖面与参考依据。144 个条目中有 142 个附图，另 2 个是规划占位。共 3,390 个精修后视角，其中 1,912 个配有精修前视角。 |
| [streets/index.html](streets/index.html) | **校道与街口**。拖动分隔线对照 20 个机位，查看路口、补铺、标线和坡度变化。 |

两页分别记录楼内通行和街道路面的精修阶段。逐楼预览使用 WebP，部分机位为看清楼内结构而隐藏了邻楼或植被。通行演示仅描述模型，实际通行以现场为准。浏览图像和路线无需联网，打开外部参考资料需要联网。

## 在 Blender 中打开

使用 **Blender 5.2.5 LTS** 打开 [campus_refined.blend](https://github.com/Qgnay-opus/zjnu-campus-blender/raw/refs/heads/main/campus_refined.blend)。两个场景共包含 24,371 个对象、5,135 个网格和 472 个材质。参考底图和贴图共 160 张，已内嵌到工程。

- 在顶栏的场景列表中选择 `Scene` 浏览全校，切换到 `实拍内景 · 局部复原` 查看局部室内细节。
- 在实体视图右上角展开着色选项，将「颜色」设为「纹理」即可查看贴图。
- 工程单位为米，以南大门为坐标原点，X 轴向东，Y 轴向北。

### 用 Git 获取工程

模型由 Git LFS 管理。若 ZIP 中的 `.blend` 只有几百字节，请使用页首的模型下载链接，或安装 Git LFS 后运行以下命令。

```sh
git lfs install
git clone https://github.com/Qgnay-opus/zjnu-campus-blender.git
cd zjnu-campus-blender
git lfs pull
```

完整的发布文件为 1,625,870,174 字节。可以在 PowerShell 中运行 `Get-FileHash .\campus_refined.blend -Algorithm SHA256`，对照 [SHA256SUMS](SHA256SUMS) 校验。街道检查数据记录的是打包前的工程校验值。

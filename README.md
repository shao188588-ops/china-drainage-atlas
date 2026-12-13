# 中国水系地理图谱 · China Drainage Atlas

[打开网页版](https://shao188588-ops.github.io/china-drainage-atlas/)

用于浏览河网、整理采样点和制作区域研究图。网页程序与水文数据分开提供。

## 打开地图

1. 使用近期版本的 Edge、Chrome、Firefox 或 Safari 打开上方链接。
2. 选择已有的 Web 1.0 原版离线包 CDA_Web_1.0.zip，也可选择包内的探索版 HTML 或原工程的基础版 HTML。为确保兼容性，页面只接受校验通过的原版文件。
3. 进入地图后可浏览水系，手动或批量导入标点，并导出 PNG 或 SVG。探索版包含 89 个命名水系，基础版包含 65 个。

文件由浏览器在本地读取。网页与离线版的标点分开保存，请用 CSV 在两者间迁移并备份。刷新页面后需重新选择数据文件。主动请求卫星细图时，所选范围会发送到 NASA GIBS。

## 来源和使用范围

本仓库只发布网页代码，代码按 MIT 许可提供。水文模型、底图、影像和第三方数据保留各自的许可及署名要求，未包含在本仓库中。详见离线包的数据说明与网页内的来源面板。

- [HydroSHEDS / HydroRIVERS](https://www.hydrosheds.org/products/hydrorivers) 和 [HydroBASINS](https://www.hydrosheds.org/products/hydrobasins)
- [Natural Earth](https://www.naturalearthdata.com/) 与 [NASA GIBS](https://www.earthdata.nasa.gov/eosdis/science-system-description/eosdis-components/gibs)

模型河道和汇水范围供研究参考，不能代替实测水文资料。公开使用图件前请核对来源、署名和适用的地图要求。

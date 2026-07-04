# 混合索引模拟文件系统

基于 HTML、CSS 和 JavaScript 实现的教学型文件系统模拟器，可直接在浏览器中离线运行。

## 运行方式

双击 `index.html`，使用 Chrome 或 Microsoft Edge 打开即可。

## 源文件说明

- `index.html`：程序源代码与界面；
- `demo_inodefs_image.json`：可选的演示镜像，可通过页面“导入镜像”功能载入；
- `.gitignore`：Git 忽略规则。

项目模拟 inode、目录项、位图、6 个直接索引指针和 1 个一级间接索引指针，不会读写真实硬盘。

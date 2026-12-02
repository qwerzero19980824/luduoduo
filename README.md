# 多多的小日子

在客厅陪多多逛逛、玩逗猫棒，或者进入「摸摸多多」近景。可以用鼠标或手指从头顺到背，轻碰尾巴也会有局部反馈。呼噜声初始关闭，可以在近景开启。夜灯和沉浸按钮控制近景的光线与大小。

## 在 MacBook 上运行

在终端执行以下命令。需要 Git、Python 3，以及支持 WebGL 的 Safari 或 Chrome。

```sh
git clone https://github.com/qwerzero19980824/luduoduo.git
cd luduoduo
python3 -m http.server 8091 --bind 127.0.0.1
```

打开 [互动客厅](http://127.0.0.1:8091/) 或 [摸摸多多](http://127.0.0.1:8091/luduoduo/pet.html)。已有克隆时，可在项目目录运行 `git pull` 获取更新。按 Control-C 可关闭本地服务。

网页使用原生 JavaScript 和 WebGL。Node.js 只用于可选测试，可运行 `node --test luduoduo/tests/*.test.mjs`。浏览器素材库保存在当前设备和站点地址下，在 MacBook 上可重新导入自己的录音。

参考了 [猫撫でシミュレーター](https://pet-the-cat.pages.dev/) 的分区抚摸和呼噜反馈。多多使用自己的猫咪图像、界面和渲染代码。GitHub 版本使用已整理的运行素材，旧图集的独立伸爪和理毛动作在此版本隐藏。近景反馈为二维局部形变，呼噜由 Web Audio 合成。见[素材与声音来源](luduoduo/library/README.md)。

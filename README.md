# Merry Christmas · 金色 3D 圣诞树

[打开圣诞树](https://heyuqiao7777.github.io/christmas-tree-v17.6/)

下载 `index.html` 后也可以用现代浏览器打开。页面内置 Three.js r160、后期处理效果和默认标题图形。建议使用支持 WebGL 的浏览器。

## 操作

- 拖动空白区域旋转，手机上用两指缩放。拖动标题可以改变它的位置。
- 点「加照片」选择本地图片。点「抓照片」放大，再点切换下一张。点「聚合」回到树形。
- 在「设置」里修改祝福、装饰、雪花和背景音乐，或管理本地照片。
- 桌面快捷键为 `Space` 聚合、`Z` 散开、`X` 抓照片、`H` 切换设置、方向键旋转。
- 通过 HTTPS 打开页面，点「手势」并在浏览器里允许摄像头。摊开手掌散开，握拳聚合，拇指和食指捏合抓取照片。点击「关闭」可停止摄像头。

## 数据与依赖

照片、音乐和文案保存在当前浏览器。换设备或发送网站链接不会带上个人内容。浏览器禁用存储时，修改可能只在当前页面生效。手势功能需要联网从 jsDelivr 加载 MediaPipe Tasks Vision 0.10.3，并从 Google 存储加载手部识别模型。摄像头画面在设备端处理。

## 来源

- 改编自 [Hwescon/christmas-tree-v17.6](https://github.com/Hwescon/christmas-tree-v17.6/tree/e9968a1248abb85768b45b501aed0e4c393501e7) 的 Grand Luxury Tree v17.6.5，保留了原版金色装饰、雪景与交互。本版内嵌渲染组件，调整了移动端操作、照片切换和摄像头启停。
- [Three.js r160](https://github.com/mrdoob/three.js/tree/r160) 采用 MIT 许可，许可文本包含在页面内。
- 标题轮廓由 [Great Vibes](https://github.com/google/fonts/tree/main/ofl/greatvibes) 生成。手势识别使用 [MediaPipe](https://github.com/google-ai-edge/mediapipe)。

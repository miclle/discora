# Discora CD 播放器 · 成品与制作记录

一块 ESP32-S3、一台拆机吸入式光驱和两只扬声器，装进了这台可以提着走的 CD 播放器。光盘从提手后方的顶槽放入，正面的四个按键用于选曲、播放／暂停和退碟，右侧旋钮调节音量。

**观看成品演示（约 1 分钟）** · [原视频](25-finished-player-button-controls-and-walkaround.mp4)

https://github.com/user-attachments/assets/7d33dc00-362d-40a4-b414-df5224e1eaad

有声演示可点击播放器的音量按钮开启声音。

[项目介绍](../README.md)

<p align="center">
  <img src="26-finished-player-front-right-view-from-above.jpg" alt="从右前方俯看 Discora，橙色面板上的四键、OLED 和音量旋钮，以及黑色右侧板的导音口" width="400">
</p>

| 控制面板 | 顶部进碟口 |
| --- | --- |
| ![四键和音量旋钮之间的 OLED 显示曲目 01、播放状态和进度](20-finished-player-four-buttons-and-oled-playback-display.jpg) | ![从侧上方看，光盘半露在提手后方的进碟口](24-finished-player-disc-partway-in-top-slot.jpg) |

从左右两侧可以看到橙色前壳与黑色后壳的接缝，以及两侧下方的导音口。转到背面，能看到横向的进碟槽紧挨着提手。

| 左前视图 | 右前视图 | 背面与进碟槽 |
| --- | --- | --- |
| ![从左前方看黑色侧壁下方的导音口](22-finished-player-front-left-view.jpg) | ![从右前方看橙色前壳与黑色侧壁的接缝](21-finished-player-front-right-view.jpg) | ![黑色后壳顶面的进碟槽位于橙色提手后方](23-finished-player-rear-view-and-top-disc-slot.jpg) |

## 台架搭建

先在工作台上接通播放链路。ESP32-S3 通过 USB 桥接器读取光驱中的音乐 CD，把音频经 I²S 送到 DAC，再由功放驱动扬声器。左图能顺着线缆找到光驱、按键和功放，右图记录了主控移到洞洞板上后，OLED 显示第一轨正在播放的状态。

| 台架接线全景 | 洞洞板与 OLED |
| --- | --- |
| ![光驱、主控、四键、功放和扬声器在工作台上的接线](03-bench-drive-and-speaker-wiring-overview.jpg) | ![洞洞板连着电池与 OLED，屏幕显示 TRACK 01 和 PLAYING](05-bench-perfboard-and-oled-playback-display.jpg) |

| 吸入式光驱与 USB 桥接器 | 四键与功放接线 |
| --- | --- |
| ![USB 桥接器接在薄型光驱的后端](01-bench-slot-loading-drive-and-usb-bridge.jpg) | ![工作台上的四个按键、跳线和蓝色功放板](02-bench-four-button-and-amplifier-wiring.jpg) |

**沿线查看主控、光驱和功放（视频）** · [原视频](04-bench-button-and-audio-module-wiring-demo.mp4)

https://github.com/user-attachments/assets/5a8af6b4-d2f2-463e-84e6-25d13aabb7bd

**OLED 与双扬声器播放演示** · [原视频](06-bench-perfboard-and-dual-speaker-playback-demo.mp4)

https://github.com/user-attachments/assets/40b18472-cec0-438c-9731-ddda4ac70ca3

## 外壳打印

外壳分为橙色前壳（P1）、黑色后壳（P2）和内部扬声器支架（P3）。提手、控制面板开孔和圆形格栅都在前壳上。下面两张照片可以对照提手周围的树状支撑和清理后的格栅孔纹。

| 刚打印好的前壳 | 清理支撑后的前壳 |
| --- | --- |
| ![橙色前壳提手周围保留着树状支撑](11-printing-p1-front-shell-handle-tree-supports.jpg) | ![清理后的前壳，可见圆形格栅、屏幕窗口和按键孔](12-printing-p1-front-grille-after-support-removal.jpg) |

前格栅后方是独立打印的 P3 支架。两个并排的开口分别容纳左右扬声器，四角留有固定孔。

<p align="center">
  <img src="08-printing-p3-dual-speaker-mounts.jpg" alt="黑色 P3 支架上的两个扬声器开口，各有四个固定孔" width="480">
</p>

**打印延时**

**P1 前壳** · [原视频](10-printing-p1-front-shell-timelapse.mp4)

https://github.com/user-attachments/assets/efd6c91c-60c4-4184-897a-3bcc2d6ebef8

**P2 后壳与同盘固定件** · [原视频](09-printing-p2-rear-shell-and-mounting-parts-timelapse.mp4)

https://github.com/user-attachments/assets/2304672e-b871-483c-9726-b7323cd20eaf

**P3 扬声器支架** · [原视频](07-printing-p3-speaker-carrier-timelapse.mp4)

https://github.com/user-attachments/assets/09f108a7-18b1-45ec-a6b5-2611d50c64b5

[外壳 CAD 与打印文件](../hardware/enclosure/README.md)

## 电路与整机装配

洞洞板元件面装有 ESP32-S3 和外围模块，翻面可以看到焊点与跨接线。

| 洞洞板元件面 | 洞洞板焊接面 |
| --- | --- |
| ![ESP32-S3、外围模块和白色接插件在洞洞板上的布局](13-assembly-perfboard-component-side.jpg) | ![洞洞板背面的焊点和彩色跨接线](14-assembly-perfboard-solder-side-wiring.jpg) |

两只扬声器并排固定到支架后，先在壳外接上功放进行播放演示。装入后壳时，光驱靠后壁，扬声器朝向前格栅，电池放在壳底。前壳内侧装有屏幕和按键，通过线束与主控板相连。

**观看扬声器与功放演示** · [原视频](15-assembly-dual-speaker-and-amplifier-bench-demo.mp4)

https://github.com/user-attachments/assets/b3bd7786-1684-418c-b0f9-511599095a14

| 后壳内的光驱、扬声器和电池 | 前面板内侧接线 | 合壳前的主控板与线束 |
| --- | --- | --- |
| ![后壳内，光驱位于双扬声器后方，蓝色电池位于底部](16-assembly-drive-speakers-and-battery-in-rear-shell.jpg) | ![前壳内侧的 OLED、四个按键及连接线](17-assembly-front-panel-display-and-button-wiring.jpg) | ![主控板装在扬声器上方，前后壳之间的线束已接好](18-assembly-controller-board-and-wiring-before-closure.jpg) |

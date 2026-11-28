# 研发路线图

2026-11-28，维护者确认首台 Discora 制作完成，首版以独立播放音乐 CD 收尾。下表按各议题的关闭决定记录已交付范围和证据缺口。复现实验所需的设备、固件和介质见[工程状态](status.md)与[验证手册](validation.md)。

| 里程碑 | 首版结论 | 验证范围与保留事项 |
| --- | --- | --- |
| M0 · 环境与供电 | 已用于首机，专项测量搁置 | 已识别 UJ-898 和桥接器，并在电脑与 ESP32-S3 上取得目录和音频数据。启动、进退碟时的带载电压、电流、温升及双路 5V 防回灌仍缺测量。[#1](https://github.com/miclle/discora/issues/1) |
| M1 · USB Host／BOT | 基础通路已实测，专项测试搁置 | 枚举、BOT 与 MMC 查询已用于首机播放。至少 5 次冷启动、10 次受控重插及传输中拔插的测试矩阵未完成。[#2](https://github.com/miclle/discora/issues/2) |
| M2 · CD-DA 读取 | 已验收（测试盘与现有桥接器） | 13 轨目录与电脑一致，600 秒连续读取的 SHA-256 与电脑参考一致，整盘软件消费的源端与消费端摘要一致。[#3](https://github.com/miclle/discora/issues/3) |
| M3 · I²S 立体声播放 | 已验收（播放功能） | 维护者反复试听确认 CD 经 ESP32-S3、PCM5102 DAC 与 TPA3118D2 播放出声。另有 DAC 端时钟计数与三轮整盘 I²S 提交记录。[#4](https://github.com/miclle/discora/issues/4) |
| M4 · CD-R／CD-RW 刻录 | 研究搁置，写入、擦除和封盘均未实现 | 若重启研究，先确认介质最低写速、桥接器写命令透传和持续写吞吐，再按[刻录安全门槛](validation.md#m4刻录安全门槛)验证。[#5](https://github.com/miclle/discora/issues/5) |
| M5 · 控制界面与硬件集成 | 首台整机装配完成 | 双扬声器、电池、洞洞板和前面板均已装入打印外壳，四键基本操作和中文 OLED 有实机反馈。长按与组合键、异常状态显示、提手承载、带载温升及声学指标仍缺专项结果。[成品与制作记录](../artifact/README.md) · [#6](https://github.com/miclle/discora/issues/6) |

**故障复现。** 首版已停止主动排查。历史记录捕获过一次寻道失败后同一 LBA 重读成功，也保留了 DATA STALL、CSW 超时与根端口断连的失败窗口。若再次停播，可记录盘片、LBA、USB 命令阶段与供电条件，重开对应议题进行对照。[实测记录](records/2026-11-09-usb-stall-diagnostic.md) · [#7](https://github.com/miclle/discora/issues/7)

# 当前工程状态

更新于 2026-11-29。维护者于 11 月 28 日确认首台 Discora CD 播放器制作完成。19 张照片和 7 段视频记录了台架播放、三个主体打印、洞洞板焊接、前面板接线及合壳后的按键操作。可先看[成品演示](../artifact/25-finished-player-button-controls-and-walkaround.mp4)，再对照[制作记录](../artifact/README.md)和[整机收尾说明](https://github.com/miclle/discora/issues/6)。

首版已完成现有光驱与桥接器上的 CD-DA 读取、立体声播放和首机装配。带载供电与受控拔插的专项测试已搁置，项目也暂停了历史故障的主动排查和刻录研究。各项关闭原因见[路线图](roadmap.md)，原始成功与失败窗口见[实验记录](records/README.md)。

`planned` 表示计划，`implemented` 表示源码已实现，`bench-tested` 表示指定条件下有实验或用户反馈，`verified` 表示满足相应完整验收条件。编译、日志计数、用户听感和实物验收分别记录，不互相替代。

## 当前源码与最近部署

- 当前源码版本：**0.12.8-read-speed-probe**，增加默认关闭的读取限速实验；4×／2× 候选分别请求 708／354 kB/s，命令在完整 TOC 校验后、开放播放前执行。协议与失败回退测试、完整主机检查、17 项 bench 工具检查以及默认查询／4×／2× 三配置 ESP-IDF v5.4 构建通过，见[限速记录](records/2026-11-09-read-speed-probe.md)。
- 最近部署版本：**0.12.8-read-speed-probe，2× 实验配置**，9063 主控、UJ-898／HC10、`13fd:0840` Full-Speed 桥接器。两档限速命令均被接受；用户反馈 4× 噪声差别不明显、音乐正常，**2× 噪声明显降低、音乐正常**。实际主轴倍速没有测量，短窗口不代表整盘稳定性。
- 部署配置：GPIO15／16／7 I²S，25% 数字幅度，2 MiB PSRAM 队列、3 秒预填、欠载重缓冲、每次启动一次的寻道恢复；四键 GPIO1／2／42／41、SH1106 0x3c（GPIO10／11）。READ CD CSW 仍为 3 秒，读取批量与供数节奏未改；CD-Text 探测关闭。
- 2× 候选仅写入应用 `0x10000`，写入校验及独立新应用／原前 65536 字节核验通过；启动 ELF SHA-256 `8ec852dda8635ce0eb608990fa8c24bb7006f2eed8234370055c710e26e1b7c8`。0.12.6 原应用与两轮写入前备份均保留，恢复路径见[限速记录](records/2026-11-09-read-speed-probe.md)。
- 本轮默认／4×／2× 各约 100 秒的第 1／7／13 曲及暂停恢复对照均无读取失败、软件欠载或 I²S 写入错误。2× 完成 985 次读取；最后已停止、I²S 关闭，串口释放。该次限速对照在末曲 EOF 前结束。
- 此前 0.12.7 的默认关闭 CD-Text 探测及介质变化保护保留在源码；当前 13 曲盘查询返回空文字包，曲名解码／滚动尚未实现，见[CD-Text 记录](records/2026-11-09-cdtext-probe.md)。0.12.6 的中文 OLED 与进度条已有用户实屏确认。

此前 0.12.5 的四键基本操作已获用户确认；原验证范围及退碟 CSW 未捕获的限制保留在[恢复边界实现及部署记录](records/2026-11-09-usb-offline-recovery.md)。仓库默认构建仍为查询模式；复现上述有声配置须使用[四键控制说明](playback-controls.md)中的 profile，并追加[限速说明](cd-player.md)中的 2× profile，不能把默认引脚 GPIO4／5／6 或旧退盘 GPIO7 接法直接套用。

## 验证结论

| 能力 | 已有证据 | 未完成边界 |
| --- | --- | --- |
| USB 枚举与基础查询 | UJ-898／HC10、13fd:0840 已实测；历史连续 61.2 秒、13 次 TUR 就绪 | 冷启动、受控插拔及异常清理待验；见[查询记录](records/2026-10-31-m1-optical-probe.md) |
| TOC／CD-DA 数据 | 单张 13 轨 TOC 与电脑一致；600 秒／105840000 字节与电脑完整摘要一致；软件时钟整盘 594221040 字节两端摘要一致 | 不推断其它盘或桥接器兼容；见[连续读取](records/2026-10-31-m2-stream.md)、[软件时钟整盘](records/2026-11-01-m3-whole-disc.md) |
| 模拟立体声 | 用户确认 CD → 光驱 → ESP32-S3 → PCM5102 DAC → TPA3118D2 反复播放通过，见 [#4](https://github.com/miclle/discora/issues/4) | 此次反馈未指定限速配置或测试时长。DAC 端时钟计数与短时双声道听感见[音频对照](records/2026-11-07-cybertrack-audio-crosscheck.md) |
| 连续播放 | 2026-11-08 单次恢复候选三轮均完成 13 轨、594221040 字节、31586 次读取；无读取失败、欠载或写入错误，26 次事件溢出均在轨尾 | 三轮均未触发恢复，不证明间歇故障修复；见[整盘跟进](records/2026-11-08-track13-followup.md) |
| 读取限速降噪 | UJ-898／HC10 接受 4×、2×；用户确认 2× 噪声明显降低、音乐正常 | 默认关闭。实际主轴倍速未测，见[限速对照](records/2026-11-09-read-speed-probe.md) |
| PSRAM 欠载重缓冲 | 受控 15 秒供数暂停后自动恢复已实测 | 不等于无缝播放，也不修复 USB 失联；见[缓冲记录](records/2026-11-07-buffered-playback.md) |
| 真实寻道恢复 | 2026-11-09 诊断候选在 DATA STALL／03/02/00 后首次捕获一次重读成功；处理约 16.019 秒，发生一次欠载及重缓冲 | 原始故障根因未确认；0.12.5 新增取消／断连分类分支只有离线覆盖；见[STALL 诊断](records/2026-11-09-usb-stall-diagnostic.md) |
| 四键基本操作 | 0.12.5 播放／暂停／上一曲／下一曲／退碟获用户确认 | 长按、上电按住、组合键、无盘／重插盘及暂停中首尾循环的实体键场景待专项验收；见[验收反馈](records/2026-11-09-usb-offline-recovery.md#四键基本操作验收2026-11-09用户实测反馈) |
| 盘尾复位与循环选曲 | 0.12.3 的 UART 共用核心已验证首尾循环、暂停保持、末轨完整 EOF 后回首曲停止、再次 toggle 从首曲播放；用户确认尾音完整 | UART 证据不替代实体键手势或整盘稳定性；见[盘尾验证](records/2026-11-09-disc-rewind-reconnect.md) |
| OLED | 0.12.6 中文显示及进度条获用户实屏确认；历史无介质与盘尾英文画面也有用户反馈 | 各异常状态、计时精度及长时间有声并行未完整验收；见[中文进度验收](records/2026-11-09-oled-progress.md)、[盘尾验证](records/2026-11-09-disc-rewind-reconnect.md) |
| 首机装配 | P1 前壳、P2 后壳与 P3 扬声器支架均已打印。照片记录了光驱、双扬声器、电池和洞洞板入壳，以及四键、OLED 与旋钮装机。见[合壳前接线](../artifact/18-assembly-controller-board-and-wiring-before-closure.jpg)、[成品面板](../artifact/20-finished-player-four-buttons-and-oled-playback-display.jpg) | 提手承载、反复拆装、振膜动态间隙及箱体声学仍缺专项测量。复现用的 [15 件打印套件](../hardware/enclosure/print/README.md)与 [14 页装配图册](enclosure-drawings.md)已归档 |
| 供电 | [后壳内部照片](../artifact/16-assembly-drive-speakers-and-battery-in-rear-shell.jpg)可见电池位置；双路 5V 设计见[供电决策](decisions/0018-dual-5v-buck.md) | 光驱启动与进退碟时的带载电压、电流、温升、两路隔离与防回灌缺少专项测量，见 [#1](https://github.com/miclle/discora/issues/1) |
| CD-R／CD-RW 刻录 | 首版搁置，未实现 | 须先通过桥接兼容性、最低写速与实测吞吐门槛 |

## 仍然有效的失败证据

- **根端口失联**：2026-11-07 曾在首条读取前及约 23 分 20 秒时断开；后者无在途命令且仍有约 11.82 秒缓冲。不能归因于软件欠载，见[两轮整盘失败](records/2026-11-07-full-disc-usb-disconnect.md)。Mac 的一次快速整盘读取成功不等于 S3 实时播放通过，见[USB 诊断与电脑对照](records/2026-11-07-usb-disconnect-diagnostics.md)。
- **读取／寻道失败**：2026-11-08 在 LBA 233783、244135 返回 03/02/00；后续成功窗口不覆盖失败，见[整盘失败](records/2026-11-08-full-disc-read-failure.md)和[末轨跟进](records/2026-11-08-track13-followup.md)。
- **DATA STALL 后 CSW 超时**：0.12.3 在 LBA 242415 未到自然 EOF；后续诊断在另一位置 clear 后仅 245 µs 即收到失败 CSW，不能据此证明延长 CSW 期限有效。根因与下一步单变量对照见[STALL 诊断](records/2026-11-09-usb-stall-diagnostic.md)。

## 软件验证与证据保存

2026-11-10 限速固件提交前审查未发现可确认缺陷；审查轮完整主机 ASan／UBSan 再次通过，已有三配置构建产物及摘要复核通过。本轮只更新相关文档，无新增固件改动或烧录；详见[审查记录](records/2026-11-09-read-speed-probe.md#提交前审查2026-11-10)。

2026-11-09 CI 跟进：[文档整理提交 5a949ad 的运行](https://github.com/miclle/discora/actions/runs/42632993933)中 13 个 ESP32-S3 构建配置全部通过，主机测试因循环换轨表达式混用 `int`／`size_t` 被 GCC 的 `-Werror=sign-compare` 拒绝。该表达式来自 `657ac8c`，前一提交的 CI 也有同一失败。现将末轨索引运算显式统一为 `size_t`，不关闭警告或改变换轨语义。GCC 对照检查确认旧表达式失败、新表达式通过；完整主机 ASan／UBSan、17 项 bench 工具检查及 ESP-IDF v5.4 四键有声／OLED 配置的 `set-target esp32s3`／`build` 通过。新源码未烧录，设备部署记录不变；修复提交的远端结果以对应 CI 为准。

0.12.5 已有完整主机检查及默认查询／四键有声／独立寻道三配置的 ESP-IDF v5.4 构建证据。停止／换曲后拒绝旧读取恢复、超时清理期间断连分类已获离线覆盖；真实故障分支尚待验收。具体环境、摘要和限制保存在[对应记录](records/2026-11-09-usb-offline-recovery.md)，本页不把历史构建结果视为未来改动的验证。

2026-10-31 的 M1 原始日志、原 ELF 及首次烧录前备份曾被 `set-target`／`fullclean` 误删；后取的 M1 Flash 只能回退到 Discora M1，不能恢复首次烧录前固件。历史摘录与摘要保留，但原文件不可复核，见[证据可用性更正](records/2026-10-31-m1-offline.md#原始证据可用性更正2026-10-31)。后续日志、镜像及备份放在忽略目录 `.local/bench/`；其保留与清理规则见[贡献约定](../CONTRIBUTING.md#文件与实验产物维护)。

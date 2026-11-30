# MiniStudio

极简录音室：导入一首伴奏，戴上耳机跟着唱，分轨录音，导出混音。

在线使用：https://wzy20060510.github.io/MiniStudio/

## 功能

- 导入 MP3（或其他浏览器能解码的音频）作为伴奏轨
- 多条人声轨，选一条"待录"（红点），其他轨照常播放
- 从播放头位置开始录；重录只覆盖新录的那一段，可撤销一步
- 每轨音量 / 静音 / 独奏
- 延迟补偿：自动估计 + 手动微调（调了立刻作用到最近一次录音）
- 导出混音 MP3（192 kbps），每条人声单独导出 WAV（与伴奏等长，方便拿去别的软件）

录音时关闭了浏览器的回声消除、降噪和自动增益，请戴耳机。工程不保存，刷新前记得导出。

## 快捷键

空格 播放/暂停 · R 录音 · Home 回到开头 · Ctrl+Z 撤销录音

## 技术

单个 `index.html`，无构建。Web Audio API（AudioBufferSourceNode 播放、AudioWorklet 采集麦克风、OfflineAudioContext 混音），MP3 编码用 [lamejs](https://github.com/zhuker/lamejs)（导出时从 cdnjs 加载）。

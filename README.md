# 语感坐标 · LINGUA ATLAS

你的思维认知适合学哪种小语种？

在线访问：**https://leovchen.github.io/lingua/**

## 内容

- 24 道情景题（20 道认知场景 + 4 道关系场景）
- 4 个认知维度：音系敏感 / 结构解析 / 情感语用 / 社会校准
- 16 种小语种：日 韩 法 德 西 意 葡 俄 阿 泰 越 芬 荷 土 印尼 波斯
- 结果页：类型学名片、三段式深度解读（附真实文献）、三句带音频的实用语、七日上手路线、预期阻力、16 语言全排名、可保存分享卡

## 语音

`audio/` 下预置 48 个 MP3（16 种语言 × 3 句），由 edge-tts 的神经语音离线生成：

- 不依赖用户浏览器是否装了对应语言的语音包
- 优先播放本地音频；若加载失败，自动降级到浏览器 SpeechSynthesis
- 文件命名：`{语言代码}-{序号}.mp3`，如 `ja-0.mp3`、`th-2.mp3`
- `manifest.json` 记录每种语言的语音名、文本与文件名

| 语言 | 语音 | 语言 | 语音 |
|---|---|---|---|
| 日 ja | ja-JP-Nanami | 阿 ar | ar-SA-Zariyah |
| 韩 ko | ko-KR-SunHi | 泰 th | th-TH-Premwadee |
| 法 fr | fr-FR-Denise | 越 vi | vi-VN-HoaiMy |
| 德 de | de-DE-Tanja | 芬 fi | fi-FI-Noora |
| 西 es | es-ES-Elvira | 荷 nl | nl-NL-Fenna |
| 意 it | it-IT-Elsa | 土 tr | tr-TR-Emel |
| 葡 pt | pt-PT-Raquel | 印尼 id | id-ID-Gadis |
| 俄 ru | ru-RU-Svetlana | 波斯 fa | fa-IR-Dilara |

## 计分方式

每题 5 个选项：4 个分别指向一个认知维度，1 个为中性。**每题内部的选项顺序会轮换**，避免「总选同一位置」导致结果失真。四维得分归一为百分比后，与 16 种语言的理想画像做欧氏距离比较，最近者即最匹配。

## 声明

启发式匹配，仅供学习方向探索，不构成心理测评或能力评估。
语言特征参考 WALS Online 类型学数据库。

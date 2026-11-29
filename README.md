# 语感坐标 · 小语种适配测试

一个单文件网页测试：24 道情景题，从四个认知维度刻画你的学习剖面，再和 16 门小语种的类型学特征做匹配，给出「最契合 + 次优」的语言建议。

线上地址：https://leovchen.github.io/lingua/

## 四个维度

| 代码 | 维度 | 关注什么 |
|---|---|---|
| PS | 音系敏感 Phonological Sensitivity | 对音位对立、声调、韵律差异的辨识精度 |
| SA | 结构解析 Structural Analysis | 对语序、格标记、形态屈折的推演能力 |
| AP | 情感语用 Affective Pragmatics | 对语气、礼貌层级、情绪色彩的敏感度 |
| SC | 社会校准 Social Calibration | 对敬语体系、身份距离、场合规范的适配 |

## 匹配方法

1. 24 道题各自绑定一条主轴，选项顺序按题号轮换（`ROT` 表），避免「总选同一位置」被压成单一维度。
2. 原始得分经平滑处理（`SMOOTH_BASE = 4`）归一为百分比，与语言锚点使用同一函数，保证显示和匹配在同一尺度。
3. 16 门语言各有一个四维锚点 `a:{PS,SA,AP,SC}`，取欧氏距离排序得到契合度；距离映射到约 79–94 的区间。
4. 雷达图同时画出「你的剖面」（实心）与「这门语言的要求」（虚线），底部给出剖面重合度：

   `重合度 = Σ min(你的% / 100, 要求% / 100)`

   即两组分布直方图的交叠面积占比。

## 数据与依据

类型学特征参照 WALS（World Atlas of Language Structures）的语言参数，二语习得的难度参照美国国务院 FSI 的语言难度分级与 Krashen 的输入假说。16 门语言的锚点为人工标注，用于相对比较，不作绝对结论。

## 目录

```
index.html            网页本体（单文件，无外部 JS 依赖）
audio/                48 个预生成音频（16 语言 × 3 句）
  manifest.json       音频索引
  _gen_audio.py       音频生成脚本（edge-tts 神经女声）
README.md
```

## 本地预览

直接双击 `index.html` 即可。音频通过相对路径 `audio/` 加载，如需播放请用本地静态服务器：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000/

## 重新生成音频

```bash
pip install edge-tts
python audio/_gen_audio.py
```

若修改了页面里「今天就能说的三句」，需要重跑此脚本并重新上传 `audio/`。
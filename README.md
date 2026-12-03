# I Ching hexagrams (JSON)

The 64 hexagrams of the I Ching (Yijing, 易经) and the 8 trigrams in one JSON file, in King Wen order. Each hexagram has the Unicode symbol, Chinese name, pinyin, a common English name, its trigrams, the six lines as 0 / 1, the classical judgment (卦辞), image (象辞) and line texts (爻辞), plus a one-sentence plain meaning in Chinese and English.

This is the data behind the coin-toss reading at [FateTown](https://fatetown.com/liuyao), a free fortune-telling site set in a small 3D town. If you only need a reading, toss the coins there.

## Example

```json
{
  "number": 11,
  "symbol": "䷊",
  "name": "地天泰",
  "short_name": "泰",
  "pinyin": "Tai",
  "english": "Peace",
  "upper": "坤",
  "lower": "乾",
  "lines": [1, 1, 1, 0, 0, 0],
  "binary": "000111",
  "judgment": "小往大来，吉亨。",
  "image": "天地交，泰；后以财成天地之道，辅相天地之宜，以左右民。",
  "lines_text": ["初九：拔茅茹，以其汇，征吉。", "…"],
  "meaning_zh": "…",
  "meaning_en": "…"
}
```

## Fields

- `lines`: bottom line first, the way a hexagram is built when you cast it. `1` is yang (solid), `0` is yin (broken). `lines[0..2]` is the lower trigram, `lines[3..5]` the upper.
- `binary`: the same six lines read top to bottom, as you see the hexagram drawn.
- `upper` / `lower`: trigram names; look them up in `trigrams` for the symbol, nature (天 Heaven, 泽 Lake…), five-element and lines.
- `lines_text`: six line texts, bottom to top. Hexagrams 1 and 2 also have `extra` (用九 / 用六).
- `english`: one common English rendering of the name. Translations differ; treat it as a label, not the definitive one.

Simplified Chinese throughout.

## Licence

- The classical text (`judgment`, `image`, `lines_text`, `extra`) is the public-domain Zhouyi.
- Everything else (the structure, English names as chosen here, and the `meaning_zh` / `meaning_en` sentences) is [CC BY 4.0](LICENSE). Credit "FateTown (fatetown.com)" with a link.

The meanings are short modern summaries written for FateTown, not a translation of the classical text.

---

Made by [ShengyuStudio](https://shengyugames.com).

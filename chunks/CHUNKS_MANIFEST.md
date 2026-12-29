# CHUNKS_MANIFEST · givegpt.rar · base64 分块（2 块）

**目标文件**：`givegpt.rar`，10665 字节，SHA-256 `e96a14a0473c8044b3c585293409f1af67cec0940c9c58f902c5fbd2d33580d2`。
**拼法**：按 part01 → part02 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 14220 个字符的 base64 串；`base64.b64decode(...)` 后应为 10665 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `6d623f089fd46141aabe90a07d2d5329869e546d8d03d00a7f77123953a8d6dd` | 6000 | `523c9ae8ecd99e7ef4ceaf21c821bbe16758dd5b615fc63c751d4bdd44d20579` |
| `part02.txt` | 6220 | `44e993edb2486c5b0f36749db90a71359dadc1a5313efee2b0f6a7b624493d22` | 4665 | `cbfdc38288f6547d1f2a37bb262300b1b7c3876776a25c8151d624fa82400b9a` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "6d623f089fd46141aabe90a07d2d5329869e546d8d03d00a7f77123953a8d6dd", "decoded_bytes": 6000, "decoded_sha256": "523c9ae8ecd99e7ef4ceaf21c821bbe16758dd5b615fc63c751d4bdd44d20579"}, {"part": "part02.txt", "chars": 6220, "text_sha256": "44e993edb2486c5b0f36749db90a71359dadc1a5313efee2b0f6a7b624493d22", "decoded_bytes": 4665, "decoded_sha256": "cbfdc38288f6547d1f2a37bb262300b1b7c3876776a25c8151d624fa82400b9a"}]
```


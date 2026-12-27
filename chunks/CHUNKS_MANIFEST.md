# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，17382 字节，SHA-256 `e513c0b7071b3cbf1ed277f910e4db896886280f6bc59d60fef2a2e4375ca495`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 23176 个字符的 base64 串；`base64.b64decode(...)` 后应为 17382 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `483b8615612ef9befb6ce089839e08df86180e50aa165aca428b0ff6f555a889` | 6000 | `0bcd3865f68d9a6a0f3408ce4658627e5bf124bc1ee14248a6368e0cb5635083` |
| `part02.txt` | 8000 | `4deed15054cd92e2233fc12795ba795e9b9c5f87cf54578b7c42b225754c990d` | 6000 | `f292970f269c8b0aa1b7757d7dbf33ed67924278b7a044146e97259ba6f4768b` |
| `part03.txt` | 7176 | `f6213a58d17de0e3cb9be3970118f318564f30aa90d923a95b371ee75407eb21` | 5382 | `123063b53d5b6cd6189a7b894799552c8784b260fe4a70374e4edcf53e8aacb9` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "483b8615612ef9befb6ce089839e08df86180e50aa165aca428b0ff6f555a889", "decoded_bytes": 6000, "decoded_sha256": "0bcd3865f68d9a6a0f3408ce4658627e5bf124bc1ee14248a6368e0cb5635083"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "4deed15054cd92e2233fc12795ba795e9b9c5f87cf54578b7c42b225754c990d", "decoded_bytes": 6000, "decoded_sha256": "f292970f269c8b0aa1b7757d7dbf33ed67924278b7a044146e97259ba6f4768b"}, {"part": "part03.txt", "chars": 7176, "text_sha256": "f6213a58d17de0e3cb9be3970118f318564f30aa90d923a95b371ee75407eb21", "decoded_bytes": 5382, "decoded_sha256": "123063b53d5b6cd6189a7b894799552c8784b260fe4a70374e4edcf53e8aacb9"}]
```


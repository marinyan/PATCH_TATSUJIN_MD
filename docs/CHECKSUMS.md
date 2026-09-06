# チェックサム

## 元ROM

SHA-256：`ea2ac534bf14ac6e75100ec29429db29e77b3f3ca80134def14a35c0eb0d387c`

サイズ：524,288 bytes。チェックサム：0x8B5D。

## IPS

| IPS | サイズ（bytes） | SHA-256 |
|---|---:|---|
| Tatsujin_MusicOnly.ips | 186 | `1e794706dc03f820d10b3db6506b606b4291fa28ba4290f23b5f0a92b09589d4` |
| Tatsujin_MusicOnly_BombPauseFix.ips | 333 | `b484a757e4373fc0fa8a5ef00a8c304622c8ff236a0198882145ca331d58b767` |
| Tatsujin_PAL-speed.ips | 269 | `856805add49525d763bef8fe968d500b160ff42a2be702098d16aab477d8475e` |
| Tatsujin_PAL-speed_BombPauseFix.ips | 416 | `e61d595b95cedf052a3083646690e5892359c65ce2775d85fbc536c231ac2a67` |

## 適用後ROM（ROM本体は収録していません）

全4種類とも1,048,576 bytesです。

| ファイル名の例 | ROMチェックサム | SHA-256 |
|---|---|---|
| Tatsujin_MusicOnly.md | 0x5FDB | `241914b029d059b73d8e92050525a637606e7f6bd0228b9f15ac6da8c8e8d063` |
| Tatsujin_MusicOnly_BombPauseFix.md | 0xE459 | `f3c0d27013db9869f71e6724d1c0a0c49844a66ebe25fe80ca4db9717ce135ef` |
| Tatsujin_PAL-speed.md | 0x62A4 | `34666edfc604d2d8aac31d3af94b9547a98ae2d363da7aeb3c0bd3189f74a9aa` |
| Tatsujin_PAL-speed_BombPauseFix.md | 0xE722 | `7e911f35cbbe6207202ad6f96038030c66b7981af8f8414db3e1cd28fdf195c5` |

SHA-256はファイル全体、ROMチェックサムは0x200以降のビッグエンディアン16bitワード和の下位16bitです。

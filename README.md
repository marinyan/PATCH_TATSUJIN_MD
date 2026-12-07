# 達人 / TRUXTON メガドライブ版 IPSパッチ

NTSC時のゲーム速度・音楽テンポをPAL相当に調整するパッチと、ポーズ中もボムの当たり判定が動く「ボムポーズバグ」の修正です。

**IPSパッチとドキュメントのみを配布しています。ROM本体は含みません。** 適用する元ROMは別途用意してください。

## パッチを選ぶ

バージョン：v6（計16種類、2026-12-07）。従来の8種類と、[逆速度版8種類](docs/REVERSE.md)を選べます。既存10本を維持し、ボムポーズ修正・曲の途中再開を組み合わせた逆速度版6本を追加しました。

| 速度補正 | ボムポーズ修正 | ポーズ解除後の曲 | IPS |
|---|---|---|---|
| 音楽速度のみ | なし | 先頭から再生（元の仕様） | [Tatsujin_MusicOnly.ips](patches/Tatsujin_MusicOnly.ips) |
| 音楽速度のみ | あり | 先頭から再生（元の仕様） | [Tatsujin_MusicOnly_BombPauseFix.ips](patches/Tatsujin_MusicOnly_BombPauseFix.ips) |
| 全体速度（ゲーム＋音楽） | なし | 先頭から再生（元の仕様） | [Tatsujin_PAL-speed.ips](patches/Tatsujin_PAL-speed.ips) |
| 全体速度（ゲーム＋音楽） | あり | 先頭から再生（元の仕様） | [Tatsujin_PAL-speed_BombPauseFix.ips](patches/Tatsujin_PAL-speed_BombPauseFix.ips) |
| 音楽速度のみ | なし | 続きから再開 | [Tatsujin_MusicOnly_MusicResume.ips](patches/Tatsujin_MusicOnly_MusicResume.ips) |
| 音楽速度のみ | あり | 続きから再開 | [Tatsujin_MusicOnly_BombPauseFix_MusicResume.ips](patches/Tatsujin_MusicOnly_BombPauseFix_MusicResume.ips) |
| 全体速度（ゲーム＋音楽） | なし | 続きから再開 | [Tatsujin_PAL-speed_MusicResume.ips](patches/Tatsujin_PAL-speed_MusicResume.ips) |
| 全体速度（ゲーム＋音楽） | あり | 続きから再開 | [Tatsujin_PAL-speed_BombPauseFix_MusicResume.ips](patches/Tatsujin_PAL-speed_BombPauseFix_MusicResume.ips) |

「音楽速度のみ」はゲームの移動・タイマー・通常の当たり判定更新を元の速さのままにします。音源は共通ドライバーのため、効果音の長さや音量・音程変化の速さもPAL相当に調整されます。音程・音色テーブルや曲データの変更はありません。

`MusicResume` が付かない4本はv3と同一内容です。上表の8種類はPAL設定では元の更新頻度を維持します。ボムポーズ修正と曲の継続再生はPAL／NTSCの両方で有効です。

`MusicResume` 版はポーズ中に音源データの進行を止めて消音し、解除後は保持した位置から再開します。FM音源の内部エンベロープ自体は停止しないため、解除直後の伸ばしていた音の余韻まで完全に保存する方式ではありません。

## PALを速める逆速度版（8種類）

すべてPALのゲーム速度を旧NTSC相当にします。

| PALの音楽テンポ | ボムポーズ修正 | 曲の途中再開 | IPS |
|---|---|---|---|
| PALのまま | なし | なし | [Tatsujin_PAL-to-NTSC_GameOnly.ips](patches/Tatsujin_PAL-to-NTSC_GameOnly.ips) |
| PALのまま | あり | なし | [Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix.ips](patches/Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix.ips) |
| PALのまま | なし | あり | [Tatsujin_PAL-to-NTSC_GameOnly_MusicResume.ips](patches/Tatsujin_PAL-to-NTSC_GameOnly_MusicResume.ips) |
| PALのまま | あり | あり | [Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix_MusicResume.ips](patches/Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix_MusicResume.ips) |
| 旧NTSC相当 | なし | なし | [Tatsujin_PAL-to-NTSC_GameAndMusic.ips](patches/Tatsujin_PAL-to-NTSC_GameAndMusic.ips) |
| 旧NTSC相当 | あり | なし | [Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix.ips](patches/Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix.ips) |
| 旧NTSC相当 | なし | あり | [Tatsujin_PAL-to-NTSC_GameAndMusic_MusicResume.ips](patches/Tatsujin_PAL-to-NTSC_GameAndMusic_MusicResume.ips) |
| 旧NTSC相当 | あり | あり | [Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix_MusicResume.ips](patches/Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix_MusicResume.ips) |

NTSC設定では元の速度を維持します。適用方法・制限は[逆速度版の説明](docs/REVERSE.md)を参照してください。

## 適用対象

| 項目 | 値 |
|---|---|
| システム | SEGA MEGA DRIVE |
| タイトル表記 | TATSUJIN / TRUXTON |
| 地域ヘッダー | JU |
| 元ROMのサイズ | 524,288 bytes（512 KiB） |
| 元ROMのチェックサム | 0x8B5D |
| 元ROMのSHA-256 | `ea2ac534bf14ac6e75100ec29429db29e77b3f3ca80134def14a35c0eb0d387c` |

IPS形式は適用元を自動識別しません。ファイル名ではなくSHA-256で対象を確認してください。異なるダンプ、ヘッダー付き／バイトスワップされたROM、既に修正済みのROMは適用対象ではありません。

## 適用方法

1. 元ROMをバックアップし、上のサイズ・SHA-256を確認します。
2. 表から希望するIPSを**1本だけ**保存します。
3. IPS対応ツールで、未修正の元ROMへパッチを適用し、別名で保存します。
4. 出力は1,048,576 bytes（1 MiB）になります。[チェックサム一覧](docs/CHECKSUMS.md)で出力SHA-256を確認できます。
5. エミュレーター等でROMを読み直し、既存のセーブステートを使わずリセットから起動します。

**パッチ同士の重ねがけや、以前の修正ROMへの上書き適用はしないでください。** 各IPSには、その種類に必要な修正がすべて含まれています。本体の映像規格や国内／海外設定を強制変更するパッチではありません。

## 検証と制限

Genesis Plus GXでPAL・NTSC北米・NTSC日本の起動、ゲーム進行、音源進行、ボム判定、ポーズ解除を検証しています。IPSを元ROMへ適用した結果は、対応する修正ROMと全バイト一致しています。

従来8種類の速度補正は公称60Hzに対する5/6方式です。実際のPAL／NTSCの周波数は厳密な50／60Hzではないため、使用コアではPALとの間に約0.47%の速度差が残ります。実機での動作、全ステージ・全ボスの通しプレイは未検証です。

- [技術説明](docs/TECHNICAL.md)
- [検証内容・結果](docs/TESTING.md)
- [IPSと適用後ROMのチェックサム](docs/CHECKSUMS.md)
- [IPSファイルのSHA-256一覧](SHA256SUMS)

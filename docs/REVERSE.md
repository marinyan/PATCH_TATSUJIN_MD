# PAL → 旧NTSC相当の逆速度版

2026-12-07追加。PAL設定のゲームを6/5倍にして、元のNTSC版相当の速さにします。音楽をPALのままにする版／音楽も速める版それぞれに、ボムポーズ修正と曲の途中再開のあり／なしを組み合わせた8種類です。先行した逆速度版2本と従来8本は変更していません。

| PALの音楽テンポ | ボムポーズ修正 | 曲の途中再開 | IPS |
|---|---|---|---|
| PALのまま | なし | なし | [Tatsujin_PAL-to-NTSC_GameOnly.ips](../patches/Tatsujin_PAL-to-NTSC_GameOnly.ips) |
| PALのまま | あり | なし | [Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix.ips](../patches/Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix.ips) |
| PALのまま | なし | あり | [Tatsujin_PAL-to-NTSC_GameOnly_MusicResume.ips](../patches/Tatsujin_PAL-to-NTSC_GameOnly_MusicResume.ips) |
| PALのまま | あり | あり | [Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix_MusicResume.ips](../patches/Tatsujin_PAL-to-NTSC_GameOnly_BombPauseFix_MusicResume.ips) |
| 旧NTSC相当 | なし | なし | [Tatsujin_PAL-to-NTSC_GameAndMusic.ips](../patches/Tatsujin_PAL-to-NTSC_GameAndMusic.ips) |
| 旧NTSC相当 | あり | なし | [Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix.ips](../patches/Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix.ips) |
| 旧NTSC相当 | なし | あり | [Tatsujin_PAL-to-NTSC_GameAndMusic_MusicResume.ips](../patches/Tatsujin_PAL-to-NTSC_GameAndMusic_MusicResume.ips) |
| 旧NTSC相当 | あり | あり | [Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix_MusicResume.ips](../patches/Tatsujin_PAL-to-NTSC_GameAndMusic_BombPauseFix_MusicResume.ips) |

8種類とも未修正の512 KiB元ROMへ1本だけ適用します。出力は1 MiB。元ROMのSHA-256は `ea2ac534bf14ac6e75100ec29429db29e77b3f3ca80134def14a35c0eb0d387c` です。既存パッチへの重ねがけはできません。ROMを読み直し、セーブステートを使わずリセットから起動してください。

NTSC北米・日本では元の速度を維持します。`BombPauseFix` 付きはポーズ中のボム判定を停止します。`MusicResume` 付きはポーズ解除で曲の続きから再開し、付かない版は先頭から再生します。どちらの修正もPAL／NTSCで有効です。

## 仕組みと制限

68000の共通フレーム待ち0x002D94を0x080900へ移し、PAL時は6回の論理更新のうち1回を追加の実VBlank待ちなしで実行します。その際も元の割り込み処理0x002C90を呼び、当たり判定・入力・音声コマンド配送・表示更新を進めます。主処理だけでなく、ミス後の復帰やポーズの待ちにも同じ割合を適用します。カウンターはRAM 0xFF1BE2を使用します。

GameAndMusic版では、Z80の割り込み入口0x0038を0x1760へ変更し、PALの5回目の音源割り込みで元の音源処理を2回実行します。通常処理を0x1790に呼出し可能な形で配置し、PALフラグは0x17FE、音源カウンターは0x17FFを使います。NTSCは毎回1更新です。共通音源ドライバーなので効果音の時間進行も速くなります。音程・音色テーブルと曲データは変更しません。

PALの映像出力は50Hz系のままです。5映像フレームに6論理更新を割り当てるため、NTSCの60Hz表示そのものを再現するものではありません。使用コアではPAL約49.7015Hz × 6/5 ≈ 59.6418更新/秒で、元NTSC約59.9227Hzに対して約0.47%遅くなります。負荷による処理落ちまで解消する変更ではありません。

## ボムポーズ・曲の途中再開

ポーズ状態は68000 RAM 0xFF1BE1、入口と出口の処理はROM 0x080300・0x080360に配置します。BombPauseFix版は0x000520から0x080140へ分岐し、ポーズ中だけボムのダメージ・敵命中・敵弾消去を飛ばします。

MusicResume版はFDをポーズ、FCを再開コマンドとして使用し、音源ワークを保持してTLレジスターで消音します。追加コードはROM 0x080400からZ80 0x1800〜0x1C00へ初期化時に転送し、初期化ルーチンはROM 0x080B00に置きます。Z80 IRQ入口は0x1800を経由し、通常時は各版の0x1760へ進みます。

GameAndMusicの音源更新はサブルーチン呼出しのため、途中で届いたFD/FCを捕捉した際には戻りアドレスを2段分取り除いてIRQから復帰します。GameOnlyは1段です。FM内部エンベロープは止めないので、伸ばしていた音の余韻まで完全に保存する方式ではありません。

## 検証

- Genesis Plus GXで元ROMと逆速度版8本をPAL・NTSC北米・NTSC日本で実行。
- 安定したタイトル処理で120映像フレームあたり、PAL逆速度版は144更新、元版とNTSC設定は120更新。
- 500・800・1200・2400・5000映像フレームでデモ進行を確認。NTSCでは逆速度版8本のゲームRAMと描画ハッシュが元ROMと一致。
- 実操作でゲーム開始と3回のポーズ・解除を確認。ポーズ中はゲームの進行が停止。
- 全39音源コマンドを音源初期化後に独立して測定し、600論理更新の間、6更新ごとに全音源ワークRAMを比較。逆速度版8本・全3地域で元版と一致。PALのGameAndMusic版は500映像フレーム、その他は600映像フレームで測定。
- オプションなしGameOnly版の同じ開始状態からのゲームRAM比較では、通常120更新と逆速度PAL100フレームが全バイト一致。死亡・復帰を含む長期比較では1論理更新分の位相差が観測され、長時間の状態・描画の完全一致は保証しない。
- 全8種類・3地域でボム判定を比較。ポーズ中120映像フレームの耐久敵への加算は修正付きで0、修正なしはPALで2304、NTSCで1920。小型敵への命中・敵弾消去も修正付きだけ停止。解除後の進行も確認。
- MusicResume付き4種類・3地域で90・660・180映像フレームのポーズを繰り返し、再生ワークの保持・消音・解除直後の位置保持を確認。再開後24フレームの音源ワークが短いポーズの場合と一致。
- 比較録音はAudio Filter=Low-Pass、LPF強度40%。自動設定は `genesis_plus_gx_audio_filter=low-pass` / `genesis_plus_gx_lowpass_range=40`。
- 逆速度版8本のIPSを元ROMへ適用し、生成したROMと全バイト一致。実機・全ステージ通しプレイは未検証。

[検証記録](verification/reverse_test_results.json) / [チェックサム](CHECKSUMS.md)

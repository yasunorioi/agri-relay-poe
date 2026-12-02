# agri-relay-poe 窓拡張 spec（比例側窓モーターノード）

**status**: draft / 着手用。ogms-DSL standalone 化（Arsprout 非依存運用）の唯一の実ファーム新規項目。
**方針確定**: (i) agri-relay-poe を窓バリアントに拡張（新規 repo や agri-arsprout-window 流用は不採用）。
**関連**: ogms-DSL `WindowChannel` / executor（UECS `VenSdWinrcA` 開度% を吐く）。本ノードはその開度% の **実行端**。

---

## 1. 目的 / スコープ

Arsprout が無い現場で、**側窓を開度%で位置制御する実行端**を agri-relay-poe の筐体・足回り（AtomS3 + PoE + agri-node-poe-core + MQTT + /config web UI + NVS）に相乗りさせる。

- **やる**: 目標開度%（0–100）を MQTT で受け、2リレー（開/閉接点）でモーターを駆動し、**走行時間から現在開度を dead-reckoning**（位置センサ無し前提）。安全エンベロープ（interlock / 反転 dwell / run watchdog / homing / 通信断フェイルセーフ）。
- **やらない**: 制御判断（いつ何%にするか）は ogms-DSL の責務。本ノードは「言われた%に動かす」だけ。閉ループ環境制御・ヒステリシスは既存リレー路のまま。
- **設計規律**: ogms-DSL spec の「action/primitive を増やす前に既存で表現できないか問う」に同じ。窓固有パラメータ（走行時間など）は **DSL ではなく本ノードの /config** に置く＝「ハウス固有で変わる値はアクチュエータ側」の原則。

## 2. なぜ既存リレー路と別モデルか（差分の核）

| | 既存（relay 路） | 窓拡張（window 路） |
|---|---|---|
| 入力 | 1センサ値 `g_val`（回したい量） | **目標開度% `g_target`**（setpoint） |
| 判断 | ヒステリシス `hysteresisCalls()` | **位置誤差 = target − pos**、deadband 外なら方向決定 |
| 出力 | 単リレー on/off | **2リレー（開/閉）**、同時 ON 禁止 |
| 状態 | `g_relay` bool | **`g_pos_pct` 推定開度 + 状態機械** |
| 安全 OFF | 全部 de-energize | **両リレー OFF（＝モーター停止）** + フェイルセーフ位置 |

→ 制御器は別モジュールにする。既存 `control.h`（ヒステリシス）はそのまま、新規 `window.h` を `-DWINDOW` で差し替え選択。共有部（net/MQTT/web/NVS/CommonConfig）は再利用。

## 3. ハードウェア（Q1 確定: 単 Unit Relay ×2）

- **単 M5 Unit Relay ×2**（手持ち流用）。既存 `relay_pin`=G2 を `open_pin`、AtomS3 の空き GPIO 1本を `close_pin` に割当。
- **ソフト interlock 必須**（§5-1）。加えて**可能なら開/閉コイルを直列排他に配線してハード interlock も二重化**（両励磁を物理的に不能に）。
- **active_high** は既存同様 config 可。boot = 両 OFF（モーター停止＝フェイルセーフ）。

## 4. 制御モデル（位置サーボ + dead-reckoning）

- 現在開度 `g_pos_pct`（float 0–100）。**フィードバック無し**なので走行時間の積分で推定:
  - 開方向 ON 中: `pos += dt / travel_open_s * 100`
  - 閉方向 ON 中: `pos -= dt / travel_close_s * 100`
  - 端で clamp（0 / 100）。
- **windowTick(now)** 毎に:
  1. 目標 `g_target` を `[close_limit_pct, open_limit_pct]` に clamp。
  2. 誤差 `e = target − pos`。`|e| <= pos_deadband_pct` → 停止（IDLE）。チャタリング防止。
  3. `|e| > deadband` → 方向決定（e>0 開 / e<0 閉）。ただし反転時は §5-2 の反転 dwell を挟む。
  4. 推定が端に到達 or 目標に到達したら停止。
- **最小動作** `min_move_ms`: 変換後の走行時間が閾値未満の微小移動は無視（リレー・モーター保護）。
- **homing / 再ゼロ（Q2 確定: 全閉到達毎に自動再ゼロ）**: フィードバック無しなので boot 直後は位置不明。`home_on_boot=true` なら閉方向に `travel_close_s + マージン(例20%)` 連続駆動して 0% に突き当て → pos=0 に確定してから通常制御へ。さらに **通常運用でも目標 0% に到達し閉じきる度に、閉方向へマージン分だけ突き当てて pos=0 を再確定**（dead-reckoning ドリフトの自己補正、追加ハード不要）。homing/再ゼロ中は state=`homing` を publish。定期 homing は入れない。

## 5. 安全エンベロープ

既存の思想（S1 ハード OFF が最優先・迷ったら停止・boot は de-energize）を踏襲しつつ窓固有を追加。優先順（高い順）:

1. **interlock（最優先）**: 開と閉を同時に励磁しない。ソフトで必ず「一方 OFF を確認 → 他方 ON」。
2. **反転 dwell `reverse_dwell_ms`**: 方向反転時は一旦両 OFF にして指定 ms 停止後に逆方向へ（モーター/ギア保護、突入電流抑制）。
3. **run watchdog `max_run_s`**: 1回の連続走行が `travel_(open|close)_s + マージン` を超えたら異常として停止・FAULT（接点溶着・引っ掛かり検知の代替）。既存 `max_on_s` 相当。
4. **通信断フェイルセーフ**: 目標 topic が `target_stale_s` 以上来ない → `failsafe_action` に従う。
   - `close`（既定・嵐保護）/ `open` / `hold` を /config 選択。
   - ⚠️ **既定 close は嵐安全だが高温期の蒸れ risk あり**。現場で選択する前提で README に明記。DSL 側の safety tier（雨/風→閉）とは別レイヤの最後の砦。
5. **hard limits**: `open_limit_pct` / `close_limit_pct`（物理開度の上下限）。DSL executor でも clamp するが、ノード側でも backstop として clamp。「常に 5% 開けておく」等（DSL の WindowChannel.close_limit と同義）。
6. **手動 FORCE**: /config or ボタンで `FORCE_OPEN / FORCE_CLOSE / FORCE_STOP`。既存同様、手動は即時反映。ただし interlock / run watchdog / limit は手動でも効かせる（既存の「FORCE ON でも hard limit は効く」に同じ）。boot 時に persisted FORCE は AUTO に降格（既存 co2 burner と同ポリシー）。

## 6. 設定フィールド（config.h 追加 / NVS / /config）

NVS namespace は `winp-cfg`（relay 路の `relayp-cfg` と分離、同一チップ再フラッシュ時の混線防止）。`AppConfig` に `#ifdef WINDOW` セクション追加、`setDefaults/loadConfig/saveConfig`・web form(row/inTxt) も既存パターンで対応。

| field | NVS key | 既定 | 意味 |
|---|---|---|---|
| `open_pin` / `close_pin` | `opin`/`cpin` | G2 / (要定) | 開/閉接点 GPIO |
| `active_high` | `rah` | true | 既存流用 |
| `travel_open_s` / `travel_close_s` | `tos`/`tcs` | 例 60 | 0↔100% 全走行秒（**ハウス固有の本体**） |
| `target_prefix`/`category`/`input_type` | `spfx`/`scat`/`styp` | — | 目標% topic（§7）。既存 src_* を流用 |
| `target_stale_s` | `sstl` | 300 | 既存流用、フェイルセーフ発動閾 |
| `pos_deadband_pct` | `pdb` | 3 | 不感帯% |
| `min_move_ms` | `mmm` | 800 | 最小動作 |
| `reverse_dwell_ms` | `rdw` | 1000 | 反転停止 |
| `max_run_s` | `mxr` | travel+20% | run watchdog |
| `open_limit_pct`/`close_limit_pct` | `olim`/`clim` | 100 / 0 | 物理開度上下限 |
| `failsafe_action` | `fsa` | close | 通信断時 close/open/hold |
| `home_on_boot` | `hob` | true | 起動時 0% 突き当て基準化 |
| `window_id` | `rid` | "1" | state/cmd topic id（既存流用） |

## 7. MQTT インターフェース（DSL / UECS 連携、Q4 確定）

- **受信（目標開度）= 絶対% 0–100 の setpoint のみ**。DSL executor `window_value()` が int 0–100 を返し、`close_all`・windward 風上閉・pulse(N%保持)・安全 cap は**全て executor 側で単一% に畳み込み済み**。→ **窓ノードは pulse 解釈も windward 判定も不要**、受けた絶対% に追従するだけ。DSL executor → UECS `VenSdWinrcA`（開度%）→ **既存 UECS↔MQTT ブリッジ** → `<prefix>/<cat>/<type>` topic（`{value: <0-100>}`）を subscribe。sources.h の既存入力路をそのまま流用（値の意味が「センサ」→「目標%」に変わるだけ）。CCM UDP 16520 直受けも既存同様フォールバック可。
- **送信（状態）**: `<prefix>/window/<id>/state` に `{value: pos_pct, target, motor: "open|close|idle|homing|fault", homed: bool, reason}` を publish。
  - この **`pos_pct` publish が relay 路の gate 入力になる**（既存 config.h の「window % open topic を gate に」= co2 burner が窓開中は散布抑制、の口が自然に閉じる）。standalone 構成で relay ノードと窓ノードが MQTT だけで協調できる。
- **cmd**: `<prefix>/window/<id>/cmd` に `{"mode":"auto|open|close|stop"}`（既存 applyCommand 拡張）。

## 8. ビルドバリアント

platformio.ini に既存 `HOUSE2`/`NET_WIFI` と同じノリで追加:

```ini
[env:m5atoms3-poe-window]
build_flags = ${env.build_flags} -DWINDOW
[env:m5atoms3-wifi-window]
build_flags = ${env.build_flags} -DNET_WIFI -DWINDOW
```

`-DWINDOW` で窓制御を選択（既定ビルドは従来のリレー路で後方互換・無影響）。
**upload_speed=115200 固定**（CLAUDE.md: M5 Atom/CH9102F は 230400 以上 Linux で失敗）。

## 9. コード構成（実装の落とし所）

- `src/window.h` 新設: 状態機械 + `windowTick(now)` + `motorDrive(open,close)` + dead-reckoning。`control.h` と同じ inline スタイル。
- `src/config.h`: `#ifdef WINDOW` で窓フィールド・NVS・enum（`WinMode`, `FailsafeAction`）追加。
- `src/sources.h`: 入力 callback は流用（`g_val` を目標%として解釈）。gate は窓路では未使用（or 別用途）。
- `src/main.cpp`: `#ifdef WINDOW` で `windowBegin()/windowTick()` と web form 行を分岐。state JSON を窓用に。
- 共有（net/MQTT/NVS/CommonConfig/LED/button）は無改修で再利用。

## 10. 状態機械

```
          target来る / homing完了
 HOMING ───────────────▶ IDLE ◀────────┐
   ▲                      │  |e|>deadband │ 到達/端
   │home_on_boot          ▼              │
 (boot)              決定:開 or 閉        │
                          │反転なら reverse_dwell
                          ▼              │
                    OPENING / CLOSING ───┘
                          │ run watchdog超過 / interlock違反
                          ▼
                        FAULT（要手動 or 再homing で復帰）
通信断 → failsafe_action（close:CLOSING→0 / open:OPENING→100 / hold:IDLE）
FORCE_STOP / FORCE_OFF → 即両OFF
```

## 11. 受け入れ基準 / テスト観点

- [ ] target 0/50/100 指令で推定 pos が追従し deadband 内で停止、チャタリングしない。
- [ ] 開↔閉 反転時に必ず両 OFF → reverse_dwell → 逆転（同時励磁が一度も無い）。
- [ ] 目標 topic を止めると target_stale_s 後に failsafe_action どおり動く（close 既定で全閉）。
- [ ] boot 時 homing で 0% に突き当て、pos=0 確定。home_on_boot=false なら homing せず現状維持（要注意 publish）。
- [ ] 連続走行が max_run_s 超で FAULT 停止。
- [ ] open_limit/close_limit を跨ぐ指令が clamp される。
- [ ] `<prefix>/window/<id>/state` の pos_pct を relay ノードの gate で消費し、窓開中にリレー抑制が働く（統合）。
- [ ] 既定ビルド（`-DWINDOW` 無し）が従来リレー路のまま無変更で通る。

## 12. 決定事項（2026-12-02 確定）

- **Q1 ハードウェア = 単 Unit Relay ×2（手持ち流用）**。空き GPIO 2本に開/閉接点。ソフト interlock 必須、可能なら開/閉コイルを直列排他に配線してハード interlock も二重化（§3）。
- **Q2 再基準化 = 全閉到達毎に自動再ゼロ**。目標 0% で閉じきる度に閉方向へマージン分突き当てて pos=0 に再確定。閉指令は雨/夜で頻出するため自己補正が効き、追加ハード不要。定期 homing は不採用（§4 homing に統合）。
- **Q3 通信断フェイルセーフ = close 既定 + /config 切替可**。全閉（嵐/構造保護優先、boot=de-energize と一致）。高温期の蒸れ risk があるため `failsafe_action` で hold/open にハウス・作物ごと変更可（§5-4）。
- **Q4 DSL 連携 = 絶対開度 0–100% の setpoint のみ**（コード確認済み）。executor `window_value()` が int 0–100 を返し、`close_all`・windward 風上閉・pulse(N%保持)・安全 cap は**全て executor 側で単一% に畳み込み済み**。→ 窓ノードは pulse 解釈も windward 判定も不要、絶対% に追従する位置サーボだけ（§7）。
- **Q5 命名 = `-DWINDOW` バリアント**。host名 `agri-window-poe-NN`、`window_id` 既定 `"win"`、state topic `<prefix>/window/win/state`（relay 路の `co2`/`relay` と非衝突）。README_ja/_en に「窓バリアント」節を追記。

着手順: §9 の `window.h` 骨格（状態機械 + dead-reckoning + `motorDrive(open,close)`）→ config.h 窓フィールド → main.cpp 分岐 → 実機で §11 受け入れ基準。

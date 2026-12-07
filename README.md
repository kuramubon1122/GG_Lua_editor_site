# GG Lua Studio

GameGuardian（GG）の Lua 5.3 スクリプト開発者向けに設計された、ブラウザー単体で動作する Web IDE と紹介ページのリポジトリです。  
サーバーサイド処理を持たず、コードの編集・構文診断・ドライラン検証・ARM パッチ生成・ローカル保存までをブラウザー上で完結できます。

**公開 URL:** https://studio.www-co-jp.com/

---

## ファイル構成

| ファイル | 内容 |
| :--- | :--- |
| [`index.html`](index.html) | **GG Lua Studio IDE 本体**（[https://studio.www-co-jp.com/](https://studio.www-co-jp.com/) で公開する単一 HTML IDE） |
| [`site.html`](site.html) | **紹介サイト**（ライト/ダーク対応・レスポンシブ設計・4 言語切替対応） |

> **Note:** 紹介ページをルート (`index.html`) として運用する場合は、ファイル名およびページ内の遷移リンク（例: `index.html` ↔ `Lua_editor.html`）を公開構成に合わせて配置してください。

---

## 主な機能

### 1. Lua 5.3 エディター & 入力環境
- **Monaco Editor (`0.38.0`)** による Lua 5.3 シンタックスハイライト、GG API・定数オートコンプリート、引数シグネチャヒント、折りたたみ、Go to Definition / Find References。
- **タッチエディターモード**: スマートフォンやタブレットで OS 標準の IME・選択ハンドルが使いやすい `<textarea>` モードと随時切り替え可能（フォントサイズ・折り返し・補助バー対応）。
- **検索・置換**: 大文字/小文字・単語単位・正規表現（構文エラー表示付き）・`$1` キャプチャ置換に対応。
- **マルチタブ & ファイル操作**: `.lua` / `.txt` のドラッグ＆ドロップ読み込み（UTF-8 検証・8 MiB 上限・バイナリ除外）、タブのダブルクリックリネーム、フォーマッター、コマンドパレット (`Ctrl+Shift+P`)。

### 2. リアルタイム構文チェック & GG Deep Lint
- Web Worker 上で動作する **`luaparse 0.3.1`** ベースの Lua 5.3 構文解析と、エラー箇所へのジャンプ機能。
- GameGuardian 固有のバグを検出する **GG Deep Lint**（Quick Fix 自動修正対応）:
  - `gg.clearResults()` を呼ばないままの `gg.searchNumber()` 検出
  - `gg.getResults()` / `gg.loadResults()` を行わない `gg.editAll()` 検出
  - 無限ループ (`while true` / `repeat .. until false`) 内の `gg.sleep()` 欠落検出
  - `gg.sleep(0)` の高 CPU 負荷警告
  - `gg.choice` / `gg.multiChoice` / `gg.prompt` の `nil` キャンセル未チェック検出
  - グループ検索文字列（例: `100D;200~300F::64`）の構文・型サフィックス検証

### 3. Dry-Run シミュレータ (`F5`)
実機の GameGuardian を起動せずに、スクリプトの制御フローや API 呼び出し手順をブラウザー上で模擬実行します。
- `gg.choice` / `gg.multiChoice` / `gg.prompt` / `gg.alert` の対話シミュレーション
- `64-bit / 32-bit` ターゲット切替、Lib Base 指定、`libil2cpp.so` ELF ヘッダー (`0x464C457F`) モック、仮想メモリへの書き込み履歴記録
- 実機同様の `gg.getResults()` 事前実行チェック
- `bit32.*`、Lua パターン対応の `string.find` / `match` / `gmatch` / `gsub` / `format`、カスタム比較関数付き `table.sort`、メタテーブル (`__index` / `__newindex` / `__tostring`) 対応

### 4. ARM64 / ARM32 エンコーダ & オフセット支援
- **動的マシン語エンコーダ**: 任意の 32bit 整数（負数は `MOVN`/`MVN`、16bit 超は `MOVZ`+`MOVK` や `MOVW`+`MOVT`）、IEEE-754 Float32（`FMOV S0, WZR` / `FMOV S0, #imm8` / `MOVZ`+`MOVK`+`FMOV S0, W0`）、`NOP x N` を GG 向け `h ...` 形式や `~A8` / `~A` テーブルへ変換。
- **インスペクタ & オフセット管理**: スクリプト内の `0x...` オフセットを一覧抽出し、デルタ値（例: `+0x40`, `-0x10`）で一括 Rebase。
- **マルチオフセット計算 & 双方向データ変換**: `+0x14C +0x28 -0x8` のようなポインタチェーン加算、Float32 / Double64 ⇄ Hex DWORD、10 進 ⇄ 16 進、XOR 値、UTF-8 HEX の相互変換。
- **Group Search ビジュアルビルダー**: カーソル行のグループ検索文字列と同期して GUI で組み立て・検証。

### 5. コード生成 & 実用テンプレート
- **メニュー生成**: `[ON]/[OFF]` 状態保持トグルまたは通常ディスパッチ形式の `while true` メニューループ生成
- **動的 `gg.prompt` ビルダー**: 行の追加・削除、`number` / `text` / `checkbox` / `speed` / `file` / `path` 型指定に対応
- **構造体パッチテーブル生成**: オフセット・型・値（GG Hex / `~A8` パッチ文字列含む）・Freeze フラグ一括生成
- **RVA パッチ関数生成**: 基準ライブラリ名・RVA オフセット・Hex パッチからの関数生成
- **8 種の GG 定番テンプレート**: UI ボタン常駐 / 検索→置換 / ポインター追跡 / 64bit・環境判定 / ON・OFF 復元 / IL2CPP ベース取得 / XOR 暗号値検索 / 設定保存・読込

### 6. 保存・出力・UI 設定
- **`.lua`（通常保存）**: 編集中の UTF-8 ソースをそのまま保存。開いたローカルファイルへの File System Access API 経由の直接上書きやワンクリックコピーに対応。
- **`.min.lua`（軽量化保存）**: コメントと余分な空白・改行を除去し、変換前後で Lua 5.3 構文木（AST）が一致することを自動検証してから保存します（※難読化や暗号化は行いません）。
- **テーマ・多言語**: VS Code Dark Modern / Light Modern（システム連動 `auto` 可）と 4 言語 UI（`日本語` / `English` / `Русский` / `中文`）に対応。

---

## 利用方法

### Web 版をそのまま使う
登録不要で、公開ページ（https://studio.www-co-jp.com/ ）からそのまま起動できます。

### ローカル環境で起動する
本プロジェクトはビルド工程不要の静的 HTML で構成されています。

```sh
# 任意の静的サーバーで起動（File System Access API 等を利用する場合）
python3 -m http.server 8080
```

ブラウザーで `http://localhost:8080/`（`index.html`）または `http://localhost:8080/site.html`（紹介ページ）を開いてください。

> **要件:** IDE 本体の起動時は Monaco Editor を CDN (`cdnjs.cloudflare.com`) から読み込むためインターネット接続が必要です。紹介ページ (`site.html`) は Popover API 非対応ブラウザー向けにのみ条件付きで polyfill (`unpkg.com`) を読み込みます。

---

## キーボードショートカット (IDE)

| キー | 機能 |
| :--- | :--- |
| `Ctrl` / `Cmd` + `S` | 保存・エクスポートモーダルを開く |
| `Ctrl` / `Cmd` + `O` | ローカルの `.lua` / `.txt` ファイルを開く |
| `Ctrl` / `Cmd` + `Alt` + `N` | 新規タブを作成 |
| `Ctrl` / `Cmd` + `F` | 検索パネルを開く |
| `Ctrl` / `Cmd` + `H` | 検索・置換パネルを開く |
| `Ctrl` / `Cmd` + `G` | 指定行へジャンプ |
| `Ctrl` / `Cmd` + `J` | 下部パネル（問題 / グループ検索 / シミュレータログ）の表示切替 |
| `Ctrl` / `Cmd` + `Alt` + `T` | 右ツールパネルの表示切替 |
| `Ctrl` / `Cmd` + `Shift` + `P` | コマンドパレット |
| `Alt` + `Shift` + `F` | Lua コード整形 (Format) |
| `F5` | Dry-Run シミュレータを実行 |
| `Esc` | 開いているモーダル / 検索・下部パネルを閉じる |

---

## 注意事項

- **自動保存はありません**: `localStorage` に保存されるのは言語・テーマ・表示文字サイズなどの UI 設定のみです。書いたソースコードの自動クラウドバックアップは行われないため、タブやブラウザーを閉じる前に必ず `.lua` として保存してください。
- **Dry-Run シミュレータの位置づけ**: シミュレータは構文やロジック・GG API 呼び出し手順を確認するための開発補助機能です。実プロセスのメモリ書き換えは対応する GameGuardian 実機環境で行ってください。
- **非公式ツール**: 本リポジトリは GameGuardian スクリプト開発向けの独立したツールであり、GameGuardian 公式サイト・公式プロジェクトではありません。

---

## サードパーティライセンス

- **Monaco Editor** (`0.38.0`) — MIT License
- **luaparse** (`0.3.1`, Oskar Schöldström) — MIT License
- **@oddbird/popover-polyfill**（`site.html` の Popover 非対応環境向けフォールバック） — MIT License

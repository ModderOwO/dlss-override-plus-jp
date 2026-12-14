<div align="center">

<img src="itg.png" alt="ITG" width="100">

# [!WARNING]
READMEについて

本リポジトリのREADMEは、Fork元のREADMEを日本語に翻訳したものです。  
そのため、Fork元からの変更や日本語化版独自の仕様・機能追加などにより、実際の内容と異なる場合があります。

# DLSS Override+

**ワンクリックで全てのゲームに DLSS 4 / マルチフレーム生成 / Transformer を有効化**

本プロジェクトは [DLSS Override For All Games](https://github.com/kaanaldemir/dlss-override-for-all-games) の近代化フォークです。
NVIDIA App 11.0.7+ 世代に合わせて再構築し、DLSS 4.5 対応、`fingerprint.db` のパッチ適用、
多言語 UI、各種セーフガードを追加しています。

[![Release](https://img.shields.io/github/v/release/innerthoughtgames/dlss-override-plus?style=flat-square&color=4dabff)](https://github.com/innerthoughtgames/dlss-override-plus/releases)
[![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11-blue?style=flat-square)](https://github.com/innerthoughtgames/dlss-override-plus/releases)
[![NVIDIA App](https://img.shields.io/badge/NVIDIA%20App-11.0.7%2B-76b900?style=flat-square)](https://www.nvidia.com/en-us/software/nvidia-app/)
[![Donate](https://img.shields.io/badge/donate-PIX%20%E2%80%A2%20Crypto%20%E2%80%A2%20PayPal-ffb86c?style=flat-square)](#-support-the-project)

[**⬇️ 最新リリース**](https://github.com/innerthoughtgames/dlss-override-plus/releases/latest) •
[クイックスタート](#-quick-start) •
[機能](#-features) •
[Star Citizen 向けチューニング](#-star-citizen--dlss-45-tuning) •
[FAQ](#-faq) •
[サポート](#-support-the-project)

<img src="screenshot_app.png" alt="DLSS Override+ v2.7.5" width="900">

</div>

---

## ✨ 機能

- 🧭 **ガイド付き 3 ステップフロー** *(v2.7.5 で導入)* — 大きな 3 つのボタン（緑: `1. ファイルを処理`、オレンジ: `2. NVIDIA サービスを再起動`、青緑: `3. Smooth Motion (SC)`）で基本操作を分かりやすくガイドします。高度なオプションや技術的なフラグは折りたたみセクションに収納し、初心者はシンプル、上級者は詳細を利用できます。各ボタンにはツールチップを表示します。
- 🇧🇷 / 🇺🇸 **多言語 UI** — ポルトガル語 / 英語 に対応（さらに日本語ドキュメントを同梱）
- ⚡ **DLSS 4 / DLSS 4.5 対応** — マルチフレーム生成（2x/3x/4x/6x）、Transformer モデル、Ray Reconstruction を有効化
- 🔒 **両ファイルをパッチ** — `ApplicationStorage.json` と `fingerprint.db` の両方を更新し、新規に検出されるゲームでも設定が有効な状態を維持します
- 🛡️ **デフォルトで安全設計** — ハッシュ管理のバックアップ、プレビュー機能、読み取り専用トグル、完全な復元機能を提供します。アプリ終了で PC が再起動するような操作は行いません。
- 📊 **システムプローブ** — NVIDIA App のバージョンや GPU ファミリを自動検出し、ハードウェア制限のある機能を警告します
- 🎯 **スマートデフォルト** — 既存の JSON から Streamline SDK バージョンを自動入力します
- 🔧 **NPI 参照パネル** — ドライバ側の hex ID（nvidiaProfileInspector 用）を表示します
- 🎮 **Star Citizen 用の Visual ガイド** *(v2.6.4 で改善)* — RTSS を開いて `StarCitizen.exe` プロファイル追加と Microsoft Detours API hooking の有効化を画像付きで案内します。アプリ自体はレジストリやファイルを直接書き換えないため AV の誤検出を誘発しにくい構成です。（v2.7.5）
- 📖 **組み込み HTML チュートリアル** — アプリから完全なチュートリアル HTML を開けます（外部ファイル不要）
- ☕ **寄付ウィジェット同梱** — PIX / クリプト / PayPal の QR とコピー操作を搭載

---

## 🚀 クイックスタート

```
1. Releases から dlss_override_plus_v2.7.5.exe をダウンロード
2. ダブルクリックで起動
3. 「ファイルを処理」をクリック → 「NVIDIA サービスを再起動」をクリック
```

これで、DLSS 対応のゲームに対するオーバーライドが全て有効になります。

## 📋 このツールが有効にする項目

ユーザー毎に `%LOCALAPPDATA%\NVIDIA Corporation\NVIDIA app\NvBackend\ApplicationStorage.json` に書き込まれるフラグ（例）:

| Key | 効果 | 必要ハードウェア |
|---|---|---|
| `Disable_FG_Override` → `false` | DLSS Frame Generation（フレーム生成）オーバーライドを有効化 | RTX 40 / 50 |
| `Disable_RR_Override` → `false` | DLSS Ray Reconstruction（レイ再構成）オーバーライドを有効化 | 全 RTX |
| `Disable_SR_Override` → `false` | DLSS Super Resolution（スーパー解像度）オーバーライドを有効化 | 全 RTX |
| `Disable_RR_Model_Override` → `false` | RR モデル選択（Transformer）を有効化 | 全 RTX |
| `Disable_SR_Model_Override` → `false` | SR モデル（Preset J / K / Transformer）を有効化 | 全 RTX |
| `DLSS_Override_No_OPS` → `false` | クラウド OPS プロファイルなしでのオーバーライドを許可 | — |
| `IsMultiGPUInferenceAllowed` → `true` | マルチフレーム生成 3x / 4x / 6x を許可（RTX 50 必要） | RTX 50 |
| `PinnedSLVersion` (任意) | ゲーム毎の Streamline SDK のピンを更新 | — |

上記と同じフラグを `fingerprint.db`（クラウドシードの XML テンプレート）にも反映します。これを行わないと、NVIDIA App が新しく検出したゲームに対してデフォルトを再適用してしまいます。

## 🖼️ スクリーンショット

<details>
<summary><b>展開する</b> — ポルトガル語 UI / 英語 UI</summary>

<img src="screenshot_app.png" alt="DLSS Override+ v2.7.5 main window" width="900">

画面右上のフラグボタンで UI 全体（ラベル、ツールチップ、ステータス、ログメッセージ）を切り替えられます。
寄付サイドバーは PIX の QR とワンクリックでコピーできるボタンを表示します。

</details>

## 🎮 Star Citizen — DLSS 4.5 チューニング

コミュニティによるテスト結果を基にした推奨設定：

### DLSS 4.5 DLL（最新）を使う場合

| シナリオ | プリセット | 推奨用途 |
|---|---|---|
| **DLAA（最高品質）** | **K** | RTX 4080 / 4090 向け。アンチエイリアス重視で GPU に負荷を振る設定。
| **DLSS Quality / Balanced** | **K** | 画質重視 — Preset K（DLSS 4.0 Transformer）が品質・バランスに最適。
| **DLSS Performance** | **M** | FPS 重視。Performance 向けに調整された 2nd-gen Transformer。遠景のチラつきを抑える効果あり。
| **DLSS Ultra Performance** | **L** | 最大 FPS（例: 4K）向け。RTX 40/50 での高 FPS 選択肢。

> 🔴 **テスト推奨 — Preset L と M の比較（DLSS 4.5）:**
> 新しいプリセットは旧プリセットよりもゴースティングやチラつきが少ない傾向があります。お使いの環境で **L と M を比較** し、見た目と性能で最適な方を選んでください。

### 古い DLSS 3.7 / 3.8 DLL を使う場合

| シナリオ | プリセット | 備考 |
|---|---|---|
| Upscaling | **E** | 古典的な選択 — モーションの明瞭さとゴーストの抑制に優れる。
| DLAA | **C** | ゴーストが最も少ない設定。

### `dlsstweaks.ini`（例）

```ini
[DLSS]
ForceDLAA = true
OverrideAutoMultiple = true
OverrideAppId = true

[DLSSPresets]
DLAA = K            ; v3.7 の場合は C を使う
Quality = K         ; v3.7 の場合は E を使う
Balanced = K
Performance = M     ; Performance 向けに調整された M
UltraPerformance = L ; 4K 向けの L
```

### ゲーム内設定

- **Upscale Tech**: Transformer（"Legacy" は使用しない）
- **Smooth Motion**: ON（Windows の HAGS が有効であること）
- **V-Sync**: OFF — G-Sync に任せる（設定変更だけで +30 FPS 程度の改善が報告されています）

## ❓ FAQ

<details>
<summary><b>安全ですか？アカウント停止されますか？</b></summary>

いいえ。本ツールはローカル PC 上の NVIDIA App 設定ファイルのみを編集します。ゲームファイルの改変やプロセスへの注入は行わず、一般的なアンチチートには検出されません。GUI から切り替えられるのと同じフラグを一括で変更するツールです。

</details>

<details>
<summary><b>どの GPU でも使えますか？</b></summary>

RTX 20/30/40/50 のいずれでも動作しますが、一部の機能はハードウェアで制限されています：

- **MFG 3x/4x/6x** — RTX 50 が必要
- **DLSS-FG 2x** — RTX 40 / 50 が必要
- **Super Resolution + Ray Reconstruction** — 全 RTX で動作
- **DLSS 4.5 の Preset M / L（FP8 Transformer）** — RTX 40/50 のみ対応

ツールはそれらのフラグを設定しますが、実行時はハードウェア側の制限で有効/無効が決まります。

</details>

<details>
<summary><b>毎回起動時に実行する必要がありますか？</b></summary>

いいえ。一度実行すれば設定は保持されます。再実行が必要なのは：
- 新しいゲームをインストールしたとき（NVIDIA App の検出が必要）
- NVIDIA App が更新され、設定がリセットされたとき（ツールは SHA-256 で変化を検知します）

</details>

<details>
<summary><b>新しいゲームをインストールした場合は？</b></summary>

1. DLSS Override+ を開く
2. **Make Writable** をクリック
3. NVIDIA App を開き、新しいゲームを検出させる
4. DLSS Override+ に戻り **Process File** をクリック
5. **Restart NVIDIA Services** をクリック

</details>

<details>
<summary><b>実行ファイルがアンチウイルスに検出された — 安全ですか？</b></summary>

**はい、安全です。** PyInstaller でバンドルした Python 実行ファイルは、誤検出（false positive）を受けることがあります。これは本ツールが悪意ある動作をするわけではなく、配布形式に起因する振る舞いです。

**理由の例:**

1. **PyInstaller ブートローダ** — マルウェア作成者も PyInstaller を使うため、検出器が疑いを持つことがあります。
2. **コード署名がない** — 署名証明書は有料で、オープンソースプロジェクトでは未取得の場合が多いです。
3. **SmartScreen の評価** — 新しいビルドはダウンロード実績がないため SmartScreen が警告を出す場合があります。

**対処法:**

- **VirusTotal** でスキャン結果を確認する
- ソースから実行する: `python dlss_override_plus_v2.7.5.py`（Python 3.10+、`pip install PyQt6` が必要）
- 自分でビルドする（下記の手順参照）
- Windows Defender の例外に追加する（信頼する場合）

</details>

<details>
<summary><b>ドライバ側のオーバーライド（Preset K、MFG multiplier）はどうする？</b></summary>

それらは `ApplicationStorage.json` ではなくドライバプロファイルデータベースに保存されます。nvidiaProfileInspector を使い、以下の hex ID を参照してください：

| Hex ID | 設定 | 値 |
|---|---|---|
| `0x104D6667` | DLSS-MFG 固定フレーム生成数 | 0=N/A, 1=2x, 2=3x, 3=4x, 4=5x, 5=6x |
| `0x10562D0F` | DLSS-MFG 動的フレーム生成上限 | 0=N/A, 2=最大 2x, 3=3x, ..., 6=6x |
| `0x10E41DF3` | DLSS-SR 強制プリセット文字 | 5=E, 6=F, 0xA=J, 0x00FFFFFF=K (DLSS 4) |
| `0x10E41DF4` | DLSS-SR 全レベルを DLAA に強制 | 0=Off, 1=On |
| `0x10E41DF7` | DLSS-RR 強制レンダープリセット | プリセットセレクタ |

アプリ内の **Driver-side overrides (NPI)** ボタンで表を確認できます。

</details>

## 🛠️ ソースからビルドする

```bash
git clone https://github.com/innerthoughtgames/dlss-override-plus.git
cd dlss-override-plus
pip install PyQt6 pyinstaller

# 直接実行
python dlss_override_plus_v2.7.5.py

# または .exe をビルド
python -m PyInstaller --clean --noconfirm DLSS_Override_Editor.spec
# 出力先: dist/dlss_override_plus_v2.7.5.exe
```

## 🏗️ 仕組み（簡単）

NVIDIA App はゲーム毎の DLSS 状態を二つの同期されたファイルで管理しています：

1. **`ApplicationStorage.json`** — ライブ状態。検出済みゲームごとのエントリを保持し、ドライバ側の UI がこれを参照します。
2. **`fingerprint.db`** — クラウドシードの XML テンプレート。NVIDIA App がゲームを初めて検出したときの初期状態を生成するために使われます。

本ツールは両方をパッチして：
- 既存のゲームは即座にオーバーライド有効化
- 新しく検出されるゲームもオーバーライド済みで開始

その後、`ApplicationStorage.json` を読み取り専用にロックして NVIDIA App がクラウドからの同期で変更を上書きするのを防ぐオプションを提供します。

## 📂 プロジェクト構成

```
.
├── dlss_override_plus_v2.7.5.py # メインアプリ (PyQt6)
├── DLSS_Override_Editor.spec    # PyInstaller ビルド設定
├── COMO_USAR.html               # エンドユーザ向けチュートリアル（多言語）
├── README.md                    # このファイル（日本語）
├── LICENSE                      # MIT
├── itg.ico / itg.png            # アイコン
├── screenshot_app.png           # メイン UI のスクリーンショット
├── qr_bep20.png                 # 寄付用 QR — BSC/BEP20
├── qr_pix.png                   # 寄付用 QR — PIX
└── qr_paypal.png                 # 寄付用 QR — PayPal
```

## ☕ サポート

このソフトウェアはフリーで提供されます。継続的な開発を支援したい場合は任意の寄付を歓迎します。

### 💎 暗号通貨 — BNB Smart Chain (BEP20)

下記アドレスに BEP20 トークン（USDT/USDC/BUSD 等）で送金できます：

```
0x724ec14cbfabdf7bb07653bd73298ca1a4730ffb
```

<img src="qr_bep20.png" alt="BEP20 QR" width="140">

> ⚠️ **注意:** BSC / BEP20 ネットワークのみ受け付けます。通常のビットコイン（`bc1`, `1`, `3` で始まるアドレス）を送ると資金は失われます。BTC を送る場合は BTCB（BSC 上のラップド BTC）を使ってください。

### 🇧🇷 PIX（ブラジル国内、即時・手数料なし）

キー:

```
8cd6bf4a-6288-4535-a5fd-78dce11e3568
```

<img src="qr_pix.png" alt="PIX QR" width="140">

### 💸 PayPal（国際、クレカ対応）

[![Donate via PayPal](https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif)](https://www.paypal.com/donate/?business=47E2WRE9G99U2&currency_code=BRL)

<img src="qr_paypal.png" alt="PayPal QR" width="140">

## 🙏 クレジット

- **[Kaan Aldemir](https://github.com/kaanaldemir)** — 元プロジェクト [DLSS Override For All Games]
- **[JPersson77](https://gist.github.com/JPersson77/91a5c53af55104a2bfc5c9be32118203)** — `fingerprint.db` ミラーリングの PowerShell 先行事例
- **[Orbmu2k](https://github.com/Orbmu2k/nvidiaProfileInspector)** — nvidiaProfileInspector とドライバ側 hex ID の情報源
- **[emoose](https://github.com/emoose/DLSSTweaks)** — DLSSTweaks（DLL 側の調整レイヤー）
- **NVIDIA** — UI の実装（デフォルトを off にしている点など）に感謝

## 📄 ライセンス

[MIT](LICENSE) — ライセンス全文は `LICENSE` を参照してください。元著作権は Kaan Aldemir、修正と追加は © 2026 Inner Thought Games に帰属します。

---

<div align="center">

**Made with ☕ by [Inner Thought Games](https://github.com/innerthoughtgames)**

</div>

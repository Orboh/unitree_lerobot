# 学習済みオクラACTを実機G1上半身で実行する手順（unitree_lerobot eval_g1.py）

> 2026-06-11 実機検証済み。オクラ把持タスクで成功。

## 概要

HuggingFace の学習済み LeRobot ACT モデル `sotata/act-okura-pick-06102026` を、実機 Unitree G1 の上半身（腕＋右 Dex1 グリッパー）で動かしてオクラを把持するための手順。

| 項目 | 値 |
|---|---|
| ポリシー | `sotata/act-okura-pick-06102026` |
| データセット | `Orboh/okura-sub-lerobot` |
| state 次元 | 16（左右腕14 + 右 Dex1 グリッパー） |
| action 次元 | 16 |
| 画像入力 | 頭部 `cam_left_high` 480×640 |
| 周波数 | 30 fps |

**構成（2台）:**

```
NX（ロボット頭部） ── ZMQ :55555 ──> 推論PC（x86ラップトップ）
   D435i image_server                  conda env: unilerobot
                                       eval_g1.py → DDS → G1 arm_sdk
```

---

## 環境

- **推論PC:** x86 Linux ラップトップ
- **conda env:** `unilerobot`（Python 3.10）
- **NX:** D435i カメラ付き Jetson AGX Orin / NX（robot LAN: 192.168.123.x）
- **G1 IP:** `192.168.123.164`
- **推論PC の robot LAN NIC:** `enx6c1ff771dc67`

---

## 1. cyclonedds の正しい導入（初回のみ）

**pip wheel 同梱の libddsc 11.0.1 は rt/lowstate を黙殺する（受信ゼロ）ため、0.10.5 をソースビルドで入れ直す必要がある。**

```bash
conda activate unilerobot

# 既存の pip wheel 版を削除
pip uninstall -y cyclonedds

# ソースビルド版をインストール（$HOME/cyclonedds-install が CycloneDDS インストール先）
CYCLONEDDS_HOME=$HOME/cyclonedds-install \
  pip install --no-binary cyclonedds cyclonedds==0.10.5
```

> `unitree-sdk2py requires cyclonedds==0.10.2` という pip の警告が出るが無視してよい。
> 0.10.5 で動作確認済み。

---

## 2. NX でカメラサーバーを起動

NX に SSH して以下を実行する。

```bash
ssh <nx-user>@<nx-ip>

# teleimager がインストールされている場合
teleimager-server --rs

# または直接起動
python -m image_server.image_server --rs
```

頭部 D435i の映像が ZMQ ポート `:55555` で配信される。

---

## 3. ネットワーク/DDS の確認

推論PC で実施する。

```bash
# robot LAN NIC の確認（この NIC を ROBOT_INTERFACE に指定する）
ip link show enx6c1ff771dc67

# loopback に残骸の multicast ルートがある場合は削除
# （DDS discovery が loopback に吸われて G1 を検出できなくなる）
sudo ip route show | grep 224.0.0.0
sudo ip route del 224.0.0.0/4 dev lo   # 存在する場合のみ
```

> `unitree_sdk2py` は `CYCLONEDDS_URI` の設定を無視し NIC 未指定だと wifi を掴むため、
> `ROBOT_INTERFACE` で明示的に NIC を指定することが必須。

---

## 4. リモコンでロボットをモーション制御モードに

リモコンを使ってロボットを **Motion Control Mode（Movement Control / Locked Stance）** に入れる。
デバッグモードや吊り下げは不要。**自立した状態で実行する。**

---

## 5. eval_g1.py の実行

**必ずリポジトリ直下に `cd` してから実行する**（eval の URDF パスが CWD 相対）。

```bash
cd ~/act-okura/Orboh_unitree_lerobot

DEX1_RIGHT_ONLY=1 \
ROBOT_INTERFACE=enx6c1ff771dc67 \
PYTHONNOUSERSITE=1 \
PYTHONPATH=$PWD \
~/miniconda3/envs/unilerobot/bin/python \
  unitree_lerobot/eval_robot/eval_g1.py \
  --policy.path=sotata/act-okura-pick-06102026 \
  --repo_id=Orboh/okura-sub-lerobot \
  --root="" \
  --episodes=0 \
  --frequency=30 \
  --arm="G1_29" \
  --ee="dex1" \
  --motion=true \
  --visualization=false \
  --send_real_robot=true
```

### 各フラグの意味

| フラグ / 環境変数 | 意味 |
|---|---|
| `DEX1_RIGHT_ONLY=1` | 右 Dex1 のみ使用。左グリッパーの状態購読をスキップする |
| `ROBOT_INTERFACE=enx6c1ff771dc67` | DDS NIC を robot LAN の有線 NIC に固定する |
| `PYTHONNOUSERSITE=1` | `~/.local` の別バージョン cyclonedds 等の混入を防ぐ |
| `PYTHONPATH=$PWD` | リポジトリのモジュールを正しく解決する |
| `--ee=dex1` | 16次元アクション空間（右 Dex1 グリッパー込み） |
| `--motion=true` | `rt/arm_sdk` モード（上半身のみ制御。**下記参照**） |
| `--visualization=false` | rerun 不要 |
| `--send_real_robot=true` | 実機への DDS コマンド送信を有効化 |

### なぜ `--motion=true`（rt/arm_sdk）が必要か

`--motion` なし（rt/lowcmd 全身モード）だと、脚関節にも `kp_high` の保持司令が送られ、
床設置状態で脚が発振（振動）する。

`rt/arm_sdk` は Unitree 仕様で **LowCmd の index 12–28（腰＋腕）と 29（weight）のみ有効**。
脚（index 0–11）は無視されるため、脚はオンボードの自立制御が保持されたまま腕だけ ACT 制御できる。

---

## 6. 起動後の操作

```
起動 → "Enter 's'" を入力 → 初期姿勢へ移行 → 30 Hz ACT ループ開始
```

---

## 安全注意事項

- ロボットが自立した状態で腕が動く。周囲の人・物をクリアにすること。
- 転倒リスクあり。実行中は手元に e-stop（**L2 + B**）を用意すること。
- 初回は必ず `--send_real_robot=false` でドライランして動作を確認してから実機へ送ること。

---

## 適用済みのコード修正（未コミット差分）

このリポジトリには上流の `unitree_lerobot` から以下の修正を加えている（詳細は別途 Issue）。

| ファイル | 修正内容 |
|---|---|
| `eval_robot/eval_g1.py` | 新 ZMQ ImageClient API に整合 |
| `eval_robot/make_robot.py` | 単眼カメラ対応 |
| `eval_robot/robot_arm.py` | `ROBOT_INTERFACE` NIC ピン + 起動時に現在姿勢をホールド |
| `eval_robot/robot_hand_unitree.py` | `DEX1_RIGHT_ONLY` 対応 |

---

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| `rt/lowstate` の受信が 0 のまま起動しない | pip wheel 版 cyclonedds (libddsc 11.0.1) のバグ | 手順 1 の通り 0.10.5 をソースビルドで再インストール |
| G1 が検出されない（DDS discovery 失敗） | wifi NIC を掴んでいる、または loopback に multicast ルート残骸がある | `ROBOT_INTERFACE` に有線 NIC を指定、`sudo ip route del 224.0.0.0/4 dev lo` を実行 |
| 脚が振動・発振する | `--motion=false`（rt/lowcmd 全身モード）になっている | `--motion=true` を付けて再実行 |
| `ModuleNotFoundError` | `PYTHONPATH` または `PYTHONNOUSERSITE` が未設定 | `cd` でリポジトリ直下に移動し、コマンドをそのまま実行 |
| URDF パスが見つからない | CWD がリポジトリ直下でない | `cd ~/act-okura/Orboh_unitree_lerobot` を忘れずに |

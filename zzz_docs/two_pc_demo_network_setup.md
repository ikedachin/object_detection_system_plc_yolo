# 推論PC＋PLC代替PC デモ用ネットワーク構築手順

## 1. この手順の対象

この手順は、次の2台でデモを行う場合を対象とします。

- **推論PC**: Django、カメラ、YOLO推論、PLC監視を実行するPC
- **PLC代替PC**: `plc_test_server.py` を実行し、ブラウザからPLCビットを操作するPC

本リポジトリのダミーPLC通信は、実PLC用のFINS/UDPではなく **HTTP/TCP 8010番ポート**を使用します。推論PCはPLC代替PCの `D100.00` を既定で1秒ごとに読み取り、ONを検知すると検査を実行します。

> この手順ではプログラムを変更しません。各PCの `settings/plc_settings.yaml` とOS・ネットワーク機器だけを設定します。

## 2. 推奨構成

### 最もおすすめ: 小型Wi-Fiルーター＋有線LAN 2本

```mermaid
flowchart LR
    R["デモ用ルーター<br>192.168.50.1/24"]
    I["推論PC<br>192.168.50.10<br>Django :8000"]
    P["PLC代替PC<br>192.168.50.20<br>Dummy PLC :8010"]
    C["カメラ"]

    I ---|"有線LAN"| R
    P ---|"有線LAN"| R
    C ---|"USB等"| I
    I -->|"HTTP/TCP 8010<br>ビット読書き"| P
```

ルーターのWAN/INTERNETポートは接続しなくても構いません。2台を同じルーターのLANポートに接続するだけで、インターネットのない独立LANとして動作します。有線接続を優先すると、会場Wi-Fiの混雑、SSID変更、電波干渉の影響を避けられます。

必要なもの:

- 1Gbps対応Wi-Fiルーター 1台
- CAT5eまたはCAT6 LANケーブル 2本（予備をもう1本推奨）
- ルーターと2台のPCをまとめて給電できる電源タップ
- PCにLAN端子がない場合はUSB-LANアダプター

機種は高性能である必要はありません。次の条件を満たせば十分です。

- 1Gbps LANポートが2口以上ある
- DHCPアドレス予約、またはPC側での固定IPv4設定ができる
- 接続端末間の通信を許可できる
- ゲストネットワークやプライバシーセパレーターをOFFにできる

例として、Buffalo `WSR-1500AX2L` は1Gbps LANを3ポート、TP-Link `Archer AX23` は1Gbps LANを4ポート備え、後者はDHCPアドレス予約にも対応しています。

### 代替案

| 構成 | 向いている場面 | 注意点 |
|---|---|---|
| ルーター＋有線LAN | デモ本番、持ち運び、スマートフォン等も接続したい | 最も扱いやすく、おすすめ |
| 5ポートGigabitスイッチ＋有線LAN | 既に2台へ固定IPを設定できる | DHCPがないためIPをPC側で手動設定する |
| 2台をLANケーブルで直結 | 最小機材で机上デモを行う | 両PCへ固定IPが必須。Wi-Fi閲覧端末は追加できない |
| 2台ともWi-Fi | 配線できない場合 | 会場の電波状況に左右されるため本番の第一候補にはしない |

スイッチを使う場合は、設定不要の1Gbpsアンマネージスイッチで十分です。例としてTP-Link `TL-SG105` は1Gbps×5ポート、Auto-MDI/MDIX対応です。

## 3. IPアドレス設計

以下の値をデモ専用LANの標準値として使います。

| 機器 | IPv4アドレス | サブネットマスク | デフォルトゲートウェイ |
|---|---:|---:|---:|
| ルーター | `192.168.50.1` | `255.255.255.0` (`/24`) | なし |
| 推論PC | `192.168.50.10` | `255.255.255.0` | `192.168.50.1` |
| PLC代替PC | `192.168.50.20` | `255.255.255.0` | `192.168.50.1` |

DNSはインターネットへ接続しない場合は空欄で構いません。OSが空欄を許可しない場合はルーターの `192.168.50.1` を指定します。

### ルーター側の設定

1. LAN側IPを `192.168.50.1/24` にします。
2. DHCPを使う場合、配布範囲を例として `192.168.50.100`～`192.168.50.199` にします。
3. 推論PCとPLC代替PCには、PC側で上表の固定IPを設定します。あるいはルーターのDHCPアドレス予約で `.10` と `.20` を割り当てます。
4. `AP isolation`、`Client isolation`、`プライバシーセパレーター`、ゲストSSIDは使用しません。これらがONだとPC同士が通信できないことがあります。
5. Wi-Fiも使う場合は専用SSIDを作り、WPA2またはWPA3のパスワードを設定します。
6. 会場の既存LANにはつながず、WAN/INTERNETポートは空けておくのが安全です。

> PC側固定IPとDHCPアドレス予約は、どちらか一方で十分です。本番で確実なのはPC側固定IPです。

### 直結・スイッチのみの場合

ルーターがないため、両PCで次のように手動設定します。

- 推論PC: `192.168.50.10/24`
- PLC代替PC: `192.168.50.20/24`
- デフォルトゲートウェイ: 空欄
- DNS: 空欄

## 4. OSとファイアウォールの設定

### Windows

1. デモ用Ethernet接続のネットワークプロファイルを **プライベート** にします。
2. PLC代替PCで、プライベートネットワークからのTCP 8010番を許可します。
3. PLC代替PCから推論画面も開く場合だけ、推論PCでTCP 8000番も許可します。

管理者PowerShellで規則を追加する例:

```powershell
# PLC代替PCで実行
New-NetFirewallRule -DisplayName "Dummy PLC TCP 8010" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8010 -Profile Private

# 推論PCで実行（別PCから推論画面を見る場合のみ）
New-NetFirewallRule -DisplayName "YOLO Demo TCP 8000" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8000 -Profile Private
```

ファイアウォール全体を無効にする必要はありません。必要なポートだけをプライベートネットワークへ許可します。

### macOS

macOSファイアウォールの確認ダイアログが表示された場合は、PLC代替PCではPython/Uvicorn、推論PCではPython/Djangoの受信接続を許可します。ステルスモードではpingに応答しない場合があるため、pingだけで判断せず、後述のHTTP確認も行います。

### Linux

`ufw` を使用している場合の例:

```bash
# PLC代替PC
sudo ufw allow from 192.168.50.0/24 to any port 8010 proto tcp

# 推論PC（別PCから推論画面を見る場合のみ）
sudo ufw allow from 192.168.50.0/24 to any port 8000 proto tcp
```

## 5. リポジトリと依存関係の準備

### 推論PC

推論PCには本リポジトリ一式、カメラ、学習済みモデル、既存のプロジェクトDB・設定が必要です。

```bash
git clone https://github.com/ikedachin/object_detection_system_plc_yolo.git
cd object_detection_system_plc_yolo
uv sync
cd yolo_system
uv run python manage.py migrate
cd ..
```

推論PCはカメラとYOLOを使うため、本番前に手動の「確認」ボタンで正常に検査できるところまで準備しておきます。

### PLC代替PC

PLC代替PCにも、`plc_test_server.py` と同じ設定ファイルを使うためリポジトリ一式を置くのが簡単です。ダミーサーバーだけを使うので、カメラや学習済みモデルは不要です。

```bash
git clone https://github.com/ikedachin/object_detection_system_plc_yolo.git
cd object_detection_system_plc_yolo
uv sync
```

## 6. `plc_settings.yaml` の設定

両PCの `settings/plc_settings.yaml` で、監視ビットと結果ビットは同じ値にします。デモでは次の設定を使用します。

```yaml
plc:
  enabled: false

test_server:
  enabled: true
  host: "0.0.0.0"
  port: 8010
  base_url: "http://192.168.50.20:8010"
  timeout: 3.0

connection:
  host: "127.0.0.1"
  port: 8010
  plc_node: 1
  pc_node: 25
  timeout: 3.0

monitor:
  area: "D"
  word_address: 100
  bit: 0
  poll_interval_seconds: 1.0

result_signal:
  complete:
    area: "D"
    word_address: 200
    bit: 0
    on_value: 1
    reset_value: 0
  ok:
    area: "D"
    word_address: 200
    bit: 1
    ok_value: 1
    ng_value: 0
    reset_value: 0
  error:
    area: "D"
    word_address: 200
    bit: 2
    on_value: 1
    reset_value: 0
  reset_by_equipment: true

behavior:
  reset_value: 0
```

重要な点:

- `plc.enabled: false`: 実PLCのFINS通信を使わない設定です。
- `test_server.enabled: true`: 推論PCのPLC監視をHTTPダミーサーバーへ向けます。
- `host: "0.0.0.0"`: PLC代替PCのUvicornを全ネットワークインターフェースで待ち受けさせます。これを `127.0.0.1` のままにすると、推論PCから接続できません。
- `base_url`: **PLC代替PCの固定IP**を指定します。推論PCが実際の通信先として使うのはこの値です。
- `connection`: `plc.enabled: false` のため、今回のダミーPLCデモでは使用されません。
- 2台で `monitor` と `result_signal` が違うと、画面に出るビットと推論PCが監視するビットが一致しません。

## 7. 起動手順

### 7.1 配線とIP確認

1. ルーターの電源を入れます。
2. 推論PCとPLC代替PCをルーターの **LANポート**へ接続します。
3. 両PCのWi-Fiを一時的にOFFにすると、誤って会場Wi-Fi側へ通信する事故を防げます。
4. 各PCでIPアドレスが `.10` と `.20` になっていることを確認します。

IP確認コマンド:

```powershell
# Windows
ipconfig
```

```bash
# macOS/Linux
ifconfig
```

### 7.2 PLC代替PCを先に起動

リポジトリのルートで実行します。

```bash
uv run python plc_test_server.py
```

PLC代替PCのブラウザで次を開きます。

```text
http://127.0.0.1:8010/
```

初期表示が次の状態であることを確認します。

| 用途 | ビット | 初期値 |
|---|---:|---:|
| trigger | `D100.00` | `0` (OFF) |
| complete | `D200.00` | `1` (ON) |
| ok | `D200.01` | `0` (OFF) |
| error | `D200.02` | `0` (OFF) |

### 7.3 推論PCからダミーPLCへ疎通確認

```powershell
# Windows PowerShell
Test-NetConnection 192.168.50.20 -Port 8010
Invoke-RestMethod http://192.168.50.20:8010/api/bits
```

```bash
# macOS/Linux
ping -c 4 192.168.50.20
curl http://192.168.50.20:8010/api/bits
```

`/api/bits` がJSONを返せば、デモに必要な通信は成立しています。pingが失敗してもHTTPが成功する場合は問題ありません。

### 7.4 推論PCを起動

推論PCのリポジトリルートで実行します。

```bash
# 推論PCだけで画面を見る場合
uv run python start.py
```

PLC代替PCや別端末から推論画面も見る場合:

```bash
uv run python start.py --host 0.0.0.0 --no-browser
```

推論PCで開くURL:

```text
http://127.0.0.1:8000/checker/
```

別PCから開くURL:

```text
http://192.168.50.10:8000/checker/
```

`start.py` が起動するDjango `runserver` の中でPLC監視スレッドも自動起動します。通常のデモでは、別途 `run_plc_monitor` を起動しません。

## 8. デモ実施手順

1. 推論PCのchecker画面で使用プロジェクト、設定、学習済みモデルを選択します。
2. 手動の確認ボタンで、カメラ撮影・推論・画面表示が正常なことを確認します。
3. PLC代替PCで `http://127.0.0.1:8010/` を表示します。
4. ビットが `trigger=0, complete=1, ok=0, error=0` のReady状態であることを確認します。
5. `D100.00 Trigger ON` を押します。
6. 推論PCが最大でおおむね1秒後にトリガーを検知し、撮影と推論を行います。
7. 推論PCのchecker画面へ結果画像とOK/NGが表示されることを確認します。
8. PLC代替PCの画面をReloadし、結果ビットを確認します。
9. 次のデモ前に `Result Reset` を押し、Ready状態へ戻します。

現在の実装における結果ビット:

| 状態 | trigger | complete | ok | error |
|---|---:|---:|---:|---:|
| Ready | 0 | 1 | 0 | 0 |
| 推論中 | 0 | 0 | 0 | 0 |
| 判定OK後 | 0 | 0 | 1 | 0 |
| 判定NG後 | 0 | 1 | 0 | 1 |
| 処理エラー後 | 0 | 1 | 0 | 1 |

> 判定OK後は `complete=0` なので、そのままでは次のTriggerを受け付けません。必ず `Result Reset` でReady状態へ戻します。

## 9. 本番前チェックリスト

- [ ] ルーター、電源タップ、LANケーブル2本、予備ケーブルを用意した
- [ ] 推論PCが `192.168.50.10/24` になっている
- [ ] PLC代替PCが `192.168.50.20/24` になっている
- [ ] PC間分離機能・ゲストネットワークを使用していない
- [ ] PLC代替PCのTCP 8010番をファイアウォールで許可した
- [ ] 両PCの `plc_settings.yaml` のビット設定が一致している
- [ ] `plc.enabled: false`、`test_server.enabled: true` になっている
- [ ] `test_server.host: "0.0.0.0"` になっている
- [ ] `base_url: "http://192.168.50.20:8010"` になっている
- [ ] 推論PCから `http://192.168.50.20:8010/api/bits` を取得できる
- [ ] 推論PCの手動確認でカメラ・モデル・推論が動く
- [ ] PLC代替PCのTriggerで推論が開始される
- [ ] `Result Reset` 後に再度Triggerできる
- [ ] OSのスリープ、画面オフ、USB省電力を無効化した
- [ ] OSアップデートや自動再起動をデモ時間中は停止した
- [ ] リポジトリとモデルを両PCのローカルディスクへ保存し、インターネットなしで起動確認した

## 10. トラブルシュート

### 推論PCから `192.168.50.20:8010` に接続できない

確認順:

1. PLC代替PCで `http://127.0.0.1:8010/` が開くか
2. PLC代替PCの `host` が `0.0.0.0` か
3. 2台のIPが同じ `192.168.50.0/24` 内か
4. LANケーブルのリンクランプが点灯しているか
5. TCP 8010番がファイアウォールで許可されているか
6. ルーターの端末間分離機能がOFFか

### ダミーPLC画面は開くが、Triggerで推論されない

- 推論PC側の `test_server.enabled` が `true` か確認します。
- 推論PC側の `base_url` が `127.0.0.1` ではなく `http://192.168.50.20:8010` か確認します。
- Djangoを設定変更後に再起動します。
- 推論PCのログに `PLC monitor started: D100.00` があるか確認します。
- 手動確認が動作するか確認し、モデル・カメラ側の問題を切り分けます。

### Triggerボタンが `409` になる

Ready状態ではありません。`Result Reset` を押し、`trigger=0` かつ `complete=1` に戻してから再実行します。

### 結果は出るが、次のTriggerができない

判定OK後の `complete=0` は現在の実装どおりです。次のデモ前にPLC代替画面で `Result Reset` を押します。

### 推論PCの画面だけ更新されない

- checker画面を開いたままにし、ブラウザのタブがスリープしないようにします。
- ページを再読み込みし、WebSocketを再接続します。
- 手動確認で画面更新できるか確認します。
- デモではDjangoとPLC監視を同じ `start.py` から起動し、PLC監視を別プロセスで重複起動しません。

## 11. 機材情報・参考資料

- [TP-Link TL-SG105（1Gbps×5、Auto-MDI/MDIX、設定不要）](https://www.tp-link.com/jp/business-networking/unmanaged-switch/tl-sg105/)
- [TP-Link Archer AX23（Gigabit LAN×4、DHCPアドレス予約対応）](https://www.tp-link.com/jp/home-networking/wifi-router/archer-ax23/)
- [Buffalo WSR-1500AX2L（Gigabit LAN×3）](https://www.buffalo.jp/product/detail/wsr-1500ax2l.html)
- [Microsoft: Windows Firewallでアプリを許可する際の注意](https://support.microsoft.com/en-us/windows/security/firewall/risks-of-allowing-apps-through-windows-firewall)

## 12. 実PLCへ切り替える場合との違い

今回の「PLC代替PC」構成はHTTP/TCP 8010番です。将来オムロンPLC実機へ切り替える場合は、`plc.enabled: true`、`test_server.enabled: false` とし、`connection.host` をPLCのIPへ変更します。その場合はFINS/UDP 9600番、PLCノード番号、PCノード番号、PLC側のFINS設定を別途合わせる必要があります。ダミーPLCデモと実PLCデモでは通信方式が異なるため、設定を混在させないでください。

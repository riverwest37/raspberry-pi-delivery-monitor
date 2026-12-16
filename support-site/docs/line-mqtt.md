# 置き配イベントをMQTTからLINEへ通知する

**対象読者:** Raspberry Piで置き配監視を組み立て、LINE通知も自分で作りたい方  
**版:** 初版案・2026年12月  
**関連する既刊本:** 第16〜19章、第35章  
**目的:** カメラ側の判定プログラムを変更せず、確定イベントをMQTTで受け取り、別のRaspberry PiからLINEへ送る仕組みを一つずつ作る。

> このページは新規構築向けの手順案です。既設の通知サービスを再開する手順ではありません。稼働中の本番機で試す場合は、まずテスト専用アカウント・トピックで確認してください。

> **既にMosquittoやLINE通知が動いているPiでは、3.1〜3.2のインストール・設定変更・再起動を実行しないでください。** 特に、Mosquittoの設定ファイルを追加したりブローカーを再起動したりすると、既存の購読機器へ影響する場合があります。新しい試験用Piか、既存設定を確認したうえで用意した検証環境で行います。

> **著者の実機確認:** 置き配検出後のLINE通知と写真保存の連携を、著者の環境で確認しています。この確認は以下のサンプルコードをすべての環境で動作保証するものではありません。手順どおりに組み立てた後、ご自身の環境でMQTT受信とLINE送信を個別に確認してください。

## 1. 完成する仕組み

置き配監視Piは、荷物の検出・撤去が確定したときだけMQTTへイベントを送ります。別の通知Piでは、MosquittoブローカーとPythonのLINE通知プログラムを動かします。通知PiはMQTTを購読し、許可したイベントだけLINE Messaging APIへ送ります。

![置き配監視とLINE通知の構成図](images/topology.svg)

原本の実証構成では、カメラPiと通知Piを分け、通知Pi上でMosquittoとLINE通知プログラムを動かしています。通知プログラムがブローカーと同じPiにある場合、接続先は `127.0.0.1` です。通知プログラムも別Piに置く場合は、ブローカーPiのLAN内アドレスを指定します。

| 機器 | 主な役割 | このガイドでの呼び名 |
|---|---|---|
| Raspberry PiとUSBカメラ | 画像を判定し、確定イベントを送る | カメラPi |
| 別のRaspberry Pi | MQTTを中継し、LINE通知プログラムを動かす | 通知Pi |
| LINE Messaging API | LINE公式アカウントから利用者へPush送信 | LINE側 |

## 2. 先に確認すること

- カメラPiと通知Piが同じ家庭内LANにつながっている。
- 通知PiのLAN内アドレスをルーターのDHCP予約などで固定している。
- カメラPiの判定プログラムが、検出・撤去の確定イベントをMQTTへ送れる。
- LINE公式アカウント、Messaging APIチャネル、送信先User IDを用意できる。
- LINEのメッセージ利用状況に試験分の余裕がある。

このガイドでは例として、トピックを `security/entrance/delivery`、イベント名を `package_detected` と `package_removed` とします。実機の送信側・受信側でトピックとJSONの項目名を一致させてください。IPアドレス、User ID、パスワード、トークンは例の値を使わず、ご自身の環境に置き換えます。

## 3. まずMQTTの流れを確認する

LINEへ送る前に、MQTTだけを試します。これで「カメラPiからブローカーまで」と「ブローカーから購読側まで」をLINE APIと切り分けられます。

### 3.1 通知PiにMosquittoを用意する

通知Piの端末で実行します。

```bash
sudo apt update
sudo apt install -y mosquitto mosquitto-clients
sudo systemctl enable --now mosquitto
systemctl is-active mosquitto
```

`active` と表示されれば、ブローカーサービスは起動しています。LAN上の別Piから接続するには、認証付きの待受設定が必要です。家庭用ルーターで1883番ポートをインターネットへ転送しないでください。

### 3.2 LAN接続とユーザーを設定する

通知Piで、発行用と購読用のユーザーを別に作ります。最初のユーザー作成だけ `-c` を付けます。パスワードは対話入力し、コマンドに直接書かないでください。

```bash
sudo mosquitto_passwd -c /etc/mosquitto/passwd delivery_camera
sudo mosquitto_passwd /etc/mosquitto/passwd delivery_notifier
sudo chown root:mosquitto /etc/mosquitto/passwd
sudo chmod 640 /etc/mosquitto/passwd
sudo nano /etc/mosquitto/acl
```

`/etc/mosquitto/acl` に次を記入します。

```text
user delivery_camera
topic write security/entrance/delivery

user delivery_notifier
topic read security/entrance/delivery
```

次に通知Piで設定ファイルを作成します。

```bash
sudo nano /etc/mosquitto/conf.d/delivery.conf
```

以下を記入します。

```text
listener 1883
allow_anonymous false
password_file /etc/mosquitto/passwd
acl_file /etc/mosquitto/acl
```

保存後、通知Piで再起動と状態を確認します。

```bash
sudo systemctl restart mosquitto
systemctl is-active mosquitto
sudo journalctl -u mosquitto -n 20 --no-pager
```

LAN内のカメラPiから接続できることを次の試験で確認します。ディストリビューションやMosquittoの版によって初期設定が異なる場合があるため、エラー時はログとインストール済みバージョンを確認してください。

### 3.3 購読を開いてテストする

パスワードをコマンド履歴や画面に出さないよう、各Piで利用者のホームに権限600のMosquittoクライアント設定ファイルを作ります。通知Piで実行します。Mosquitto 2.xのクライアントは、標準の`~/.config/mosquitto_sub`を自動で読み込みます。

```bash
mkdir -p ~/.config
nano ~/.config/mosquitto_sub
```

設定ファイルへ次を記入します。`192.168.1.21`はブローカーPiの例です。別のIPを使う場合は置き換えます。`CHANGE_ME_SUB_PASSWORD`も実際のパスワードに置き換えてください。山括弧や説明文を残さないでください。

```text
-h 192.168.1.21
-p 1883
-u delivery_notifier
-P CHANGE_ME_SUB_PASSWORD
-t security/entrance/delivery
```

保存したら、通知Piで権限を制限して購読画面を開きます。

```bash
chmod 600 ~/.config/mosquitto_sub
mosquitto_sub -t security/entrance/delivery -v
```

同じように、カメラPi側でも発行用のクライアント設定ファイルを作ります。`-h`にはブローカーPiのIPアドレス、`-P`には発行ユーザーの実パスワードを記入し、説明文や山括弧は残しません。

```bash
mkdir -p ~/.config
nano ~/.config/mosquitto_pub
chmod 600 ~/.config/mosquitto_pub
```

発行用設定ファイルには、たとえば次を記入します。`CHANGE_ME_PUB_PASSWORD`は実際の値に置き換えます。

```text
-h 192.168.1.21
-p 1883
-u delivery_camera
-P CHANGE_ME_PUB_PASSWORD
```

`mosquitto_pub`も標準の`~/.config/mosquitto_pub`を自動で読み込みます。端末履歴にパスワードを残さず、設定ファイルを所有者だけが読める権限にします。

購読画面を開いたまま、カメラPiから検査用イベントを一つ発行します。datetimeは試験ごとに現在の日時へ置き換えます。

```bash
mosquitto_pub -t security/entrance/delivery -q 1 \
  -m '{"event":"package_detected","datetime":"2026-12-14T10:00:00","package_change":4.37}'
```

購読画面にトピック名とJSONが表示されたらMQTTの往復を確認できています。この段階ではLINE通知はまだ送られません。

## 4. LINE公式アカウントを準備する

LINE公式アカウントを作成し、Official Account ManagerからMessaging APIを有効にします。LINE Developers Consoleで該当チャネルを開き、次の二つを用意します。

- `LINE_USER_ID`：通知の送り先
- `LINE_CHANNEL_ACCESS_TOKEN`：Messaging APIの送信権限

この構成はPiからLINEへ送る一方向のPush通知です。利用者からのメッセージを受信しないため、Webhook受信用サーバーは使いません。送信先のLINEアカウントで対象の公式アカウントを友だち追加しておきます。

料金プランや送信上限は変わることがあります。試験の前にLINE Official Account Managerの利用状況を確認し、上限に達していたら実送信を行わず、MQTT受信とログまでを確認してください。繰り返し送信して試験しないでください。

## 5. Python通知プログラムを用意する

### 5.1 仮想環境とライブラリ

通知Piで実行します。

```bash
mkdir -p /home/pi/delivery_line
cd /home/pi/delivery_line
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install paho-mqtt requests python-dotenv
```

`requirements.txt` を作成します。

```text
paho-mqtt
requests
python-dotenv
```

実際の配布時には、サイトで確認済みのライブラリ版を固定したファイルを用意します。

### 5.2 秘密情報と接続先を設定する

通知Piで `/home/pi/delivery_line/.env` を作成します。実際の値を入力し、公開リポジトリへ登録しないでください。

```dotenv
MQTT_HOST=192.168.1.21
MQTT_PORT=1883
MQTT_USERNAME=delivery_notifier
MQTT_PASSWORD=ここに購読用パスワード
MQTT_TOPIC=security/entrance/delivery
LINE_USER_ID=Uここに実際のUserID
LINE_CHANNEL_ACCESS_TOKEN=ここに実際のToken
LINE_DRY_RUN=1
```

`MQTT_HOST` はブローカーPiのLAN内アドレスです。通知プログラムとブローカーが同じPiなら `127.0.0.1` にできます。秘密ファイルの権限を制限し、Git管理から除外します。

`LINE_DRY_RUN=1`の練習中はUser IDとTokenがなくてもプログラムを起動でき、送信予定文だけをログに表示します。LINEへ実送信する段階で、LINE Developers Consoleの実際の値を設定してください。

```bash
chmod 600 .env
printf '%s\n' '.env' '.last_event' 'venv/' '__pycache__/' >> .gitignore
ls -l .env
```

`cat .env` で秘密値を表示しないでください。確認時は権限と、必要なキーが設定済みかだけを見ます。

### 5.3 通知プログラム

次を `/home/pi/delivery_line/delivery_line_notifier.py` として保存します。この例は、指定された二つの確定イベントだけを扱い、候補イベントを無視します。`LINE_DRY_RUN=1` の間はLINEへ送信せず、送信予定の文面をログに出します。

```python
import json
import logging
import os
from pathlib import Path

import paho.mqtt.client as mqtt
import requests
from dotenv import load_dotenv

BASE_DIR = Path(__file__).resolve().parent
load_dotenv(BASE_DIR / ".env")

MQTT_HOST = os.environ["MQTT_HOST"]
MQTT_PORT = int(os.getenv("MQTT_PORT", "1883"))
MQTT_USERNAME = os.environ["MQTT_USERNAME"]
MQTT_PASSWORD = os.environ["MQTT_PASSWORD"]
MQTT_TOPIC = os.getenv("MQTT_TOPIC", "security/entrance/delivery")
LINE_DRY_RUN = os.getenv("LINE_DRY_RUN", "1") == "1"
LINE_USER_ID = os.getenv("LINE_USER_ID", "")
LINE_TOKEN = os.getenv("LINE_CHANNEL_ACCESS_TOKEN", "")
STATE_FILE = BASE_DIR / ".last_event"
LINE_URL = "https://api.line.me/v2/bot/message/push"

if not LINE_DRY_RUN and (not LINE_USER_ID or not LINE_TOKEN):
    raise SystemExit("LINE_DRY_RUN=0にはLINE_USER_IDとLINE_CHANNEL_ACCESS_TOKENが必要です")

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(message)s",
)


def event_key(data):
    return f"{data.get('event', '')}|{data.get('datetime', '')}"


def make_text(data):
    event = data.get("event")
    timestamp = str(data.get("datetime", "日時不明")).replace("T", " ")

    if event == "package_detected":
        title = "玄関に置き配を検出しました"
    elif event == "package_removed":
        title = "玄関の置き配が撤去されました"
    else:
        return None

    lines = [title, f"日時：{timestamp}"]
    change = data.get("package_change")
    if change is not None:
        lines.append(f"荷物変化率：{change}%")
    return "\n".join(lines)


def send_line(text):
    response = requests.post(
        LINE_URL,
        headers={"Authorization": f"Bearer {LINE_TOKEN}"},
        json={
            "to": LINE_USER_ID,
            "messages": [{"type": "text", "text": text}],
        },
        timeout=15,
    )
    response.raise_for_status()


def on_connect(client, userdata, flags, reason_code, properties):
    if reason_code != 0:
        logging.error("MQTT接続失敗: reason=%s", reason_code)
        return
    logging.info("MQTT接続OK: %s:%s", MQTT_HOST, MQTT_PORT)
    client.subscribe(MQTT_TOPIC, qos=1)
    logging.info("購読: %s", MQTT_TOPIC)


def on_message(client, userdata, message):
    # retainされた過去状態を、新しい出来事としてLINEへ送らない
    if message.retain:
        logging.info("保持イベントを通知せずスキップ")
        return

    try:
        data = json.loads(message.payload.decode("utf-8"))
    except (UnicodeDecodeError, json.JSONDecodeError):
        logging.warning("JSONを読み取れないためスキップ")
        return

    text = make_text(data)
    if text is None:
        logging.info("対象外イベントをスキップ: %s", data.get("event"))
        return

    key = event_key(data)
    if not data.get("datetime"):
        logging.warning("datetimeがないため通知せずスキップ")
        return
    if STATE_FILE.exists() and STATE_FILE.read_text(encoding="utf-8").strip() == key:
        logging.info("送信済みイベントをスキップ")
        return

    if LINE_DRY_RUN:
        logging.info("DRY RUN: LINE送信予定\n%s", text)
        return

    try:
        send_line(text)
    except requests.RequestException as error:
        status = getattr(getattr(error, "response", None), "status_code", None)
        # トークン、User ID、認証ヘッダーはログへ出さない
        logging.error("LINE送信失敗: HTTP status=%s error=%s", status, type(error).__name__)
        return

    STATE_FILE.write_text(key, encoding="utf-8")
    logging.info("LINE送信成功: %s", data.get("event"))


client = mqtt.Client(
    callback_api_version=mqtt.CallbackAPIVersion.VERSION2,
    client_id="delivery-line-notifier",
)
client.username_pw_set(MQTT_USERNAME, MQTT_PASSWORD)
client.on_connect = on_connect
client.on_message = on_message
client.reconnect_delay_set(min_delay=2, max_delay=60)
client.connect(MQTT_HOST, MQTT_PORT, keepalive=60)
client.loop_forever(retry_first_connection=True)
```

このサンプルは学習用の最小例です。保持イベントはスキップし、LINE送信に成功した直近一件のイベントキーを記録します。これは簡易的な重複抑止で、履歴全体の重複排除や送信失敗後の再試行キューではありません。`LINE_DRY_RUN=1`ではLINEへ送信されず、送信済み状態も記録されません。MQTTテストで文面と対象外イベントの動作を確かめ、送信先・配信数を確認してから実送信へ進みます。

## 6. 段階別の確認

### A. MQTT受信だけを確認する

1. 通知Piで購読ログを開く。
2. カメラPiから検査用イベントを発行する。
3. 同じtopicとJSONが表示されることを確認する。
4. LINEの通知数が増えていないことを確認する。

### B. Python側の処理を確認する

```bash
cd /home/pi/delivery_line
source venv/bin/activate
python delivery_line_notifier.py
```

別端末から以下の3種類を送ります。

- `package_detected`：DRY RUNの送信予定文が出る。
- `package_removed`：撤去の送信予定文が出る。
- `checking`：LINE送信予定にならず、対象外として記録される。

`LINE_DRY_RUN=1`では送信済み記録を作らないため、同じテストを繰り返すと毎回DRY RUNログが出ます。実送信時の簡易重複防止は、最後に成功した一件のイベントキーを使います。複数イベントをまたいだ重複を完全に防ぐ仕組みではありません。

### C. LINEへ少数回だけ送る

1. LINE Official Account Managerで利用状況と残り通数を確認する。
2. `.env` の `LINE_DRY_RUN=0` に変更する。
3. `package_detected` の模擬イベントを一回だけ発行する。
4. スマートフォンに一通届き、ログにHTTPエラーではなく送信成功が記録されることを確認する。
5. 必要なら別のdatetimeで撤去イベントを一度だけ確認する。
6. 試験終了後は `.env` を `LINE_DRY_RUN=1` に戻す。

HTTP 429などの送信エラーが出た場合、繰り返しイベントを発行せず、まずアカウントの利用状況、API応答、ログ時刻を確認します。既存の通知サービスを試験目的で起動しないでください。

## 7. systemdで常時起動する

手動実行でMQTT受信とLINEテストが確認できてから、通知Piにサービス設定を作ります。

```bash
sudo nano /etc/systemd/system/delivery-line-notifier.service
```

```ini
[Unit]
Description=Delivery MQTT to LINE Notifier
After=network-online.target mosquitto.service
Wants=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/delivery_line
ExecStart=/home/pi/delivery_line/venv/bin/python /home/pi/delivery_line/delivery_line_notifier.py
Restart=on-failure
RestartSec=10

[Install]
WantedBy=multi-user.target
```

設定を読み込み、まずは起動せず状態を確認します。実送信を無効にした状態で初回起動してください。

```bash
sudo systemctl daemon-reload
sudo systemctl start delivery-line-notifier.service
systemctl status delivery-line-notifier.service --no-pager -l
sudo journalctl -u delivery-line-notifier.service -n 30 --no-pager
```

確認後に自動起動を有効にする場合は、次を実行します。

```bash
sudo systemctl enable delivery-line-notifier.service
systemctl is-enabled delivery-line-notifier.service
```

停止するときは通知Piで実行します。

```bash
sudo systemctl disable --now delivery-line-notifier.service
systemctl is-active delivery-line-notifier.service
systemctl is-enabled delivery-line-notifier.service
```

## 8. 症状から確認する

| 症状 | 確認順 |
|---|---|
| カメラPiからブローカーへ届かない | ブローカーのIP、LAN接続、Mosquitto状態、認証ユーザー、ACL、topic |
| MQTTには届くがPythonログが出ない | `.env`のtopic、Python仮想環境、JSON形式、購読ログ |
| DRY RUNは出るがLINEが来ない | LINE_DRY_RUN、公式アカウントの友だち追加、User ID、Token、API status |
| HTTP 401 | Tokenの種類・失効・設定先を確認。Token値は表示しない |
| HTTP 429 | 送信を止め、利用状況・上限・API応答を確認。イベントを連打しない |
| 同じ通知が二度届く | MQTT QoS、イベントdatetime、保存状態、複数通知プログラムの起動を確認 |
| 再起動後に古い通知が届く | retainedメッセージと初回処理を確認 |
| サービスが起動しない | `systemctl status`と`journalctl`、Pythonの依存関係、`.env`権限を確認 |

## 9. セキュリティと運用上の注意

- MQTTの1883番ポートをルーターでインターネットへ公開しない。
- LAN内でも匿名接続を許可せず、発行用と購読用のアカウントを分ける。
- LINEトークン、User ID、MQTTパスワードをコード・GitHub・スクリーンショット・相談ログへ貼らない。
- `.env` とMosquittoパスワードファイルの読み取り権限を制限する。
- 通知対象は確定イベントのみにし、候補や判定途中をLINEへ送らない。
- 誤検出が疑われる場合はLINE送信を止めたまま、画像・判定ログ・MQTTイベントを先に確認する。
- 月間送信上限や料金条件は変わるため、導入時にLINE Official Account Managerの最新表示を確認する。

## 10. 既刊本・公式資料へのリンク

- 既刊本 第17章「LINE Messaging APIの認証」
- 既刊本 第18章「検出と撤去をLINEへ通知する」
- 既刊本 第19章「LINE通知の動作試験」
- 既刊本 第35章「症状別トラブル解決」
- [LINE Developers: Get started with the Messaging API](https://developers.line.biz/en/docs/messaging-api/getting-started/)
- [LINE Developers: Send messages](https://developers.line.biz/en/docs/messaging-api/sending-messages/)
- [LINE Developers: Get user IDs](https://developers.line.biz/en/docs/messaging-api/getting-user-ids/)
- [LINE Developers: Channel access token](https://developers.line.biz/en/docs/basics/channel-access-token/)
- [Eclipse Mosquitto: Authentication methods](https://mosquitto.org/documentation/authentication-methods/)
- [Eclipse Paho MQTT Python client](https://eclipse.dev/paho/files/paho.mqtt.python/html/)

## 公開前に確認すること

この教材を本番向け手順として公開する前に、サンプルコードを隔離したテスト用ブローカーとMessaging APIチャネルで動作確認し、MQTTの認証設定、Pythonの現行ライブラリ版、HTTPエラー・再起動・重複受信を再確認します。既存の通知サービスや本番トークンは使いません。

# 部品とOSの準備

既刊本第4〜5章に沿った準備ページです。まず置き配判定の最小構成を作ります。LINE、Dropbox、MQTTの機器は判定ができてから追加します。

> **既設Piをお使いの方へ:** 下のOS書き込みや仮想環境作成は新しく組み立てる場合の説明です。稼働中のPiでは、microSDを書き直したり既存の`venv`を作り直したりしないでください。

## 用意する部品

| 部品 | 既刊本の内容 | 補足 |
|---|---|---|
| Raspberry Pi | 標準例はPi 4 Model B 2GB。著者の実証機はPi 5 | すでに対応Piをお持ちなら、先に手持ちの機器で確認 |
| 電源 | Piのモデルに合った定格品 | 電圧不足はカメラ切断や保存失敗の原因 |
| microSDカード | 32GB以上を出発点にする | OS、環境、基準画像、イベント写真、ログを保存 |
| USBカメラ | UVC対応、640×480程度、固定できるもの | 実証機の例はWCM USB WEB CAM |
| カメラ固定具 | 壁・天井などに固定できるもの | 動かないことが画像判定の前提 |
| LAN接続 | Wi-Fiまたは有線LAN | SSH接続と後のMQTTに使用 |

**基本構成にGPIO配線はありません。** カメラはPiのUSBポートへ接続します。Piには適合する電源を接続します。Pico WとLEDは書籍第28〜29章の追加機能で、置き配判定の最初の動作確認には不要です。

![カメラPi・MQTT・LINE構成](images/topology.svg)

## Raspberry Pi OSを書き込む前の注意

WindowsのRaspberry Pi ImagerでmicroSDカードへOSを書き込むと、そのカードの既存データは消去されます。対象カードに必要な写真や文書がないことを確認してから実行してください。書き込み操作はWindows側、以後のLinuxコマンドはPi側で行います。

書籍第5章ではRaspberry Pi OS 64-bit、地域`JP`・時刻`Asia/Tokyo`、SSH有効を基本にしています。SSH接続用ユーザー名は書籍の例では`pi`です。現在のOSでは初期設定画面や選択肢の表示が異なる場合があります。

## ネットワークとSSHを確認する

Pi本体の画面またはSSH接続後のPi端末で、次を実行します。

```bash
hostname
hostname -I
```

`hostname -I`に表示されるIPアドレスを記録します。長期運用する場合は、ルーターのDHCP予約で同じアドレスを割り当てます。PiへIPアドレスを手入力する方法ではなく、書籍の例ではルーター側で予約します。

Windows PowerShellからSSH接続する例：

```powershell
ssh pi@192.168.1.20
```

`192.168.1.20`は本書のカメラPiの例です。自分のPiのIPアドレスへ置き換えます。初回接続で確認が出たときは接続先を確かめてから進めます。パスワード入力中は文字が表示されません。

PowerShellとPi端末の見分け方、ファイルの送受信は[WindowsとPiの操作](terminal-basics.md)を参照してください。

## Python環境を分ける

Pi端末で、置き配監視専用のフォルダーと仮想環境を使います。OS全体へ`sudo pip`でライブラリを入れないでください。

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip
mkdir -p /home/pi/delivery_monitor
cd /home/pi/delivery_monitor
python3 -m venv venv
source venv/bin/activate
python -m pip install --upgrade pip
pip install numpy opencv-python-headless
```

仮想環境が有効になると、端末の行頭に`(venv)`が表示されます。以後、置き配監視のPython作業ではこの環境を使います。

ライブラリを読み込めるか確認します。

```bash
python -c "import cv2, numpy; print('OpenCV', cv2.__version__); print('NumPy', numpy.__version__)"
```

OpenCVとNumPyの版が2行表示されれば、Pythonから読み込めています。版番号は環境によって異なります。

## この段階の完了確認

- Raspberry Pi OSが起動し、家庭内LANへ接続している。
- Piのホスト名とIPアドレスを記録した。
- Windows PowerShellからSSH接続できる。
- 置き配監視専用の`venv`が作られている。
- USBカメラと固定具が用意できた。

次は[カメラと基準画像](camera-reference.md)へ進みます。

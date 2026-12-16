# カメラと基準画像

既刊本第6〜7章に沿って、まずUSBカメラから写真を取得し、荷物のない玄関を比較基準として保存します。カメラを固定してから画像を撮ります。

## 1. カメラの接続と識別

USBカメラをPiのUSBポートへ接続します。Pi端末で次を実行します。

```bash
lsusb
ls -l /dev/video*
ls -l /dev/v4l/by-id/ 2>/dev/null
```

`/dev/video0`などが表示されます。番号は起動ごとに変わることがあるため、長期運用では`/dev/v4l/by-id/`に表示される機器名付きパスを使う方法もあります。

## 2. 1枚撮影するテストコード

Pi端末で監視用フォルダーへ移動し、仮想環境を有効にします。

```bash
cd /home/pi/delivery_monitor
source venv/bin/activate
mkdir -p test
nano camera_test.py
```

`(venv)`が行頭に出なければ、先に[部品とOSの準備](parts-setup.md)の仮想環境作成を確認します。`No module named cv2`と出た場合は、venvを有効にしたまま`pip install opencv-python-headless`を実行します。

エディターが開いたら、次のコードを貼り付けます。保存は`Ctrl+O`、Enter、終了は`Ctrl+X`です。

```python
from pathlib import Path
import cv2

device = "/dev/video0"
save_path = Path("test/camera_test.jpg")
save_path.parent.mkdir(parents=True, exist_ok=True)

cap = cv2.VideoCapture(device, cv2.CAP_V4L2)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)
cap.set(cv2.CAP_PROP_FPS, 10)

ok = False
frame = None
for _ in range(10):
    ok, frame = cap.read()
cap.release()

if not ok or frame is None:
    raise SystemExit("画像を取得できません。カメラ番号とUSB接続を確認してください")

cv2.imwrite(str(save_path), frame)
height, width = frame.shape[:2]
print(f"保存: {save_path} サイズ: {width}x{height}")
```

実行します。

```bash
python camera_test.py
file test/camera_test.jpg
```

`保存: test/camera_test.jpg サイズ: 640x480`が表示され、ファイルが作られたら撮影できています。写真はSCPでWindowsのDownloadsへコピーして、構図・ピント・明るさを目視します。

Windows PowerShellから画像を取り出す例です。PowerShellで実行し、Piの端末では実行しません。

```powershell
scp pi@192.168.1.20:/home/pi/delivery_monitor/test/camera_test.jpg "$env:USERPROFILE\Downloads\"
```

## 3. カメラを固定する

荷物を置く床、扉の動く範囲、人の通り道が同じ画面に入る位置へ固定します。仮止めのまま基準画像を撮らないでください。カメラを動かすと比較の基準がずれ、荷物がなくても大きな変化になります。

既刊本の実証では天井側から床面を撮影し、荷物置き場と扉を画面内で分けています。別の玄関では設置位置を調整します。

## 4. 空の玄関を基準画像にする

荷物、靴、傘、人が荷物領域に入らない状態にして撮影します。扉は通常の閉位置、照明は記録したい条件にします。Pi端末で次を作ります。

```bash
nano empty_reference_test.py
```

```python
from pathlib import Path
import cv2

cap = cv2.VideoCapture("/dev/video0", cv2.CAP_V4L2)
cap.set(cv2.CAP_PROP_FRAME_WIDTH, 640)
cap.set(cv2.CAP_PROP_FRAME_HEIGHT, 480)

ok = False
frame = None
for _ in range(10):
    ok, frame = cap.read()
cap.release()

if not ok or frame is None:
    raise SystemExit("画像を取得できません")

path = Path("images/empty_reference_test.jpg")
path.parent.mkdir(parents=True, exist_ok=True)
cv2.imwrite(str(path), frame)
print("保存:", path)
```

```bash
python empty_reference_test.py
file images/empty_reference_test.jpg
```

`images/empty_reference_test.jpg`が作成され、開いた画像に荷物や人が写っていなければ基準画像として使えます。失敗時は次を確認します。

| 表示・状態 | まず確認すること |
|---|---|
| `画像を取得できません` | `/dev/video0`が正しいか、カメラが接続されているか |
| `No module named cv2` | `(venv)`が表示されているか、OpenCVをvenvへ入れたか |
| 写真が真っ暗・ぼけている | カメラのピント、照明、露出、固定位置 |

朝・夕方・雨天で見え方が大きく変わる場合は、荷物のない同じ画角の画像を条件別に用意します。書籍の照度値例はカメラ画像の平均画素値で、ルクスではありません。

## 完了確認

- カメラの映像が繰り返し取得できる。
- `camera_test.jpg`が640×480で保存される。
- 画角が決まり、カメラが固定されている。
- 基準画像に荷物や人が写っていない。
- 基準画像の撮影時刻、天候、照明を記録した。

次は[領域と置き配判定](regions-detection.md)へ進みます。

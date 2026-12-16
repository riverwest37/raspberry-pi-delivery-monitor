# 領域と置き配判定

既刊本第8〜14章の要点です。画像のどこを比較するかを決め、荷物・扉・動きを分けて測ります。座標は書籍の実証画像に対する例なので、別の玄関では枠を描いてから調整してください。

## 画像の座標

640×480画像は左上が`(0,0)`です。xは右へ、yは下へ増えます。領域は`(x1, y1, x2, y2)`の順で、左上と右下を指定します。

| 領域 | 書籍の実証値 | 役割 |
|---|---|---|
| 荷物 | `(430, 130, 610, 300)` | 荷物を置く床面の差を測る |
| 扉 | `(500, 0, 640, 170)` | 扉や人の大きな変化を見つける |
| 明るさ | `(100, 40, 400, 250)` | 荷物・扉の影響が少ない部分の明るさを測る |

この座標は別の玄関へそのまま転用しません。箱が枠内に入り、通路や扉が荷物領域へ入りすぎないよう、原本第8章の枠付き図と次の考え方で確認します。

## 領域枠を画像に描く例

Pi端末で`test/camera_test.jpg`を撮影済みであることを確認してから実行します。

```bash
nano draw_areas.py
```

```python
import cv2

image = cv2.imread("test/camera_test.jpg")
if image is None:
    raise SystemExit("test/camera_test.jpg がありません")

areas = {
    "PACKAGE": ((430, 130), (610, 300), (0, 180, 0)),
    "DOOR": ((500, 0), (640, 170), (0, 0, 255)),
    "LIGHT": ((100, 40), (400, 250), (255, 120, 0)),
}

for name, (p1, p2, color) in areas.items():
    cv2.rectangle(image, p1, p2, color, 2)
    cv2.putText(image, name, p1, cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)

cv2.imwrite("test/areas.jpg", image)
print("保存: test/areas.jpg")
```

```bash
python draw_areas.py
```

写真をWindowsへコピーし、枠の位置を見ます。数値だけで判断しません。変更するときはx1、y1、x2、y2を一つずつ変え、画像を作り直します。

## 変化率の計算

書籍第9章の比較例を、手元の画像で実行できる形にまとめました。基準画像と荷物画像を同じ640×480の画角で撮り、荷物が写る写真を`test/package_a.jpg`という名前にします。荷物写真を撮るには、荷物を置いてから`python camera_test.py`を実行し、保存された`test/camera_test.jpg`をコピーします。

```bash
cp test/camera_test.jpg test/package_a.jpg
nano compare_images.py
```

ファイルに次のコードを貼り付けます。

```python
from pathlib import Path
import cv2
import numpy as np

REFERENCE = "images/empty_reference_test.jpg"
CURRENT = "test/package_a.jpg"
PACKAGE_AREA = (430, 130, 610, 300)
PIXEL_DIFF_THRESHOLD = 25

def prepare(image, area):
    x1, y1, x2, y2 = area
    roi = image[y1:y2, x1:x2]
    gray = cv2.cvtColor(roi, cv2.COLOR_BGR2GRAY)
    return cv2.GaussianBlur(gray, (5, 5), 0)

reference = cv2.imread(REFERENCE)
current = cv2.imread(CURRENT)
if reference is None or current is None:
    raise SystemExit("画像ファイルを確認してください")

a = prepare(reference, PACKAGE_AREA)
b = prepare(current, PACKAGE_AREA)
diff = cv2.absdiff(a, b)
changed = diff >= PIXEL_DIFF_THRESHOLD
changed_pixels = int(np.count_nonzero(changed))
total_pixels = int(changed.size)
change_rate = changed_pixels / total_pixels * 100

Path("test").mkdir(exist_ok=True)
cv2.imwrite("test/difference.jpg", diff)
cv2.imwrite("test/changed_mask.jpg", changed.astype(np.uint8) * 255)

print("変化画素:", changed_pixels)
print("全画素:", total_pixels)
print(f"荷物変化率: {change_rate:.2f}%")
print("差分画像: test/difference.jpg")
print("変化マスク: test/changed_mask.jpg")
```

`nano`で保存するときは`Ctrl+O`、Enter、終了は`Ctrl+X`です。

保存後にPi端末で実行します。

```bash
source venv/bin/activate
python compare_images.py
```

### 期待する結果

`変化画素`、`全画素`、`荷物変化率`が表示され、差分画像と白黒の変化マスクが`test`フォルダーに保存されます。変化マスクの白い部分が荷物の位置に集まっているかを目で見ます。荷物なし画像どうしの比較では、変化率が小さくなるのが期待値です。

Windows PowerShellから差分画像を取り出す例：

```powershell
scp pi@192.168.1.20:/home/pi/delivery_monitor/test/changed_mask.jpg "$env:USERPROFILE\Downloads\"
```

### うまくいかないとき

| 表示・状態 | 確認すること |
|---|---|
| `画像ファイルを確認してください` | 基準画像と`test/package_a.jpg`の場所・名前 |
| `No module named numpy` | `(venv)`を有効にし、`pip install numpy`を実行 |
| 変化率が常に0% | 荷物写真が基準画像と同じでないか、保存画像を開いて確認 |
| 空の床でも変化マスクが広く白い | カメラが動いていないか、画角・明るさ・荷物領域を確認 |

この練習コードは変化率の仕組みを学ぶためのものです。稼働中の監視サービスのプログラムを置き換えるコードではありません。

書籍の練習値`PIXEL_DIFF_THRESHOLD=25`は、個々の画素の明るさ差を数える境界です。`PACKAGE_THRESHOLD=4.0`は、荷物領域全体に対する割合の境界です。別の意味の数値です。

## 書籍の実証しきい値と時間

| 設定 | 書籍の例 | 意味 |
|---|---:|---|
| `PACKAGE_THRESHOLD` | 4.0% | 荷物なしから検出候補へ |
| `REMOVAL_THRESHOLD` | 2.0% | 荷物ありから撤去候補へ |
| `DOOR_THRESHOLD` | 50.0% | 扉の大きな変化を検出 |
| `CONFIRM_DOOR_LIMIT` | 35.0% | 最終確認時の扉変化上限 |
| `MOTION_THRESHOLD` | 2.0% | 動きがある間は判定保留 |
| `STABLE_SECONDS` | 5秒 | 静止を確認 |
| `CONFIRM_SECONDS` | 20秒 | 最初の仮判定 |
| `RECHECK_WAIT_SECONDS` | 60秒 | 再判定までの待ち時間 |
| `RECHECK_CONFIRM_SECONDS` | 20秒 | 最終確認 |
| `REMOVAL_CONFIRM_SECONDS` | 20秒 | 撤去候補の継続確認 |

これらは書籍に記載された実証値です。現行Piの値と同じとは限りません。実機の調整前に、稼働中ファイルを確認し、値を一度に一つだけ変えてください。

## 判定の流れ

1. 扉または動きが大きい間は保留する。
2. 画面が落ち着いたら5秒静止を確認する。
3. 荷物変化率が4.0%以上で20秒続けば仮判定する。
4. 60秒待ってから20秒再確認する。
5. 荷物変化が残り、扉・明るさの条件も満たせば検出確定する。
6. 荷物ありの後、2.0%以下が20秒続いた場合に撤去確定する。

2〜4%の間では状態を維持する「ヒステリシス」を使い、荷物あり・なしが頻繁に入れ替わらないようにします。候補中はLINEやLEDを変更せず、確定時だけイベントを送ります。

## 正常時のログの見方

書籍の例では、検出まで次のような進行表示を確認します。

```text
STABILIZING 3/5s
CHECKING 12/20s
RECHECK WAIT 35/60s
RECHECK 18/20s
PACKAGE DETECTED 荷物=4.37%
MQTT送信 event=package_detected
```

実際の表示語や値はソフトウェア版によって異なります。`PACKAGE DETECTED`がなければ、検出確定とは判断しません。誤検出がある場合はしきい値を先に動かさず、画像、領域枠、扉・動きの値を確認します。

次は[自動起動](autostart.md)へ進みます。

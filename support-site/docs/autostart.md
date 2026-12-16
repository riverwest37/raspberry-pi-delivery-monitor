# 自動起動

既刊本第15章の要点です。手動起動でカメラと判定の動作を確認した後にsystemdへ登録します。設定例は本書の構成用です。既に稼働中のPiでは、サービスファイルを上書きせず、現在の内容とパスを先に確認してください。

## まず実行ファイルを確認する

Pi端末で、実際の起動ファイルと現在の状態を読み取ります。

```bash
systemctl show delivery-monitor.service -p ExecStart
systemctl status delivery-monitor.service --no-pager -l
```

`ExecStart`のPythonパスとファイル名が実ファイルに存在するか確認します。別名のバックアップを変更しても、稼働サービスには反映されません。

## Unit設定の例

既刊本で使う基本構成例です。`ExecStart`のプログラムパスは実際のファイル名に合わせます。

> **既存システムでは実行しないでください。** 次の登録手順は新しく作ったPi向けです。稼働中のPiに同名サービスがある場合、既存Unitを上書きせず、内容を調べるだけにします。

```ini
[Unit]
Description=Delivery Package Monitor V2
After=network-online.target delivery-camera.service
Wants=network-online.target delivery-camera.service

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/delivery_monitor
Environment=PYTHONUNBUFFERED=1
ExecStart=/home/pi/delivery_monitor/venv/bin/python /home/pi/delivery_monitor/delivery_monitor_v2.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

仮想環境のPythonを絶対パスで直接指定します。`source venv/bin/activate`を`ExecStart`に書きません。`WorkingDirectory`は画像など相対パスで保存する場所の基準です。

新規構築時はPi端末でUnitファイルを作成し、上の例を貼り付けます。

```bash
sudo nano /etc/systemd/system/delivery-monitor.service
```

`nano`で保存するときは`Ctrl+O`、Enter、終了は`Ctrl+X`です。登録前に構文を確認します。

```bash
sudo systemd-analyze verify /etc/systemd/system/delivery-monitor.service
```

エラーがなければ登録して起動します。

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now delivery-monitor.service
systemctl status delivery-monitor.service --no-pager -l
```

`active (running)`が出たらサービスは起動中です。その後、ログにカメラ取得や判定の通常状態が出ることも確認します。`failed`の場合は、設定を変え続けず、次のコマンドで直近の原因を確認します。

```bash
journalctl -u delivery-monitor.service -n 50 --no-pager -l
```

## サービスの状態を確認する

```bash
systemctl is-active delivery-camera.service
systemctl is-active delivery-monitor.service
journalctl -u delivery-monitor.service -n 30 --no-pager
```

自分の環境にないサービス名は表示されません。導入したものだけ確認します。`active`はプログラムが動作中という意味で、カメラ映像や検出が正常とは限りません。ログと最新画像も確認します。

Unitファイルを新規作成・修正した場合は、書籍第15章に従い`daemon-reload`後に有効化します。稼働中の本番Piでの変更は、バックアップと切り戻し手順を用意してから行います。

## 電源再投入の確認

監視範囲内に荷物がない状態で、再起動後にカメラと監視サービスが起動し、通常状態へ戻ることを確認します。起動直後は露出が安定するまで時間がかかる場合があります。状態確認だけで合格にせず、後日、荷物の設置と撤去も確認します。

## 保存容量も点検する

```bash
df -h /
du -sh /home/pi/delivery_monitor/images
sudo journalctl --disk-usage
```

写真とログは別々に増えます。写真の保存期間やDropbox転送後の扱いを決めてください。systemd journalの上限設定はログの対策であり、写真や他のアプリのデータを制限するものではありません。

# WindowsとPiの操作

既刊本第3章・第5章の補助ページです。**命令を入力する場所を間違えないこと**が大切です。画面左のプロンプトを見てからコマンドを入力してください。

## 画面の見分け方

| 画面の先頭 | いま入力する場所 | 使う主な命令 |
|---|---|---|
| `PS C:\Users\...>` | Windows PowerShell | `ssh`、`scp`、Windows側のファイル操作 |
| `pi@raspberrypi:~ $` | Raspberry Piの端末 | `cd`、`python`、`systemctl`、`journalctl` |
| `(venv) pi@raspberrypi:... $` | PiのPython仮想環境 | `python`でカメラや判定用スクリプトを実行 |

PowerShellからPiへ接続します。

```powershell
ssh pi@192.168.1.20
```

接続後に`pi@raspberrypi:~ $`へ変わったらPiの端末です。Piから抜けてPowerShellへ戻るには、Pi端末で次を実行します。

```bash
exit
```

## パスワードを入力するとき

SSHやSCPがパスワードを求めたとき、入力中の文字や記号は画面に表示されません。入力してEnterを押します。誤って入力した場合は再入力します。パスワードをコマンド本文や公開チャットへ書かないでください。

## ファイルをWindowsからPiへ送る

`scp`でWindowsからPiへ送るときは、**Windows PowerShell**で実行します。先に、送るファイルがあるフォルダーへ移動します。

```powershell
cd "$env:USERPROFILE\Downloads\project-folder"
scp .\camera_test.py pi@192.168.1.20:/home/pi/delivery_monitor/
```

`project-folder`は実際のフォルダー名へ置き換えます。SCPの進捗が`100%`になれば、そのファイルの転送が完了しています。

## ファイルをPiからWindowsへ受け取る

受け取りも**Windows PowerShell**から開始します。Pi上のファイルを指定し、保存先にWindowsのDownloadsを指定します。

```powershell
scp pi@192.168.1.20:/home/pi/delivery_monitor/test/camera_test.jpg "$env:USERPROFILE\Downloads\"
```

転送後は、エクスプローラーでDownloadsを開いて写真を確認します。

## よくある取り違え

| 状況 | 原因 | 対応 |
|---|---|---|
| `stat local ... No such file or directory` | SCPを実行した端末にコピー元ファイルがない | Windowsのファイルを送るならPowerShellへ戻り、コピー元の場所へ移動 |
| Piで`scp .\file.py ...`を実行した | `.`はPi側の現在フォルダーを意味する | Windowsからの転送はPowerShellで実行 |
| `ssh`後にPowerShell用コマンドを入力した | 接続後はPi端末に切り替わっている | Piで`exit`を実行しPowerShellへ戻る |
| `Permission denied` | ユーザー名・パスワード・アクセス権を確認 | SSHユーザー名と接続先IPを確認 |

## 新規構築と稼働中Piを分ける

このサイトのOS書き込み、仮想環境作成、systemd登録は、**新しく組み立てる人向けの例**です。稼働中のPiで同じ操作を繰り返す必要はありません。既存システムの調査では、まず読み取りだけの状態確認コマンドを使い、プログラムやサービスの変更はバックアップと復元方法を確認してから行います。

次は[部品とOSの準備](parts-setup.md)に戻ります。

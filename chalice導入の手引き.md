## はじめに
本wikiでは、ローカル環境上にChaliceフレームワークを用いたプロジェクトの開発環境の構築手順について記載する<br>
また、AWS環境へのデプロイ等についても手順を記載する
```
chip：Chaliceの意味
西方教会で「聖杯」という意味があるそうです。
どういう思いを込めてフレームワークにこのような名前を付けたのか気になりますね。
```


## 手順目次
* PyCharmのインストール
* テンプレートプロジェクトの配置・展開
* 仮想環境の構築
* プロジェクトのローカル実行
* デバッグ
* AWS環境へのデプロイ
* AWS環境を用いた実行確認

## PyCharmのインストール
[こちら](https://www.jetbrains.com/ja-jp/pycharm/download/?section=windows)からPyCharm Community版をダウンロードし、インストールを行う<br>
- 以下、インストール時にデフォルト以外で設定した部分(参考)<br>
![image](https://github.com/user-attachments/assets/737d84b6-51fc-4dbe-a4a9-12fe935256d8)

また、初回起動時、VSCodeをインストールしていると一部の環境設定を引き継げる為、便利<br>
特に理由が無ければ、引継ぎ推奨<br>
![image](https://github.com/user-attachments/assets/5280c689-9a4d-4e40-9009-2630f0d6c394)
![image](https://github.com/user-attachments/assets/16a1aa3d-27f8-40c5-9a56-472a7de2a422)


## テンプレートプロジェクトの配置・展開
GitHub上からテンプレートプロジェクトをローカルにダウンロードする<br>
PyCharmを起動し、ダウンロードしたフォルダを選択する

## 仮想環境の構築
選択後、以下の様な画面が表示される<br>
特に変更せず、「OK」を選択<br>
![image](https://github.com/user-attachments/assets/9fda1ee9-cacc-4eeb-83d1-f96b8b27d4bd)

```
chip：仮想環境を使う理由について
pythonではプログラムの用途に合わせて特定のバージョンを使用したいシーン等がある。
その為、仮想環境を用意し、動かすプログラムに合わせた専用の環境を個々で用意する事が多い。
また、複数のプログラムを動かす際、環境を切り替えて実行するというシーンもある。

特にpythonは研究開発で用いるシーンが多く、
使用しているバージョンによって計算方法やその思想が異なる場合もある為、
実験内容に合わせて特定のバージョンを用いるというシーンが多い。

参考：https://www.python.jp/install/windows/venv.html
```


選択後、構築された仮想環境に対して、「requirements.txt」に記載されたパッケージをインストールする
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `python.exe -m pip install -r requirements.txt`
![image](https://github.com/user-attachments/assets/89d32a4e-3ce3-428e-a56f-c9572954ea36)

## プロジェクトのローカル実行
ここまでの作業でローカルでの実行環境が構築出来ている為、ローカルでAPIとして実行してみる
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `chalice local --stage local --port 8000`
- 「Serving on ……」に表示されたリンクを押下して以下の画面が表示されることを確認<br>
- 終了はコマンド等ではなく、単純にターミナルを閉じる形で対応
![image](https://github.com/user-attachments/assets/28d89f1f-1e77-40e8-ad52-f53cefe7214c)
- 一応、これで実行確認は出来ているのだが、実感が湧かない……
  - [こちら](https://github.com/Ito-Kazuki-CMS/chalice-template/wiki/API%E2%80%90Tester%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FAPI%E5%AE%9F%E8%A1%8C%E7%A2%BA%E8%AA%8D%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の記載を一例に他のAPIも含め、テスト可能

## デバッグ
PyCharmのメニューから「実行」→「プロセスにアタッチ」を選択し、実行したプロセスを選択する事で普段のデバッグと同じ様に可能<br>
参考：[https://qiita.com/akiraabe/items/5badd0e80b6d6efd950f](https://qiita.com/akiraabe/items/5badd0e80b6d6efd950f)

## AWS環境へのデプロイ
ローカルでの確認が出来た為、この後は成果物としてAWS環境上にデプロイし、動作確認を行う<br>
デプロイ等が可能なIAMユーザーを事前に用意しておくこと<br>

### アクセスキーの作成
- AWSコンソールからIAMにアクセス
- 用意したIAMユーザーを選択し、「セキュリティ認証情報」→「アクセスキーの作成」を選択
- 「コマンドラインインターフェイス」を選択し、「次へ」を選択
- 「説明タグ値」は任意のテキストを入力(未設定でもOK)
- アクセスキーとシークレットアクセスキーが発行されるので記録する
  - 「.csvファイルをダウンロード」でcsvファイルとして保存可能

### 認証情報の設定
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `aws configure`
- ターミナルに表示された内容に対し、以下で入力する
  - AWS Access Key ID [None]：csvファイルのAccess key IDを入力
  - Secret access key:csvファイルのSecret access keyを入力
  - Default region name [None]: ap-northeast-1
  - Default output format [None]:json

## はじめに
本wikiでは、ローカル環境上にChaliceフレームワークを用いたプロジェクトの開発環境の構築手順について記載する<br>
また、AWS環境へのデプロイ等についても手順を記載する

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


選択後、構築された仮想環境に対して、「requirements.txt」に記載されたパッケージをインストールする
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - python.exe -m pip install -r requirements.txt
![image](https://github.com/user-attachments/assets/89d32a4e-3ce3-428e-a56f-c9572954ea36)

## プロジェクトのローカル実行
ここまでの作業でローカルでの実行環境が構築出来ている
コマンド
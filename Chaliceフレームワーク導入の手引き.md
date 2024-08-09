## はじめに
本wikiでは、ローカル環境上にChaliceフレームワークを用いたプロジェクトの開発環境の構築手順について記載する<br>
また、AWS環境へのデプロイ等についても手順を記載する

## Chaliceとは？
AWSが提供しているサーバーレスアプリケーションを作成するフレームワーク<br>
PythonでLambdaを用いたサーバーレスアプリケーションを構築する際に用いられる

> [!TIP]
> **Chaliceの意味**<br>
> 西方教会で「聖杯」という意味があるそうです<br>
> どういう思いを込めてフレームワークにこのような名前を付けたのか気になりますね<br>

## 動作確認について
本手順はAWSの12か月間無料枠を利用した確認を前提とする<br>
その為、無料枠が適用されないユーザーで実施した際に課金が発生する可能性がある点は留意すること

## 手順目次
* PyCharmのインストール
* テンプレートプロジェクトの配置・展開
* インタープリターの設定・仮想環境の構築
* フォルダ構成について
* プロジェクトのローカル実行
* デバッグ
* AWS環境へのデプロイ
* AWS環境を用いた実行確認
* 参考サイト

## PyCharmのインストール
[こちら](https://www.jetbrains.com/ja-jp/pycharm/download/?section=windows)からPyCharm Community版をダウンロードし、インストールを行う<br>
- 以下、インストール時にデフォルト以外で設定した部分(参考)<br>
![image](https://github.com/user-attachments/assets/737d84b6-51fc-4dbe-a4a9-12fe935256d8)

また、初回起動時、VSCodeをインストールしていると一部の環境設定を引き継げる為、便利<br>
特に理由が無ければ、引継ぎ推奨<br>
![image](https://github.com/user-attachments/assets/5280c689-9a4d-4e40-9009-2630f0d6c394)
![image](https://github.com/user-attachments/assets/16a1aa3d-27f8-40c5-9a56-472a7de2a422)


## テンプレートプロジェクトの配置・展開
- 右上の「VCSから取得」を選択
- リポジトリURLを選択した状態でURLに以下を入力する
  - `https://github.com/Ito-Kazuki-CMS/chalice-template.git`
- ディレクトリはプロジェクトを格納したい任意の場所を選択すること

## インタープリターの設定・仮想環境の構築
- デフォルト設定の場合、右下に<インタープリターがありません>と表示されているので、それをクリック
  - 過去に設定した事がある場合は、その時に設定した内容が代わりに表示されているので留意
- 「新規インタープリターの追加」 → 「ローカルインタープリターの追加」を選択
- Virtualenv環境が選択された状態で以下の内容で入力する
  - 環境は「新規」を選択
  - 場所はプロジェクトを格納した任意の場所に空のディレクトリを作成し、選択する
  - その他はデフォルトのままでOK

> [!TIP]
> **仮想環境を使う理由について**<br>
> pythonではプログラムの用途に合わせて特定のバージョンを使用したいシーン等がある<br>
> その為、仮想環境を用意し、動かすプログラムに合わせた専用の環境を個々で用意する事が多い<br>
> また、複数のプログラムを動かす際、環境を切り替えて実行するというシーンもある<br>
> <br>
> 特にpythonは機械学習や研究開発で用いるシーンが多く、<br>
> 使用しているバージョンによって計算方法や採用されている基礎理論が異なる場合もある為、<br>
> 実験内容に合わせて特定のバージョンを用いるというシーンが多い<br>
> <br>
> 今回はPyCharmで仮想環境の構築や切り替えを自動的に行うが、<br>
> 手動での切り替え等、詳しい事が知りたい方は参考リンクを参照<br>
> <br>
> 参考：https://www.python.jp/install/windows/venv.html<br>



選択後、構築された仮想環境に対して、「requirements.txt」に記載されたパッケージをインストールする
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `python.exe -m pip install -r requirements.txt`

![image](https://github.com/user-attachments/assets/12b7e01b-7faa-4a09-90e6-6ca7dce54097)

## フォルダ構成について
ここまでの作業時点でのフォルダ構成について記載する<br>
chalice-template<br>
┠ chaliceApp/<br>
┃　┗ requirements.txt<br>
┠ chalice-api-test.json<br>
┠ README.md<br>
┗ requirements.txt　→　今回の手順ではこちらを使用<br>


## プロジェクトのローカル実行
ここまでの作業でローカルでの実行環境が構築出来ている為、ローカルでAPIとして実行してみる
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `cd chaliceApp`
  - `chalice local --stage local --port 8000`
- 「Serving on ……」に表示されたリンクを押下して以下の画面がブラウザに表示されることを確認<br>
![image](https://github.com/user-attachments/assets/53be3583-a34c-4b7d-ad50-799e03785be8)
![image](https://github.com/user-attachments/assets/28d89f1f-1e77-40e8-ad52-f53cefe7214c)
  - 終了はコマンド等ではなく、単純にターミナルを閉じる形で対応
- 一応、これで実行確認は出来ているのだが、実感が湧かない……
  - [こちら](https://github.com/Ito-Kazuki-CMS/chalice-template/wiki/API%E2%80%90Tester%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FAPI%E5%AE%9F%E8%A1%8C%E7%A2%BA%E8%AA%8D%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の記載を一例に他のAPIも含め、テスト可能

## デバッグ
- PyCharmのメニューから「実行」→「プロセスにアタッチ」を選択する
- 実行したプロセスを選択する事で普段のデバッグと同じ様に可能

参考：[AWS ChaliceをPyCharmでローカルデバッグ実行する](https://qiita.com/akiraabe/items/5badd0e80b6d6efd950f)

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

### デプロイの実施
- 画面左下 → 下から3つ目のターミナルを選択 → 以下のコマンドを入力し、実行
  - `chalice deploy --profile chalice`
  - 以下の様なメッセージがコンソールに出力出来ればOK
    - 表示されたリンクに飛ぶとAWS上に配置したAPIにアクセスし、その結果がブラウザに表示される
```
Creating deployment package.
Reusing existing deployment package.
Creating IAM role: chaliceApp-dev
Creating lambda function: chaliceApp-dev
Creating Rest API
Resources deployed:
  - Lambda ARN: arn:aws:lambda:ap-northeast-1:xxxxxxxxxxxx:function:chaliceApp-dev
  - Rest API URL: https://xxxxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/api/
```
### APIの動作確認
- [こちら](https://github.com/Ito-Kazuki-CMS/chalice-template/wiki/API%E2%80%90Tester%E3%82%92%E7%94%A8%E3%81%84%E3%81%9FAPI%E5%AE%9F%E8%A1%8C%E7%A2%BA%E8%AA%8D%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)の記載を一例に他のAPIも含め、テスト可能

### リソースの削除
- 不要となった際に以下のコマンドで削除する
  - `chalice delete --profile chalice`
  - 以下の様なメッセージがコンソールに出力出来ればOK
```
Deleting Rest API: xxxxxxxxxxxx
Deleting function: arn:aws:lambda:ap-northeast-1:xxxxxxxxxxxx:function:chaliceApp-dev
Deleting IAM role: chaliceApp-dev
```

> [!CAUTION]
> 残しておくと思わぬ課金が発生する場合がある為、不要なリソースの消し忘れには注意！


## 参考サイト
最後に、今回のwikiやテンプレートコードを作成する際に参考としたサイトを記載する
- [全プロジェクトで重宝されるイケてるREADMEを作成しよう！](https://qiita.com/shun198/items/c983c713452c041ef787)
  - Markdownはこちらの記事を参考に作成
- [PyCharmを日本語化](https://qiita.com/hirotakasengoku999/items/4a29c78153cc15699e43)
  - 今回はVSCodeの設定を引き継いた為、設定は不要だったが必要な場合はこちらを参照して設定を行う
- [サクッとChaliceでAPI作ってみた！(入門編)](https://www.cloudbuilders.jp/articles/2265/)
  - Chalice関係の情報についてはこちらを参照
- [爆速 API 開発を実現するサーバーレスアプリケーション開発向けフレームワーク](https://aws.amazon.com/jp/builders-flash/202003/chalice-api/)
  - AWS公式によるChalice紹介ページ
- [【Windows】AWS CLI のインストールと設定手順（Python＆pip使用）](https://qiita.com/C_HERO/items/711edd101ea79198bdfb)
  - AWS CLIについては、こちらの記事で単独でのインストールから詳細な手順が記載されている
  - 今回は仮想環境構築時にrequirements.txtを用いて一括インストールをしている為、詳細はこちらを参照
- [Windows に AWS CLI をインストールして資格情報を設定する](https://zenn.dev/longbridge/articles/800fd8c4e272aa)
  - pipを用いないインストール方法として、補足


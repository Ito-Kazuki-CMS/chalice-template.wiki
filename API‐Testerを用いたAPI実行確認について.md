## はじめに
本wikiでは、ブラウザの拡張機能であるAPI-Testerを用いたAPI実行確認の手順について記載する<br>
既にAPIを実行する環境で別の機能等を用いている場合は本手順による作業はスキップしても問題ない<br>
その為、本手順はあくまでも1つの手順として参考とすること<br>


## 拡張機能のインストール
[こちら](https://chrome.google.com/webstore/detail/talend-api-tester-free-ed/aejoelaoggembcahagimdiliamlcdmfm?hl=ja)から拡張機能をインストール<br>
インストールされた拡張機能を選択してブラウザ上で操作できる状態とする<br>
![image](https://github.com/user-attachments/assets/c6ab4c30-5f06-4b3d-af7d-9ccfa99b0577)


### 日本語化について
画面右上のユーザーアイコンから「API Tester settings」を選択<br>
「Language」を「日本語」に変更後、「Apply」を押下して適用する


## 拡張機能にテストデータをインポートする
[こちら](https://github.com/Ito-Kazuki-CMS/chalice-template/blob/main/chalice-api-test.json)のjsonファイルをダウンロードする<br>
左下のインポートから「API Testerリポジトリーをインポート」を選択し、ダウンロードしたファイルを選択する<br>
「ファイル」にチェックを入れてインポートを実行し、以下の様に6つのテストデータがインポートされていれば完了<br>
![image](https://github.com/user-attachments/assets/66e52591-4655-4135-9947-107ec94b90d0)


## ローカル環境での実行に対するテスト
- 前提：[こちらの作業](https://github.com/Ito-Kazuki-CMS/chalice-template/wiki/Chalice%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AF%E3%83%BC%E3%82%AF%E5%B0%8E%E5%85%A5%E3%81%AE%E6%89%8B%E5%BC%95%E3%81%8D#%E3%83%97%E3%83%AD%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%AE%E3%83%AD%E3%83%BC%E3%82%AB%E3%83%AB%E5%AE%9F%E8%A1%8C)まで実施してローカルで動作している状態であること
- 「@app.route('/') テスト」を選択する
- `http://127.0.0.1:8000`の部分を自身の環境に合わせる
  - 「Serving on ……」に表示されたリンクに置き換える形で編集を行う
  - 他のテストも同様に置き換えるが「/」以降は編集しないこと
- 「送信」ボタンを押下し、以下の様に200OKが返却されていれば成功<br>

![image](https://github.com/user-attachments/assets/c6c6f9a6-8daa-49df-9b9d-ff3db0430428)
- 他のAPIについても同様の箇所を同様の内容にて置き換える編集を行う事でテスト可能


## AWS環境での実行に対するテスト
- 前提：[こちらの作業](https://github.com/Ito-Kazuki-CMS/chalice-template/wiki/Chalice%E3%83%95%E3%83%AC%E3%83%BC%E3%83%A0%E3%83%AF%E3%83%BC%E3%82%AF%E5%B0%8E%E5%85%A5%E3%81%AE%E6%89%8B%E5%BC%95%E3%81%8D#%E3%83%87%E3%83%97%E3%83%AD%E3%82%A4%E3%81%AE%E5%AE%9F%E6%96%BD)まで実施してデプロイを完了していること
- 「@app.route('/') テスト」を選択する
- `http://127.0.0.1:8000/`の部分をコンソールに出力されたURLに置き換える
  - 例：`http://127.0.0.1:8000/`　→　`https://xxxxxxxxxxxx.execute-api.ap-northeast-1.amazonaws.com/api/`
- 「送信」ボタンを押下し、以下の様に200OKが返却されていれば成功<br>

![image](https://github.com/user-attachments/assets/91eb5a80-4917-4896-8b9e-bd4f2dbc6c6b)

- 他のAPIについても同様の箇所を同様の内容にて置き換える編集を行う事でテスト可能



## Dockerコンテナ構築手順

1. `git checkout support/ckan2.10` にてブランチを変更する
2. `ckanext-feedback`を`clone`する
3. `cd ckanext-feedback/development`にて、ディレクトリ移動する
4. `bash container_setup.sh`にて、コンテナを立ち上げる
5. `INFO  [ckan.cli.server] Running CKAN on http://0.0.0.0:5000`が表示され、CKANコンテナが立ち上がったことを確認する
6. `bash feedback_setup.sh`にて、`ckanext-feedback`をCKANへインストールする

※ `datapusher`は再起動を繰り返しますが、拡張機能へは影響しません。

## `config`設定手順

1. `ckanext-feedback`配下の`feedback_config_sample.json`を任意の設定に書き換える
2. CKANコンテナ上の`/srv/app`配下に`feedback_config.json`として配置する
3. CKANコンテナ内で`ckan feedback init`を実行し、CKANフィードバック機能の初期化を行う

## 新規ユーザーの作成手順

1. CKANのコンテナ内に入る(`docker exec`)
2. `ckan user add {ユーザー名}` を入力する
3. メールアドレスやパスワードを入力する

4. http://localhost:5000 に接続する
5. Organizationタグを押下する
6. 設定を行いたいOrganizationを押下する
7. 右上のManageを押下する
8. Membersタグを押下する
9. メンバーの追加とロールの設定を行う

## HTTPクエリによる利活用方法の検索

* 以下のような形で`Organization_id`をキーとして利活用方法をHTTPクエリで行うことが可能
`http://localhost:5000/utillization/search?owner_org=XXXXX`
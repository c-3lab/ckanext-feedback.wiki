## Dockerコンテナ構築手順

1. `ckanext-feedback`を`clone`する
2. `cd ckanext-feedback/development`にて、ディレクトリ移動する
3. `bash container_setup.sh`にて、コンテナを立ち上げる
4. `INFO  [ckan.cli.server] Running CKAN on http://0.0.0.0:5000`が表示され、CKANコンテナが立ち上がったことを確認する
5. `bash feedback_setup.sh`にて、`ckanext-feedback`をCKANへインストールする

※ `datapusher`は再起動を繰り返しますが、拡張機能へは影響しません。

## `config`設定手順

1. `ckanext-feedback`配下の`feedback_config_sample.json`を任意の設定に書き換える
2. CKANコンテナ上の`/srv/app`配下に`feedback_config.json`として配置する
3. CKANコンテナ内で`ckan feedback init`を実行し、CKANフィードバック機能の初期化を行う

## HTTPクエリによる利活用方法の検索

* 以下のような形で`Organization_id`をキーとして利活用方法をHTTPクエリで行うことが可能
`http://localhost:5000/utillization/search?owner_org=XXXXX`
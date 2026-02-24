# PyPI リリース手順

## ckanext-feedback mainブランチ

1. ローカルに`ckanext-feedback`をクローン
```
git clone
```
2. ディレクトリを移動
```
cd ckanext-feedback
```
3. ブランチを作成
```
git branch {任意のブランチ名}
```
4. ブランチ切り替え
```
git checkout {任意のブランチ名}
```
5. Python のバージョンを `3.10.13`に指定
```
pyenv local 3.10.13
```
6. パッケージのインストール
```
poetry install
```
7. `pyproject.toml` のバージョンを書き換える
```
# pyproject.toml 3行目
version = "X.X.X"
```
8. 翻訳ファイルの更新

```
poetry run poe babel-full
```

<!--
8. `.pot` ファイルを生成
```
poetry run poe babel-extract --version=$(python3 -c "import toml; print(toml.load('pyproject.toml')['tool']['poetry']['version'])")
```
9. `.po`ファイル(日本語)の作成
```
poetry run poe babel-update --locale ja
```
-->
 
9. `.po`ファイルで修正が必要な場合は修正を行う（通常、開発作業で変更済み。バージョンや生成日付の情報が差分に出る想定。）
10. `pyproject.toml` と `.po` ファイルの変更を `commit` し、リモートブランチへ `push
```
git add ckanext/feedback/i18n/ja/LC_MESSAGES/ckanext-feedback.po
git add pyproject.toml
git commit -m "{任意のコミットメッセージ}"
git push origin {任意のブランチ名}
```
11. PullRequestを作成し、マージ依頼

## GitHub におけるリリース

1. 上記、マージ後に`main`ブランチを最新化
```
git checkout main
git pull origin main
```
2. タグを作成
```
git tag vX.X.X
```
3. タグを `push`
```
git push origin vX.X.X
```
4. GitHub上でリリース
* `https://github.com/c-3lab/ckanext-feedback`>`Releases`>`Draft a new Release`
* `Choose a tag` から`vX.X.X` を選択
* `Generate release notes` をクリック
* `Set as the latest release` にチェックが入っていることを確認
* `Publish release` をクリック

## PyPI へのアップロード準備

1. 翻訳ファイルの生成
```
poetry run poe babel-full
```
<!-- 
1. `.mo`ファイルの作成
```
poetry run poe babel-compile
```
-->

2. 必要なパッケージのインストールorアップデート
```
python -m pip install --upgrade build
python -m pip install --upgrade twine
```
3. 配布用パッケージの生成
* `pyproject.toml`直下で以下のコマンドを実行
```
python -m build
```

## PyPIへのアップロード

1. 以下のURLからPyPIのページへ
`https://pypi.org/`
2. PyPIへログイン
3. APIトークンの発行
* `c3lab ▼`>`Account Settings`
* `API Tokens` セクションにある `Add API Token` をクリック
* `Token name` に `vX.X.X` を入力
* `Scope` は `Project: ckanext-feedback` を選択
* `create token` をクリック
* 発行されたトークンはメモしておく
4. PyPI へのアップロード
* `pyproject.toml`ファイル直下で以下のコマンドを実行
* APIトークンを求められるので、先ほどメモしたAPIトークンを貼り付ける
```
python -m twine upload dist/*
```
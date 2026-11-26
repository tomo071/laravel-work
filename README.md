# laravel-work

学習用カリキュラムで使う開発環境です。
Docker で、PHP と Laravel を動かすためのコンテナ（nginx・PHP 8.4・MySQL 8.0・phpMyAdmin）を起動します。
PHP の基礎（Lesson1）も Laravel（Laravel アプリケーション作成）も、この環境ひとつで学習できます。

## 使い方

```bash
git clone https://github.com/tomo071/laravel-work.git
cd laravel-work
docker compose up -d --build
```

Git をまだ入れていないときは、このページの「Code」→「Download ZIP」でダウンロードし、展開したフォルダの名前を `laravel-work` に変えて使います（Lesson0-1）。

起動したら http://localhost:8000/practice/ を開き、「環境構築に成功しました！」と表示されることを確認してください。

| URL | 内容 |
| --- | --- |
| http://localhost:8000/practice/ | PHP の練習（Lesson1）。`practice` フォルダの中のファイルが動く |
| http://localhost:8000 | Laravel で作ったアプリ（Laravel アプリケーション作成の第2回から） |
| http://localhost:8082 | phpMyAdmin（データベースの中身を見る） |

Laravel のプロジェクトは、Laravel アプリケーション作成の第2回で次のコマンドで作ります。

```bash
docker compose exec app composer create-project laravel/laravel .
```

## フォルダ

| 場所 | 内容 |
| --- | --- |
| `docker-compose.yml` | どんなコンテナを作るかの設定 |
| `php/Dockerfile` | app コンテナ（PHP・Composer）の設計図 |
| `nginx/default.conf` | web コンテナ（nginx）の設定 |
| `materials/style.css` | アプリの見た目（第4回で `src/public/css/` にコピーする） |
| `practice/` | PHP の練習（Lesson1）。`lesson1-1` のようなフォルダを作って、その中にファイルを置く |
| `src/` | Laravel のプロジェクト（第2回で作る。最初はありません） |

## 自分のリポジトリに push するとき

clone したままだと、送り先（origin）がこのリポジトリになっています。自分のリポジトリに送るときは、送り先を変えてください。

```bash
git remote set-url origin git@github.com:自分のユーザー名/リポジトリ名.git
git push -u origin main
```

## 困ったとき

- `port is already allocated` と出る：8000・8082・3307 番のポートを別のアプリが使っています。他の Docker の環境を止めてから起動してください。
- 作り直したいとき：`docker compose down -v` でコンテナとデータベースを消し、`src` フォルダの中を空にしてから、もう一度手順をやり直します。

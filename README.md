# laravel-work

「Laravel アプリケーション作成」カリキュラムで使う開発環境です。
Docker で、Laravel を動かすためのコンテナ（nginx・PHP 8.4・MySQL 8.0・phpMyAdmin）を起動します。

## 使い方

```bash
git clone https://github.com/tomo071/laravel-work.git
cd laravel-work
docker compose up -d --build
docker compose exec app composer create-project laravel/laravel .
```

この後の手順（.env の設定・migrate など）は、カリキュラムの第2回を見てください。

| URL | 内容 |
| --- | --- |
| http://localhost:8000 | 作ったアプリ |
| http://localhost:8082 | phpMyAdmin（データベースの中身を見る） |

## フォルダ

| 場所 | 内容 |
| --- | --- |
| `docker-compose.yml` | どんなコンテナを作るかの設定 |
| `php/Dockerfile` | app コンテナ（PHP・Composer）の設計図 |
| `nginx/default.conf` | web コンテナ（nginx）の設定 |
| `materials/style.css` | アプリの見た目（第4回で `src/public/css/` にコピーする） |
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

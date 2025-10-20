# phpMyAdmin for Local by Flywheel

Local by Flywheelで動作しているMySQLデータベースを管理するためのphpMyAdmin環境をDockerで提供します。

## アーキテクチャ

この構成では2つのコンテナを使用しています：
- **mysql-proxy**: `socat`を使用してUnixソケット接続をTCP接続に変換
- **phpmyadmin**: MySQLデータベースを管理するためのWebインターフェース

## 必要要件

- DockerとDocker Composeがインストールされていること
- Local by FlywheelのMySQLサービスが起動していること

## セットアップ

1. `.env.example`をコピーして`.env`ファイルを作成：
   ```bash
   cp .env.example .env
   ```

2. `.env`ファイルを開いて、Local by FlywheelのMySQLソケットパスを設定：
   ```bash
   MYSQL_SOCKET_PATH=/Users/YOUR_USERNAME/Library/Application Support/Local/run/SITE_ID/mysql/mysqld.sock
   ```

   ソケットパスの確認方法：
   - Local by Flywheelでサイトを選択
   - 「Database」タブを開く
   - 「Socket」の項目に表示されているパスをコピー

## MySQL接続情報

- **ユーザー名:** root
- **パスワード:** root
- **データベース:** local
- **ポート:** 3306 (mysql-proxyコンテナ経由)

## 使い方

### phpMyAdminの起動

```bash
docker compose up -d
```

### phpMyAdminへのアクセス

ブラウザで以下のURLにアクセスしてください：
```
http://localhost:8090
```

rootユーザーとして自動的にログインされます。

### phpMyAdminの停止

```bash
docker compose down
```

### ログの確認

全てのログを表示：
```bash
docker compose logs -f
```

phpMyAdminのログのみ表示：
```bash
docker compose logs -f phpmyadmin
```

mysql-proxyのログのみ表示：
```bash
docker compose logs -f mysql-proxy
```

## 注意事項

- phpMyAdminを起動する前に、Local by Flywheelが起動していることを確認してください
- mysql-proxyコンテナはパフォーマンス向上のためUnixソケット経由でMySQLに接続します
- コンテナは手動で停止するまで自動的に再起動されます
- Local by Flywheelを再起動してソケットパスが変更された場合は、`.env`ファイルの`MYSQL_SOCKET_PATH`を更新してください

## トラブルシューティング

MySQLに接続できない場合：
1. Local by Flywheelが起動していることを確認
2. `.env`ファイルが存在し、正しいソケットパスが設定されていることを確認
3. 指定されたパスにソケットファイルが存在することを確認：
   ```bash
   # .envファイルのパスを使用
   cat .env
   ls -la "ソケットパス"
   ```
4. mysql-proxyコンテナのログを確認：
   ```bash
   docker compose logs mysql-proxy
   ```
5. 両方のコンテナを再起動：
   ```bash
   docker compose restart
   ```

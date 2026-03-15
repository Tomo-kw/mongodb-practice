# mongodb-practice

MongoDB の基礎（NoSQLの特性、RDBMSとの違い、CRUD、Index、Aggregation）を
Docker + mongosh のCLIで最短学習した記録です。

## 最小セットアップ手順
```bash
# 1) MongoDB起動（Terminal）
docker run --name mongodb -p 27017:27017 -d mongo:8

# 2) mongoshに入る（Terminal）
docker exec -it mongodb mongosh

# 3) 学習用DBに切替（mongosh内）
use skillmap_db
```

注記:
- MongoDBは「table選択」ではなく「database切替（`use ...`）+ collection操作（`db.users...`）」で進める。

## このリポジトリで実施したこと
- DockerでMongoDB（`mongo:8`）を起動
- `mongosh` で CRUD を実行
- Index の作成と確認（`createIndex`, `getIndexes`, `explain`）
- Aggregation の最小例（`$group`, `$sum`）を実行

## 詳細メモ
- [mongodb-learning-memo.md](./mongodb-learning-memo.md)

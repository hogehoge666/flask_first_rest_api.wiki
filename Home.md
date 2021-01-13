# アイデア

## Frontend
- bootstrap

---

## proxy
- https
- 認証
- proxy、cache関連ヘッダの見直し

---

## app
- swagger
- waitressをuWSGIへ変更

---

## db
- mongo
- memcached

---

## Infra
- 機密情報の秘匿
  - docker-compose.ymlのMYSQL_ROOT_PASSWORD=mysecret
  - config.pyのSQLALCHEMY_DATABASE_URI = 'mysql+pymysql://root:mysecret@todoapi-db/todoitems'
- AWSでサービス起動
- Elastic IP
- ドメイン名とマップ
- k8s

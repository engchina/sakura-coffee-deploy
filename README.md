# sakura-coffee-deploy

日本語 Snowflake 講座「さくらコーヒー」第29章（Git 連携と CI/CD）で使う、**Snowflake から実行する SQL だけ** を置いた小さなリポジトリです。

- `deploy/mart_weekly_sales.sql`：`EXECUTE IMMEDIATE FROM` で実行するデプロイ用 SQL（Jinja テンプレート、変数 `env`）
- `ci/github-actions-deploy.yml`：GitHub Actions で自動デプロイする例（使うときは `.github/workflows/` にコピー）

講座本体：https://github.com/engchina/learn-snowflake

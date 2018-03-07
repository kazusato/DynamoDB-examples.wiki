# 基本操作
## ローカルDBへの接続
> aws dynamodb --endpoint-url http://localhost:8000

## CLIのエイリアス
いちいち打つのが面倒なので、.bashrcで↓のようにしておく（ddbl: DynamoDBLocalのつもり。打ちやすければ何でもよい）。
> alias ddbl='aws dynamodb --endpoint-url http://localhost:8000'

## テーブルの一覧取得
> aws dynamodb --endpoint-url http://localhost:8000 list-tables

## テーブルの詳細情報取得
> aws dynamodb --endpoint-url http://localhost:8000 describe-table --table-name Movies

## 単独データの取得
get-itemコマンドで実行できる。
> aws dynamodb --endpoint-url http://localhost:8000 get-item \
>  --endpoint-url http://localhost:8000 \
>  --table Movies \
>  --key-condition-expression "year = :year" \
>  --condition-attribute-values '{":year": {"N": "2008"}}'

## クエリー
取得したいカラムは--projection-expressionで指定する。
> aws dynamodb --endpoint-url http://localhost:8000 query \
>  --table Movies \
>  --projection-expression "#year, title" \
>  --expression-attribute-names '{"#year": "year"}' \
>  --key-condition-expression "#year = :yyyy" \
>  --expression-attribute-values '{":yyyy": {"N": "2008"}}'

### 全カラム取得
--projection-expressionを指定しなければ、全カラムが取得できる。
> aws dynamodb --endpoint-url http://localhost:8000 query \
>  --table Movies \
>  --expression-attribute-names '{"#year": "year"}' \
>  --key-condition-expression "#year = :yyyy" \
>  --expression-attribute-values '{":yyyy": {"N": "2008"}}'

### 予約語を条件指定に使う場合
カラム名の「year」はDynamoDBの予約語なので、そのままクエリーの条件指定に使うとエラーになる。
上の例で、--projection-expressionや--key-condition-expressionに#yearを指定しているのはそのため。



# ローカルDBへの接続
> aws dynamodb --endpoint-url http://localhost:8000

# エイリアス
いちいち打つのが面倒なので、↓のようにしておく（ddbl: DynamoDBLocalのつもり。打ちやすければ何でもよい）。
> alias ddbl='aws dynamodb --endpoint-url http://localhost:8000'

# テーブルの一覧取得
> aws dynamodb --endpoint-url http://localhost:8000 list-tables

# テーブルの詳細情報取得
> aws dynamodb --endpoint-url http://localhost:8000 describe-table --table-name Movies

# query
--projection-expressionを指定しなければ、全カラムが取得できる。
> aws dynamodb --endpoint-url http://localhost:8000 get-item \
>  --endpoint-url http://localhost:8000 \
>  --table Movies \
>  --key-condition-expression "year = :year" \
>  --condition-attribute-values '{":year": {"N": "2008"}}'



# 使用例

[構文仕様](syntax.md) の各機能を使った例です。
木は JsonML の形 `[tag, {attrs}, child...]` で書きます。

## 1. リテラル（JSON の上位互換）

```
{"name": "apple", "tags": ["fruit", "red"], "price": 120, "stock": null}
(1, "a")
(1,)
```

JSON として正しいものは、そのまま正しいプログラムです。
JsonLogic や JSON AST をそのまま貼り付けて読めます。

## 2. 設定ファイル（型注釈とアノテーション）

```
# データベースの接続設定
host: str = "localhost"  @(help="接続先ホスト")
port: int = 5432         @(help="ポート番号", env="DB_PORT")

@(deprecated=true, help="代わりに timeout_ms を使う")
timeout: float = 3.0

timeout_ms: int = 3000
```

```
["jsl:declare", {"name": "port", "type": "int",
                 "@meta": {"help": "ポート番号", "env": "DB_PORT"}}, 5432]
```

meta は評価に影響しません。ヘルプや環境変数の対応表を作るときに読み取ります。

## 3. 呼び出しとノード（XML との対応）

```
add(1, mul(2, 3), precision=2)
```

```
["add", {"precision": 2}, 1, ["mul", {}, 2, 3]]
```

```xml
<add precision="2">1<mul>2 3</mul></add>
```

## 4. ルールの式（JsonLogic との対応）

```
is_target = age >= 20 and country in ["JP", "US"]
```

```
["jsl:declare", {"name": "is_target"},
  ["jsl:and", {},
    ["jsl:ge", {}, ["jsl:var", {}, "age"], 20],
    ["jsl:in", {}, ["jsl:var", {}, "country"], ["JP", "US"]]]]
```

同じ演算子の連鎖は n 項にまとまります。

```
in_range = 1 <= score <= 100      # ["jsl:le", {}, 1, ["jsl:var", {}, "score"], 100]
ok = a and b and c                # ["jsl:and", {}, a, b, c]
```

JsonLogic 用の対応表に差し替えると、次のように出力できます。

```json
{"and": [{">=": [{"var": "age"}, 20]}, {"in": [{"var": "country"}, ["JP", "US"]]}]}
```

## 5. 属性アクセスとメソッド呼び出し

```
greeting = user.profile.greet("hi")
```

```
["jsl:declare", {"name": "greeting"},
  ["jsl:call", {},
    ["jsl:getattr", {}, ["jsl:getattr", {}, ["jsl:var", {}, "user"], "profile"], "greet"],
    "hi"]]
```

## 6. チェーン（クエリビルダー）

```
query = users
  |> where(quote(age >= 20))
  |> select("name", "email")
  |> order_by("name", desc=true)
  |> limit(10)
```

```
["jsl:declare", {"name": "query"},
  ["limit", {},
    ["order_by", {"desc": true},
      ["select", {}, ["where", {}, ["jsl:var", {}, "users"], ...], "name", "email"],
      "name"],
    10]]
```

`|>` は第1引数に差し込むだけなので、木はネストした呼び出しになります。
条件を quote しているので、`age >= 20` は真偽値ではなく木のまま `where` に渡ります。

## 7. ラムダと高階関数

```
prices = items |> map(i => i.price)
pairs = zip(xs, ys) |> map((x, y) => x * y)
```

引数の位置で複数の引数を持つラムダは、括弧で囲みます。

## 8. 関数定義

```
@(cache=true)
def total(items: list[Item], *, tax: float = 0.1) -> float {
    subtotal = items |> map(i => i.price) |> sum()
    subtotal * (1 + tax)
}

total(cart, tax=0.08)
```

`tax` は `*` より後ろにあるので、名前でだけ渡せます。

## 9. ノードは第一級の値

```
n = node("item", "りんご", node("price", 120), id="7", lang="ja")

n.tag                   # "item"
wrap(n)                 # 引数として渡す
copy = node(n.tag, ***n)    # 同じ tag、children、attrs で、新しいノードを作る
```

`node(tag, ...)` は、tag を文字列で指定してノードを作るリファレンス実装の関数です。
`item` にノード型のクラスを束縛しておけば、`item("りんご", id="7")` とも書けます。
定義されていない名前を呼ぶとエラーになります。

## 10. タプルの展開 `*`

```
a, b, _ = *[1, 2, 3]            # a=1, b=2, 3 は捨てる
first, *rest = *[1, 2, 3]       # first=1, rest=[2, 3]
*init, last = *[1, 2, 3]        # init=[1, 2], last=3
```

## 11. 辞書の展開 `**`

```
host, port = **{"host": "localhost", "port": 5432}     # キー名で束縛
host, **rest = **config                                 # rest に残りのキー
host, **_ = **config                                    # 残りのキーを捨てる
```

## 12. params の展開 `***`

```
p = params(1, 2, 3, key="k", x=0)

a, *c, key, **kw = ***p
# a=1, c=[2, 3], key="k", kw={"x": 0}
```

`*c` より後ろの `key` は、名前でだけ束縛されます。

## 13. ノードの展開 `****`

```
# <item id="7" lang="ja">りんご<price>120</price></item>
n = item("りんご", price(120), id="7", lang="ja")

tag, name, price_node, id, **attrs = ****n
# tag="item", name="りんご", price_node=<price>120</price>,
# id="7", attrs={"lang": "ja"}

_, *children, **_ = ****n       # tag と attrs を捨てて、children だけ取る
*children, **attrs = ***n       # *** なら tag は出てこない

"item", *children, **_ = ****n  # tag が "item" でなければ失敗する
```

## 14. 値型のノードとしての展開

```
tag, value = ****"x"            # tag="str", value="x"
tag, value = ****42             # tag="int", value=42
tag, *items = ****[1, 2]        # tag="list", items=[1, 2]
tag, **kv = ****{"a": 1}        # tag="dict", kv={"a": 1}

v = "x"
v.tag                           # "str"
v.value                         # "x"
```

値は「子が0個で、属性 `value` に値を持つノード」として見えます。
1行目の `value` は、位置ではなく属性 `value` から名前で束縛されています。

## 15. 呼び出し側での展開

```
args = params("SELECT 1", timeout=3)
execute(***args)                # execute("SELECT 1", timeout=3)

opts = {"desc": true}
order_by("name", **opts)        # order_by("name", desc=true)

to_jsonml(****n)                # to_jsonml("item", "りんご", <price>, id="7", lang="ja")
```

## 16. if

```
grade = if(score >= 80) { "A" } else if(score >= 60) { "B" } else { "C" }

if(debug) {
    print("debug mode")
}
```

`if` は値を返す関数です。選ばれなかったブロックは実行されません。

## 17. for

```
for(items) do { item => print(item.name) }

for(items) do {
    item => print(item.name)
} empty {
    print("商品がありません")
}
```

各要素を分解するときは、見方付きブロックで星を書きます。

```
for({"a": 1, "b": 2}) do *{ k, v => print(k, v) }      # dict の反復はペアを返す
for(users) do **{ name, age => print(name, age) }      # 各行の dict を列名で分解する
for(nodes) do ****{ _, *children, id, **_ => print(id) }
```

`for v in X` のような専用の構文はありません。書き方は `for(X) do { ... }` の1通りだけです。

## 18. 見方付きブロックによる要素ごとの分岐

```
for(nodes) do ****{
    "add", *_, **_ => print("加算")
    "mul", *_, **_ => print("乗算")
    _, *_, **_     => print("その他")
}

labels = nodes |> map() ****{
    "add", *_, **_ => "加算"
    _, *_, **_     => "その他"
}
```

ブロックの前の `****` は、各ノードを `****` で展開してから節に渡すことを表します（見方付きブロック）。
`for` や `map` は普通の関数のままです。

同じ分岐を変数に入れて使い回すときは、`do()` で式の位置にブロックを書きます。

```
classify = do() ****{
    "add", *_, **_ => "加算"
    "mul", *_, **_ => "乗算"
    _, *_, **_     => "その他"
}

labels = nodes |> map(classify)
for(nodes, do=classify)
```

## 19. match による評価器

```
def eval(n) {
    match(n) ****{
        "jsl:add", a, b => eval(a) + eval(b)
        "jsl:mul", a, b => eval(a) * eval(b)
        "int", value    => value
        _, *_, **_      => error("unknown node")
    }
}

eval(quote(1 + 2 * 3))          # 7
```

Visitor クラスに `visit_add`、`visit_mul` … とメソッドを並べる処理を、1つの式で書けます。
`1` のような値は `("int", value=1)` として節に渡ります。

## 20. quote と埋め込み

```
limit = 10
cond = quote(age >= 20 and rank <= unquote(limit))
# ["jsl:and", {},
#   ["jsl:ge", {}, ["jsl:var", {}, "age"], 20],
#   ["jsl:le", {}, ["jsl:var", {}, "rank"], 10]]

sql = to_sql(cond)              # "age >= 20 AND rank <= 10"
```

`unquote(limit)` の部分だけが評価され、`10` が埋め込まれます。

## 21. 繰り返し、return、break、continue

```
def first_negative(xs) {
    for(xs) do { x =>
        if(x >= 0) { continue }
        return x                     # first_negative から戻る
    }
    null
}

for(count()) do { _ =>
    line = read()
    if(line == null) { break }
    print(line)
}

for(range(3)) do { i => print(i) }      # 0, 1, 2
```

`return` はソース上で一番内側の `def` から、`break` と `continue` は一番内側の do ブロックから抜けます。
`if` のブロックは素通りします。
`loop` や `while` はなく、無限の繰り返しは `count()` を `for` で回して書きます。
要素を使わないときも `_ =>` で受け取ります。
ブロックの中の代入（`line = read()`）は、そのブロックのローカル変数を作ります。外側の変数は書き換わりません。

## 22. 組み合わせ：XML の注文データを集計する

```
# <order id="A1">
#   <item sku="x1" qty="2" price="100"/>
#   <item sku="y9" qty="1" price="250"/>
# </order>
# （要素間の空白テキストは、アダプターが読み込み時に取り除くものとする）

_, *items, id, **_ = ****order        @(help="注文を分解する")

def line_total(n: Node) -> int {
    _, sku, qty, price, **_ = ****n
    int(qty) * int(price)
}

total: int = items |> map(line_total) |> sum()

for(items) do ****{
    _, sku, **_ => print(sku)
} empty {
    print("注文 " + id + " は空です")
}
```

`line_total` の中の `****n` と、`for` の見方付きブロック `****{ ... }` で、各 `<item>` を分解しています。
`<item>` は子を持たないので、`sku`、`qty`、`price` は属性から名前で束縛されます。

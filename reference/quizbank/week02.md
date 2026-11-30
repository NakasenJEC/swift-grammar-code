# 問題バンク 第2回（単元2 Optional）

実施日：2026年11月30日（月）／範囲：単元2（[リファレンス 02](../02_optional.md)、[week02/main.swift](../../week02/main.swift)）／AI利用レベル 0

素点は5点です。問1〜3が各1点、問4が2点です。

期末試験は、この問題バンクの問題を形を変えて出します。数値や名前が変わっても答えられるように練習してください。

---

## 問1（出力予測・1点）

```swift
let scoreOf = ["電子太郎": 82, "電子花子": 55]
if let score = scoreOf["山田一郎"] {
    print("あり \(score)")
} else {
    print("なし")
}
```

選択肢：`なし` ／ `あり 0` ／ `あり nil` ／ エラー

**正解：`なし`**

`scoreOf["山田一郎"]` は名簿に無いので `nil` です。`if let` は値があるときだけ波括弧の中に入るので、`else` の側が実行されます。

`あり 0` を選んだ人は、`??` と混同しています。`??` を書かないかぎり、勝手に既定値は入りません。

## 問2（出力予測・1点）

```swift
let scoreOf = ["電子太郎": 82, "電子花子": 55]
let point = scoreOf["鈴木"] ?? 0
print(point)
```

選択肢：`0` ／ `nil` ／ `Optional(0)` ／ エラー

**正解：`0`**

順に見ます。

| 式 | 型 | 値 |
|------|:--:|------|
| `scoreOf["鈴木"]` | `Int?` | `nil`（「鈴木」は名簿にいない） |
| `scoreOf["鈴木"] ?? 0` | `Int` | `0` |

`??` は「左に値があれば、その値。無ければ、右の値」という書き方です。「鈴木」は名簿にいないので、右の `0` が入ります。

`nil` を選んだ人は、`??` を読み飛ばしています。`Optional(0)` を選んだ人へ。`??` を通ると `?` が取れて、ふつうの `Int` になります。

## 問3（誤り指摘・1点）

<!-- typecheck: error -->
```swift
let scoreOf = ["電子太郎": 82]
if let score = scoreOf["電子太郎"] {
    print(score)
}
print(score + 10)
```

最後の行でコンパイルエラーになります。理由として正しいものはどれですか。

選択肢：

1. `score` は `if let` の波括弧の中だけで使える名前だから
2. `score` が Optional のままなので、そのままでは足せないから
3. `scoreOf` を `let` で宣言しているから
4. エラーにならない。`92` と表示される

**正解：1**

実際に出るメッセージはこれです。

```text
error: cannot find 'score' in scope
```

「`score` という名前が見つからない」と言っています。`if let` で取り出した名前は、その波括弧の中だけのものです。外でも使いたいなら `guard let` を使います。

選択肢2 は、メッセージが違います。Optional のまま計算しようとしたときは `value of optional type 'Int?' must be unwrapped` と出ます。エラーメッセージを読めば、どちらの間違いかは区別できます。

## 問4（コードを書く問題・2点）

次のコードの続きを書いてください（5行くらい）。名簿 `scoreOf` に `name` の人がいれば「山田一郎は 91 点です」の形で表示し、いなければ「山田一郎は名簿にありません」の形で表示します。`if let` を使います。

```swift
let scoreOf = ["電子太郎": 82, "山田一郎": 91]
let name = "山田一郎"
// ここから書く
```

第14回（11/20 金・リモート）と第15回（11/27 金・リモート）の「今週の着地点」と同じ形です。

**解答例：**

```swift
let scoreOf = ["電子太郎": 82, "山田一郎": 91]
let name = "山田一郎"
if let score = scoreOf[name] {
    print("\(name)は \(score) 点です")
} else {
    print("\(name)は名簿にありません")
}
// 山田一郎は 91 点です
```

**採点基準（2点）**

コードを書く問題は、動くかどうかではなく、必要な部品が書けているかで点数を付けます。確認テストも期末試験も同じです。

この問題の必要な部品は3つです。`if let`（点数を取り出す）、いるときの表示、`else` といないときの表示。

| 点 | 状態 |
|:--:|------|
| 2 | 必要な部品が全部書けていて、順番も合っている |
| 1 | 必要な部品の一部が書けている |
| 0 | 何も書いていない。または、部品が1つも書けていない |

`scoreOf[name]!` のように `!` で取り出した答えは、`if let` の部品が書けていないものとして数えます。

スペルの間違い、インデントの崩れ、閉じ括弧の数、文字列の細かい形（空白の有無、句点）では減点しません。`\( )` を使わずに `print(name, score)` のように書いていても、減点しません。

## この回で確かめたかったこと

- `if let` が通るか通らないかを、辞書の中身から判断できるか（問1）
- `??` で、値が無いときに代わりの値が入ることを追えるか（問2）
- 2種類のエラーメッセージ（スコープの誤りと、アンラップの漏れ）を読み分けられるか（問3）
- `if let` で取り出して使う形を、何も見ずに書けるか（問4）

---

## 練習問題

### 練習1（出力予測）

```swift
let scoreOf = ["電子太郎": 82]
let score = scoreOf["電子太郎"] ?? 0
print(score + 10)
```

### 練習2（出力予測）

```swift
let scoreOf = ["電子太郎": 82]
print(String(describing: scoreOf["鈴木"]))
```

### 練習3（誤り指摘）

<!-- typecheck: error -->
```swift
let scoreOf = ["電子太郎": 82]
let total: Int = scoreOf["電子太郎"]
print(total)
```

何というエラーが出るか、そしてどう直すかを答えてください。直し方は2通り以上あります。

### 練習4（コードを書く問題）

`wanted` を順に見て、名簿にある人だけの点数を合計して `foundTotal` に入れてください。`if let` を使ってください。

```swift
let scoreOf = ["電子太郎": 82, "電子花子": 55, "グエン・アン": 72]
let wanted = ["電子太郎", "鈴木", "グエン・アン", "田中"]
var foundTotal = 0
// ここから書く
```

### 練習5（コードを書く問題。関数を習ってから）

関数は単元3で扱います。単元3が終わってから解いてください。

名簿 `table` に `name` があれば「電子太郎は 82 点です」の形の文字列を、無ければ「鈴木は名簿にありません」の形の文字列を返す関数を書いてください。`guard let` を使ってください。

```swift
func describe(name: String, in table: [String: Int]) -> String {
    // ここから書く
    return ""
}
```

### 練習問題の答え

- 練習1：`92`。`??` を通した `score` は `Int` なので、そのまま足せます
- 練習2：`nil`。名簿に無いキーなので `nil` が返り、`String(describing:)` が `"nil"` という文字列にします。名簿にあるキーなら `Optional(82)` と表示されます
- 練習3：`error: value of optional type 'Int?' must be unwrapped to a value of type 'Int'` が出ます。直し方は、`let total: Int = scoreOf["電子太郎"] ?? 0` にする、`if let total = scoreOf["電子太郎"] { ... }` にする、`let total: Int? = scoreOf["電子太郎"]` と型を合わせる、の3通りです。どれを選ぶかは、名簿に無かったときにどうしたいかで決めます
- 練習4：

```swift
let scoreOf = ["電子太郎": 82, "電子花子": 55, "グエン・アン": 72]
let wanted = ["電子太郎", "鈴木", "グエン・アン", "田中"]
var foundTotal = 0
for name in wanted {
    if let score = scoreOf[name] {
        foundTotal += score
    }
}
print(foundTotal)   // 154
```

- 練習5：

```swift
func describe(name: String, in table: [String: Int]) -> String {
    guard let score = table[name] else {
        return "\(name)は名簿にありません"
    }
    return "\(name)は \(score) 点です"
}

let scoreOf = ["電子太郎": 82]
print(describe(name: "電子太郎", in: scoreOf))   // 電子太郎は 82 点です
print(describe(name: "鈴木", in: scoreOf))       // 鈴木は名簿にありません
```

`guard let` で取り出した `score` は、`guard` の後ろでそのまま使えます。`else` の中では必ず `return` します。

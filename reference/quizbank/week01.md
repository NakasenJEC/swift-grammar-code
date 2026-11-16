# 問題バンク 第1回（単元1 型と制御構文、配列・辞書・範囲）

実施日：2026年11月16日（月）／範囲：単元1（[リファレンス 01](../01_basics.md)、[week01/main.swift](../../week01/main.swift)）／AI利用レベル 0

素点は5点です。問1〜3が各1点、問4が2点です。第1回は成績に入れません。成績に入るのは第2回からで、第2〜9回の8回の素点合計40点を30点に換算します。

期末試験は、この問題バンクの問題を形を変えて出します。数値や名前が変わっても答えられるように練習してください。

---

## 問1（出力予測・1点）

```swift
let scores = [82, 55, 91]
let ranking = scores.sorted()
print(scores)
```

選択肢：`[82, 55, 91]` ／ `[55, 82, 91]` ／ `[91, 82, 55]` ／ エラー

**正解：`[82, 55, 91]`**

`sorted()` は並べ替えた新しい配列を返すだけで、もとの配列は変えません。並べ替えた結果は `ranking` に入っています。`print(ranking)` なら `[55, 82, 91]` です。

もとの配列そのものを並べ替えたいときは `sort()` を使います。ただし `sort()` は `var` の配列にしか使えません。

## 問2（出力予測・1点）

```swift
let scores = [82, 55, 91, 60, 72]
var counted = 0
for score in scores {
    if score == 60 { continue }
    if score > 90 { break }
    counted += 1
}
print(counted)
```

選択肢：`2` ／ `3` ／ `4` ／ `5`

**正解：`2`**

順に追うと次のようになります。

| 回 | `score` | 起きること | `counted` |
|:--:|:--:|------|:--:|
| 1 | 82 | どちらの `if` にも当たらない | 1 |
| 2 | 55 | どちらの `if` にも当たらない | 2 |
| 3 | 91 | `score > 90` なので `break` | 2 のまま |

3回目で繰り返しごと抜けるので、60 と 72 までは進みません。`continue` の行は一度も実行されません。

## 問3（誤り指摘・1点）

<!-- typecheck: error -->
```swift
var total = 0
let scores = [82, 55, 91]
for score in scores {
    total += score
}
let average = total / scores.count
let target = 75.5
print(average + target)
```

最後の行でコンパイルエラーになります。理由として正しいものはどれですか。

選択肢：

1. `average` は `Int`、`target` は `Double` で、Swift には暗黙の型変換が無いから
2. `average` を `let` で宣言しているから
3. `print` は引数を1つしか受け取れないから
4. `scores` を `let` で宣言しているから

**正解：1**

実際に出るメッセージはこれです。

```text
error: binary operator '+' cannot be applied to operands of type 'Int' and 'Double'
note: overloads for '+' exist with these partially matching parameter lists: (Double, Double), (Int, Int)
```

`note:` の行が「`(Double, Double)` か `(Int, Int)` ならできる」と教えています。`Double(average) + target` と書けば通ります。

## 問4（コードを書く問題・2点）

次のコードの続きを書いてください（5行くらい）。`names` と `scores` は同じ並びで用意されています。60点以上だった人の名前だけを、`names` の並び順のまま `passers` に集めてください。

```swift
let names = ["電子太郎", "電子花子", "山田一郎", "佐藤みなみ", "グエン・アン"]
let scores = [82, 55, 91, 60, 72]
var passers: [String] = []
// ここから書く
```

**解答例：**

```swift
let names = ["電子太郎", "電子花子", "山田一郎", "佐藤みなみ", "グエン・アン"]
let scores = [82, 55, 91, 60, 72]
var passers: [String] = []
for i in 0..<names.count {
    if scores[i] >= 60 {
        passers.append(names[i])
    }
}
print(passers)   // ["電子太郎", "山田一郎", "佐藤みなみ", "グエン・アン"]
```

**採点基準（2点）**

コードを書く問題は、動くかどうかではなく、必要な部品が書けているかで点数を付けます。確認テストも期末試験も同じです。

この問題の必要な部品は3つです。`for`（名前と点数を順に見る）、`if`（60点以上かを調べる）、`append`（名前を `passers` に足す）。

| 点 | 状態 |
|:--:|------|
| 2 | 必要な部品が全部書けていて、順番も合っている（`for` の中に `if`、`if` の中に `append`） |
| 1 | 必要な部品の一部が書けている |
| 0 | 何も書いていない。または、部品が1つも書けていない |

スペルの間違い、インデントの崩れ、閉じ括弧の数では減点しません。`0...names.count` や `> 60` のような細かい違いも、確認テストでは減点しません。ただし、実行すると結果が変わります（`0...names.count` は止まり、`> 60` は佐藤みなみが入りません）。どこが違うかは、自分で確かめておいてください。

## この回で確かめたかったこと

- 破壊的なメソッドと非破壊的なメソッドを見分けられるか（問1）
- `break` と `continue` を1行ずつ追えるか（問2）
- コンパイルエラーの `note:` を読んで直し方に結びつけられるか（問3）
- 配列と `for` と `if` を、何も見ずに組み立てられるか（問4）

---

## 練習問題

期末試験に向けた練習用です。答えは下にあります。

### 練習1（出力予測）

```swift
var scores = [82, 55, 91]
scores.sort()
print(scores[0])
```

### 練習2（出力予測）

```swift
let scores = [82, 55, 91, 60, 72]
var count = 0
for score in scores where score >= 60 {
    count += 1
}
print(count)
```

### 練習3（誤り指摘）

次のコードはコンパイルが通ります。しかし実行すると止まります。何が起きるか、そしてどう直すかを答えてください。

```swift
let names = ["電子太郎", "電子花子", "山田一郎"]
for i in 0...names.count {
    print(names[i])
}
```

### 練習4（コードを書く問題）

`scores` の合計を `total` に、平均を `average` に入れてください。`average` は `Double` で、小数点以下も残します。

```swift
let scores = [82, 55, 91, 60, 72]
var total = 0
var average = 0.0
// ここから書く
```

### 練習問題の答え

- 練習1：`55`。`sort()` はもとの配列を並べ替えるので、`scores` は `[55, 82, 91]` になり、その先頭が出ます
- 練習2：`4`。60、72、82、91 の4つが条件に合います。55 だけが外れます
- 練習3：`Fatal error: Index out of range` が出て止まります。`0...names.count` は 0, 1, 2, 3 を回しますが、`names` の添字は 2 までです。`0..<names.count` に直します
- 練習4：

```swift
let scores = [82, 55, 91, 60, 72]
var total = 0
var average = 0.0
for score in scores {
    total += score
}
average = Double(total) / Double(scores.count)
print(total, average)   // 360 72.0
```

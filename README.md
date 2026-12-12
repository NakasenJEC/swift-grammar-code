# Swift 文法基礎 教材コードとリファレンス

Swift（1年生・後期、2026年度）で使う教材コード（週ごとの `main.swift`）と、リファレンス「Swift 文法リファレンス 2026（Java 経験者のための）」です。

## 最初に1回だけ：Xcode のプロジェクトを作る（9/28 の授業で一緒にやります）

1. Xcode で **File > New > Project... > macOS > Command Line Tool** を選び、名前を `SwiftGrammar` にして作る
2. 左の一覧でいちばん上の行にある `SwiftGrammar` をクリックし、**TARGETS** の `SwiftGrammar` を選ぶ
3. **Build Settings** タブを開き、**All** を選んで、右上の検索欄に `Swift Language Version` と入れる
4. 「Swift Compiler - Language」の中の「Swift Language Version」の値を **Swift 6** にする
5. このプロジェクトを学期の最後まで使います。消さないでください。作り直したときは 2〜4 をもう一度やります

## 単元ごとの進め方（week03 から）

week03 からは、単元ごとにプロジェクトを分けます。前の単元で自分が打ったコードは、消さずに手元に残します。

1. Finder で、前の単元のプロジェクトのフォルダ（最初は `SwiftGrammar`）を選び、⌘D で複製する
2. 複製したフォルダの名前を `Swift_weekNN` に変える（NN はその単元の番号）。中にある `.xcodeproj` の名前も `Swift_weekNN.xcodeproj` に変える
3. `Swift_weekNN.xcodeproj` をダブルクリックして開く。Swift 6 の設定は、そのまま残っています
4. `weekNN/main.swift` を開き、右上の「**Raw**」ボタンを押して、すべて選択（⌘A）してコピー（⌘C）する
5. Xcode の `main.swift` の中身をすべて消して貼り付け（⌘V）、⌘R で実行する。最初の行が `OK  Swift 6 の言語モード` なら準備完了です
6. 授業で打つコードは、いつも `main.swift` の一番下に足していきます

week03 からの `main.swift` は、チェック関数とデータ（名簿）だけの短いファイルです。演習は、演習の時間に `weekNN/exercise.swift` をコピーして、一番下に貼ります。

その単元の `main.swift` は、時間のあるときに、自分の学習ノートの `weekNN/main.swift` に上げます。プロジェクトは残っているので、いつでも上げられます。最後の締め切りは 2/1（月）です。

ZIP でのダウンロードは使いません。week02 までは、`SwiftGrammar` の `main.swift` を毎週貼りかえる進め方でした。

## OK と NG の見方

各ファイルには `check("名前", 条件)` という行があります。最初の1行は Swift 6 の言語モードの確認で、残りは演習のコードの最後に並んでいます。実行すると 1 行ずつ `OK` か `NG` が出ます。

- 最初の行が `NG  Swift 6 の言語モード` のときは、演習の前にプロジェクトの設定を直します（上の「最初に1回だけ」の 2〜4）
- 演習のコードを貼ったときは、`NG` がいくつか出ます。それがその単元の課題です
- 演習のコードを完成させて、`NG` を `OK` にしてください
- `NG` を `OK` にするために、`check` の行を書き換えたり消したりしてはいけません

## 週の一覧

| 週 | 内容 | 教材コード | リファレンス |
|---|------|------|------|
| week00 | 環境確認 | [week00/main.swift](week00/main.swift) | [00 はじめに](reference/00_intro.md) |
| week01 | 型と制御構文の再確認、配列・辞書・範囲 | [week01/main.swift](week01/main.swift) | [01 型と制御構文、配列・辞書・範囲](reference/01_basics.md) |
| week02 | Optional | [week02/main.swift](week02/main.swift) | [02 Optional](reference/02_optional.md) |
| week03 | 関数 | [week03/main.swift](week03/main.swift) | 準備中 |
| week04 | 構造体とクラス、値型と参照型 | [week04/main.swift](week04/main.swift) | 準備中 |
| week05 | 列挙型と switch | [week05/main.swift](week05/main.swift) | 準備中 |
| week06 | クロージャと高階関数 | 12/17 公開 | 12/17 公開 |
| week07 | プロトコルと extension | 1/7 公開 | 1/7 公開 |
| week08 | エラー処理とジェネリクス入門 | 1/14 公開 | 1/14 公開 |
| week09 | 総合演習（買い物メモアプリ） | 1/21 公開 | 1/21 公開 |
| week10 | 総復習、模擬試験、持ち帰り版 | — | 1/29 全章公開 |

## 配布物

| 資料 | 内容 |
|---|------|
| [AI利用ルール](AI利用ルール.md) | 生成AIの利用レベル（0／1／2）と4点セット |
| [GitHub これだけ覚えるシート（Swift 1年生版）](GitHubチートシート_1年生版.md) | この授業で使う GitHub の操作 |
| [Xcode 26.6 の入れ方](Xcode_26_6_install.md) | Apple Developer から Xcode 26.6 を入れる手順。SwiftGrammar の最初の行が `OK  Swift 6 の言語モード` なら、今の Xcode 26 のままでかまいません |
| [Xcode と GitHub の連携](Xcode_GitHub連携チートシート.md) | 希望者向け。Xcode から直接コミットする方法 |
| [日専祭アプリを3人で GitHub で管理するガイド](Team_GitHub_guide.md) | アプリのプロジェクトを GitHub で管理すると決めたチーム向け（任意） |

## 注意

- 教材コードは Swift 6 の言語モードで書いてあります。Xcode 26.6 で動作を確認しています
- コードのコメントには「何をしているか」だけ書いてあります。「なぜそう書くか」は、授業と生成AIへの質問で自分で見つけて、学習ノートに書いてください
- 教材コードにも間違いが残っていることがあります。おかしいと思ったら、それは良い発見です。学習ノートに書いて、授業で教えてください

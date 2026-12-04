# Markdown の基本

この記事は、[GitHub Flavored Markdown writing](https://guides.github.com/features/mastering-markdown/) の簡単な紹介です。

## Markdown とは何か

`Markdown` は Web 上のテキストのスタイルを設定する方法です。ドキュメントの表示を制御します。単語を太字または斜体にフォーマットしたり、画像を追加したり、リストを作成したりすることは、Markdown で実行できることのほんの一部です。ほとんどの場合、Markdown は通常のテキストであり、 `#` や `*` などのアルファベット以外の文字がいくつか含まれています。

## 構文ガイド

### 見出し

```markdown
# これは<h1>タグです

## これは<h2>タグです

### これは<h3>タグです

#### これは<h4>タグです

##### これは<h5>タグです

###### これは<h6>タグです
```

見出しに `id` と `class` を追加する場合は、単に `{#id .class1 .class2}` を追加します。例えば：

```markdown
# この見出しには 1 つの ID があります {#my_id}

# この見出しには 2 つのクラスがあります {.class1 .class2}
```

> これは MPE の拡張機能です。

### 強調

<!-- prettier-ignore -->
```markdown
*このテキストは斜体になります*
_これも斜体になります_

**このテキストは太字になります**
__これも太字になります__

_あなたはこれらを**組み合わせる**ことができます_

~~このテキストは取り消し線になります~~
```

### リスト

#### 箇条書きリスト

```markdown
- Item 1
- Item 2
  - Item 2a
  - Item 2b
```

#### 番号付きリスト

```markdown
1. Item 1
2. Item 2
3. Item 3
   1. Item 3a
   2. Item 3b
```

### 画像

```markdown
![GitHub Logo](/images/logo.png)
Format: ![Alt Text](url)
```

### リンク

```markdown
https://github.com - 自動的にリンクになります
[GitHub](https://github.com)
```

### 引用

```markdown
カニエ・ウェストは言った:

> We're living the future so
> the present is our past.

> [!NOTE]
> This is a note blockquote.

> [!WARNING]
> This is a warning blockquote.
```

### 水平線

```markdown
3 つ以上の

---

ハイフン -

---

アスタリスク \*

---

アンダーバー \_
```

### インラインコード

```markdown
私はここで `<addr>` 要素を
代わりに使用すべきだと思います。
```

### コードブロック

コードのブロック前後に三連バッククウォート <code>\`\`\`</code> を配置することで、フェンスで囲まれたコードブロックを作成できます。

#### シンタックス ハイライト

オプションの言語識別子を追加して、コードブロックで構文の強調表示を有効にすることができます。

たとえば、Ruby コードをシンタックス ハイライトするには：

    ```ruby
    require 'redcarpet'
    markdown = Redcarpet.new("Hello World!")
    puts markdown.to_html
    ```

```ruby
require 'redcarpet'
markdown = Redcarpet.new("Hello World!")
puts markdown.to_html
```

#### コード ブロック クラス（MPE 拡張機能）

コード ブロックに `class` を設定できます。

たとえば、 `class1 class2` をコード ブロックに追加するには

    ```javascript {.class1 .class}
    function add(x, y) {
      return x + y
    }
    ```

##### 行番号

`line-numbers` クラスを追加することで、コードブロックの行番号表示を有効にすることができます。

例えば：

````markdown
```javascript {.line-numbers}
function add(x, y) {
  return x + y;
}
```
````

![screen shot 2017-07-14 at 1 20 27 am](https://user-images.githubusercontent.com/1908863/28200587-a8582b0a-6832-11e7-83a7-6c3bb011322f.png)

##### 行を強調表示

`highlight` 属性を追加することで特定の行を強調表示できます：

````markdown
```javascript {highlight=10}
```

```javascript {highlight=10-20}
```

```javascript {highlight=[1-10,15,20-22]}
```
````

### タスク リスト

```markdown
- [x] @言及、#参照、[リンク]()、**強調**、および <del>tags</del> をサポートします
- [x] リスト構文が必要（順不同リストまたは順序付きリストがサポートされています）
- [x] これは完了したアイテムです
- [ ] これは未完了なアイテムです
```

### 表

単語のリストを組み立ててハイフン `-`（最初の行を）で分割し、各列をパイプ `|` で区切ることにより、表を作成できます。

<!-- prettier-ignore -->
```markdown
最初のヘッダー | 2番目のヘッダー
------------ | -------------
セル1のコンテンツ | セル2のコンテンツ
最初の列のコンテンツ | 2列目の内容
```

## 拡張構文

### 表

> 機能を有効にするには、拡張機能の設定で `enableExtendedTableSyntax` を有効にする必要があります。

![screen shot 2017-07-15 at 8 16 45 pm](https://user-images.githubusercontent.com/1908863/28243710-945e3004-699a-11e7-9a5f-d74f6c944c3b.png)

### 絵文字とフォント

> これは `markdown-it parser` でのみ機能し、`pandoc parser` では機能しません。
> デフォルトで有効。パッケージ設定から無効にできます。

```
:smile:
:fa-car:
```

### 上付き文字

```markdown
30^th^
```

### 下付き文字

```markdown
H~2~O
```

### 脚注

```markdown
内容 [^1]

[^1]: やあ! これは脚注です。
```

### 略語

```
*[HTML]: Hyper Text Markup Language
*[W3C]: World Wide Web Consortium
HTML の仕様は W3C によって管理されています。
```

### Mark

```markdown
==marked==
```

### CriticMarkup

CriticMarkup は既定値で**無効**になっていますが、パッケージ設定から有効にすることができます。
CriticMarkup の詳細については、[CriticMarkup User's Guide](https://criticmarkup.com/users-guide.php) を確認してください。

Critic Mark には 5 つのタイプがあります。

- 追加 `{++ ++}`
- 削除 `{-- --}`
- 代入 `{~~ ~> ~~}`
- コメント `{>> <<}`
- ハイライト `{== ==}{>> <<}`

> CriticMarkup は markdown-it parser でのみ機能し、pandoc parser では機能しません。

### Admonition

```
!!! note This is the admonition title
    This is the admonition body
```

> 詳細については、[Admonitions](https://squidfunk.github.io/mkdocs-material/reference/admonitions/)をご覧ください。

### Wikilink

> vscode-mpe 0.8.25 / crossnote 0.9.23 以降で利用可能。Obsidian 風のノートリンクです。

```markdown
[[Note]] <!-- Note へのリンク（既定では Note.md に解決） -->
[[Note|表示テキスト]] <!-- 表示テキストを指定したリンク -->
[[Note#Heading]] <!-- Note 内の特定の見出しへのリンク -->
[[Note^block-id]] <!-- Note 内の特定の ^block-id へのリンク -->
[[Note#Heading^block-id]] <!-- 見出し + ブロック参照の組み合わせ -->
[[#Heading]] <!-- 現在のノート内の見出しへのリンク -->
[[^block-id]] <!-- 現在のノート内のブロックへのリンク -->
```

プレビュー上ではクリックでリンク先に移動できます。エディタでは Alt+クリック（macOS では Ctrl+クリック）でリンクを辿れます。Wikilink にホバーするとリンク先のプレビュー（ファイル冒頭、見出しセクション、またはブロック本体——リンクの指す先に応じて）が表示されます。

`[[NewNote]]` をクリックしたときに `NewNote.md` がまだ存在しない場合、`# NewNote` のスタブ付きでファイルが自動的に作成されて開かれます——Obsidian の「クリックして作成」と同じ動作です。

設定:

- `enableWikiLinkSyntax`（既定 `true`）—— `[[...]]` 構文を無効にします。ファイルの埋め込みは引き続き機能します。
- `wikiLinkResolution`（既定 `relative`）—— フォルダー名を含まないリンクをどこで探すか：現在のノートの近く（`relative`）、ワークスペース内を最短パスで（`shortest`）、またはワークスペースのルートから（`absolute`）。`/` で始まるリンクは常にルートから始まります。
- `wikiLinkTargetFileExtension`（既定 `.md`）—— リンクに拡張子が無い場合に付与される拡張子。`.md` 以外のノートブックでは `.markdown` / `.mdx` / `.qmd` などに設定します。
- `useGitHubStylePipedLink`（既定 `false`）—— `true` のとき順序は `[[display|link]]`（GitHub 風）、`false` のとき `[[link|display]]`（Obsidian / Wikipedia 風）になります。
- `wikiLinkTargetFileNameChangeCase`（既定 `none`）—— リンクが指すファイル名のケース（大文字/小文字の書式）を変換します。たとえば `kebabCase` など。

すべて[設定（Settings）](ja-jp/settings.md) で説明しています。

### ノート埋め込み（`![[…]]`）

`!` プレフィックスを付けると、対象の内容をその場に埋め込みます:

```markdown
![[Note]] <!-- ノート全体を埋め込む -->
![[Note#Heading]] <!-- 該当見出しのセクションだけを埋め込む -->
![[Note^block-id]] <!-- 該当ブロックだけを埋め込む -->
![[Note|表示する見出し]] <!-- ノートを埋め込む。画像の場合、タイトルはその alt テキスト -->
![[image.png]] <!-- 通常の画像埋め込み（各種画像拡張子に対応） -->
```

埋め込みは最大 3 段までネストできます。自分自身を埋め込むノートはそこで止まり、プレビューに警告が表示されます。`[[Note]]` リンクと `![[Note]]` 埋め込みは、`Note` の[バックリンク](ja-jp/backlinks-and-graph.md) でもあります。

### ブロック参照（`^block-id`）

段落やリスト項目の末尾に `^block-id` を追加すると、そのブロックを参照可能なブロックとして印付けられます:

```markdown
この段落は参照できます。 ^my-block

- リスト項目もです。 ^another-block
```

ワークスペース内のどこからでも参照できます:

```markdown
[[Note^my-block]] を参照、または埋め込み: ![[Note^my-block]]
```

コマンド `Markdown Preview Enhanced: Copy Block Reference`（コマンドパレット）は、カーソル位置の段落に `^id` を生成（または既存のものを再利用）し、貼り付け可能な `[[Note#^id]]` リンクをクリップボードにコピーします。

### タグ（Tags）

本文中の `#tag-name` 構文:

```markdown
この考えには #important と #project/q1 のタグを付けています。
```

- `/` による**ネストタグ**: `#parent/child`、さらに深くも (`#a/b/c`)。
- 行頭が `#` のみのときはタグとして扱われません（つまり `# Heading`、`## Heading` などは引き続き機能します）。
- プレビュー上でタグをクリックすると、そのタグに言及している全ノートの Quick Pick が開きます。
- `enableTagSyntax` 設定（既定 `true`）で機能をオン／オフできます。

## リファレンス

- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)
- [Daring Fireball: Markdown Basics](https://daringfireball.net/projects/markdown/basics)

[➔ バックリンクとグラフビュー](ja-jp/backlinks-and-graph.md)

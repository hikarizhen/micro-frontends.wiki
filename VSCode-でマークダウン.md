# ファイルの拡張子
`.md`

# Preview
.md ファイルを開いている状態で、
`「Command + K」`を押してから、一度手を離して、`「V」`を押すと、いい感じに右側にマークダウンのプレビューが出ます。

.md ファイルを開いているときに、`「Command + Shift + P」`を押して、上のコマンドパレットに `「Markdown: Open Preview to the Side」`と入力し選択すると、右側にマークダウンのプレビューを表示することができます。

# MarkDownでドキュメントを書こう

## Markdown記法
### 見出し

# これはH1タグです

## これはH2タグです

###### これはH6タグです

## 打ち消し線

打ち消し線を使うには ~~ で囲みます。

~~打ち消し~~

### Code - コードの挿入
(空行)
```
 This is code sample
 the 2nd line
 the 3rd line
```
(空行)

### コマンドをバッククォートで囲めましょう

`バッククオート` や ``2連続バッククオート`` も記述できます。

### 文字に色をつける。

`#ffce44`

`rgb(255,0,0)`

`rgba(0,255,0,0.4)`

`hsl(100, 10%, 10%)`

`hsla(100, 24%, 40%, 0.5)`

## リンクを追加

`[build](build.md)`

## Master-Detail

<details><summary>サンプルコード</summary>
<div>

\```rb
puts 'Hello, World'
\```

</div>
</details>


## Horizontal rules - 水平線

* * *
***
*****
- - -
---------------------------------------


## Table

| Left align | Right align | Center align |
|:-----------|------------:|:------------:|
| This       | This        | This         |
| column     | column      | column       |
| will       | will        | will         |
| be         | be          | be           |
| left       | right       | center       |
| aligned    | aligned     | aligned      |

# CheckBox

Disc型の記述の後ろに[ ]を入れるとチェックボックスが生成されます。
チェックが入った状態のボックスを生成する場合は[x]を入力します。
前後にスペースが必要です
- [ ] タスク1
- [x] タスク2

# Definition型

<dl>
  <dt>リンゴ</dt>
  <dd>赤いフルーツ</dd>
  <dt>オレンジ</dt>
  <dd>橙色のフルーツ</dd>
</dl>



## Images - 画像埋め込み

`![代替テキスト](img_url)`

![代替テキスト](https://github.com/hikarizhen/resource/blob/main/gdb/profile.png)
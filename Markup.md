## SpaGoのマークアップ記述について

HTMLエレメント生成をGoで書く場合は以下のように書きます。
```go
spago.Tag("タグ名", ...マークアップ)
```

**コンポーネントになれる条件**

- spago.Coreを埋め込んだ構造体であること
- `Render() spago.HTML`メソッドを持つこと
- Renderメソッドが返す内容は後述のspago.Tagが返す値であること

`spago.RenderBody(コンポーネント)`に渡せるコンポーネントはもう一つ条件が増える。

- Renderメソッドが返すTagは必ず`body`タグで始まること

**マークアップに書ける記述**

- spago.Tag("タグ名", ...マークアップ): 親タグノードに子ノードとして追加
- spago.A("属性名",値): 親タグノードに属性値を付与する
- spago.S(...interfac{}): 任意のStringerを文字列化&連結して文字列にする（属性の値やテキストノードの値に使う）
- spago.Class("クラス名1 クラス名2"): 親タグノードにclass属性を付与する 
- spago.ClassMap{"クラス名": 真偽,...}: 親タグノードのクラスをAddしたりRemoveしたりする
- spago.T("テキスト"): 親タグノードにテキストノードを子ノードとして追加
- spago.C(コンポーネント): 親タグノードにコンポーネントを子ノードとして追加
- spago.If(コンディション, マークアップ): コンディションが真の時マークアップが有効になる

## HTML like DSL

HTMLっぽい記述をSpaGoで使えるGoのコードに変換するツールがあります。

```shell
spago generate -c ComponentName -p pkgName ソースHTMLファイル名
```
`-p pkgName`を省略した場合は「main」がパッケージ名に使われます。
ComponentNameとソースHTMLファイル名は省略できません。

### ２つの特殊タグ

- `<import>`
- `<raw>`

以上２つの特殊タグがあります。

`<import>`タグの用途

Goコード生成の時、パッケージ参照をするimport構文にパッケージを追加します。

```html
<import>github.com/myname/myapp/components</import>
<body>
  <raw>spago.C(&components.Component{})</raw>
</body>
```

これでcomponentsパッケージを参照した記述が書けるようになります。

`<raw>`タグの用途

- `<raw>spago.C(&components.Component{})</raw>`: 子コンポーネントを記述
- `<raw>spago.T(fmt.Sprintf("%v", c.Value))</raw>`: テキストノードをGoの文字列関数で記述


### その他

と、値やテキストノードのかわりに`{{...}}`記述が使えます。
- `@イベント名='{{c.メソッド名}}'`にてインベントハンドリングの追加。
- `@='{{...}}'`にて Go の記述マークアップの追加。
- `c.Width int == 100`で属性値に`style='width: {{c.Width}}px;'`とすると「style="width: 100px"」相当に展開される
- `@click='{{c.OnClick}}'`とすると、そのノードに addEventListener("click", c.OnClick)相当になる
- `@='{{spago.ClassMap{"disabled":c.IsConnect()}}}'`と書いた場合、このノードのマークアップに{{}}内の内容がそのまま展開されます。そうすると spago.ClassMap というマークアップ型を利用したりできます。
- `style='{{c.GetStyle("designA")}}'`というように引数に文字列指定する時もダブルクオートで囲む必要があるのでその外側のクオートはシングルクオートを使いましょう。
- 子ノードを別途コンポーネントインスタンスをあてがう場合は`<raw>spago.C(コンポーネントインスタンス)</raw>`を指定しましょう。
- Go の記述で spago パッケージ以外を参照する場合は`<import>github.com/nobonobo/other/pkg</import>`というようにパッケージ参照を追加します。
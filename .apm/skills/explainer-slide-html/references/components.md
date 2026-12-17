# テンプレートの部品

`assets/template.html` の部品の使い方。どの部品も、1枚で言いたいことをすぐ伝え、読み手が自分で確かめる手間を減らすためにある。

## 目次

- スライドの骨組み
- 詰めたレイアウト（dense）
- 更新バッジ
- ラベル（事実と推測）
- 箇条書きと囲み
- 変化を見せるカード
- 表
- コード片
- 確認事項カード
- 出典欄と参照スライド
- はみ出しの確認

## スライドの骨組み

```html
<section class="slide" data-title="一覧に出す短い名前">
  <div class="kicker">小見出し（章の名前。例: 影響範囲）</div>
  <h2 class="msg">このスライドの結論を1文で書く</h2>
  <div class="body">
    …図・表・箇条書き…
  </div>
  <div class="src">出典: <a href="…">Foo.java:42-60</a><a href="…">チャットの返信（日時・発言者）</a></div>
</section>
```

- スライドは 1280×720 の固定サイズで描かれ、画面に合わせて縮小される。本文の文字の大きさは px で決めてよい
- `data-title` はサイドバーの一覧と目次スライドに出る。見出しより短く、内容が分かる名前にする
- `.kicker` は章の名前、`.msg` は結論の文。役割を混ぜない
- 表紙は `class="slide title-slide"`、目次は `id="toc"` の `<ol class="toc">` を置くだけで自動で埋まる
- スライド内から別のスライドへ飛ばすには、飛び先の `section` に `id` を付け、`<a data-go="refs">参照</a>` と書く

## 詰めたレイアウト（dense）

```html
<section class="slide dense" data-title="…">
```

- 余白と見出しが小さくなり、本文に使える高さが増える
- 表や箇条書きが多いスライドに使う。全部のスライドに付けない（読みやすさが落ちる）

## 更新バッジ

```html
<section class="slide" data-title="…" data-updated="2026-12-17 15:30">
```

- 値が一番新しいスライドにだけ、一覧に `更新`、小見出しの横に `更新 12/17 15:30` が出る
- サイドバーの上部に「最新の更新 12/17 15:30・2枚」が出て、押すと最初の更新箇所へ飛ぶ
- 書式は `YYYY-MM-DD HH:MM` にそろえる。文字列のまま比べて、一番新しい値を決めるため
- 初版では付けない。誤字直しでも付けない

## ラベル（事実と推測）

```html
<span class="tag fact">確認済み</span>
<span class="tag untested">未検証</span>
<span class="tag guess">推測</span>
```

- 主張の直後に置く。`確認済み` には、確認日とどこを見たかを出典欄に添える
- ラベルの無い文は、出典が付いた事実として読まれる。推測を混ぜない

## 箇条書きと囲み

```html
<ul style="font-size:21px">
  <li>図の読み方や補足。3つ程度まで</li>
</ul>
<div class="warn">仕様と実データのずれなど、判断に効くこと</div>
```

- 図や表があるスライドの箇条書きは 20〜22px にする。図の下に収まる大きさにするため
- `.warn` は判断に効くずれや注意だけに使う。多用すると目立たなくなる

## 変化を見せるカード

```html
<div class="big2">
  <div class="card"><h4>今</h4><div class="v">"b"</div><p>今の形式の説明</p></div>
  <div class="arrow-big">→</div>
  <div class="card a"><h4>変更後</h4><div class="v">8</div><p>変更後の説明</p></div>
</div>
```

- 変更前と変更後、旧と新のように、1つの値が変わることを見せるときに使う
- 強調（`.card.a`）は変更後の側だけに付ける
- 2つの選択肢を並べるだけなら `<div class="grid2">` に `.q` や `.card` を2つ置く

## 表

```html
<table style="font-size:19px">
  <tr><th style="width:320px">場所</th><th>起きること</th></tr>
  <tr><td><code>FooSelector</code></td><td>… <span class="tag guess">推測</span></td></tr>
</table>
```

- 違いが出る観点だけを列にする。全部同じ値になる列は消す
- 行が6を超えるなら、スライドを分けるか Appendix に回す
- 表の文字は 17〜22px。17px を下回るなら分ける

## コード片

```html
<div class="cap">src/main/java/Foo.java:55-60（main @ a1b2c3d）</div>
<pre>55: int[] idx = cache.get(key);
<span class="hl">56: if (idx == null) {               // 初回だけ計算する</span>
57:     idx = convert(input, key);
58: }</pre>
```

- 行頭に実際の行番号を書く。`.cap` にファイルパスと行の範囲を書く
- 注目する行は `<span class="hl">…</span>` で囲む
- `<pre>` の中身は HTML エスケープする（`<` → `&lt;`、`&` → `&amp;`）。`<pre>` の行頭はインデントしない
- 10行以内に絞る。説明用に名前を短くした場合は、`.cap` か本文にそう書く
- 本文の箇条書きにも「Foo.java:56」のようにファイル名と行番号を書く

## 確認事項カード

```html
<div class="grid2">
  <div class="q key">
    <h4>Q1. 〇〇フラグは今も使っているか</h4>
    <div class="to">宛先: 〇〇チーム</div>
    <p>経緯・関係する仕組み・今の状態・確認したいことを短く書く</p>
  </div>
  <div class="q">…</div>
</div>
```

- 1枚に2件まで。それ以上はスライドを分ける
- 一番大事な確認事項に `.key` を付ける
- 回答が来たら、カードに回答（要旨と出典）を足し、本題の該当スライドも更新する

## 出典欄と参照スライド

```html
<div class="src">出典: <a href="https://…/src/HASH/Foo.java#L42-L60">Foo.java:42-60</a><a href="https://…/archives/C123/p1700000000123456">#channel の返信 10/14 15:02 〇〇さん</a></div>
```

- そのスライドの主張の根拠だけを置く。リンク文字列は、何のどこかが分かる短い名前にする
- リンクが作れない情報元（ローカルのファイル、ソースの無いライブラリなど）は、1回の検索でたどれる語と、どう確かめたかを書く
- 参照スライド（`id="refs"`）には、情報元を種別（チャット、コード、DB、ライブラリ、チケット、Wiki）ごとにまとめ、
  コードの基準コミット、DB の実行日と接続先を書く。ラベルの凡例もここに置く

## はみ出しの確認

ブラウザで開き、開発者ツールのコンソールなどで次を実行する。数値が負のスライドは、本文が出典欄に重なっている。

```js
[...document.querySelectorAll('.slide')].map((s, i) => {
  const b = s.querySelector('.body'), src = s.querySelector('.src');
  if (!b) return (i + 1) + ':-';
  let bottom = 0;
  b.querySelectorAll('*').forEach(e => {
    if (e.closest('defs')) return;
    const r = e.getBoundingClientRect(); if (r.height) bottom = Math.max(bottom, r.bottom);
  });
  const limit = src ? src.getBoundingClientRect().top : s.getBoundingClientRect().bottom;
  return (i + 1) + ':' + Math.round(limit - bottom);
}).join(' ');
```

- 負のスライドは、`dense` を付ける、文字を小さくする、内容を減らす、スライドを分ける、の順に直す
- 目次スライドなど本文が自動で埋まるスライドは、数値がずれることがある。スクリーンショットで目視する
- `file://` で開くと実行できない環境では、`python3 -m http.server` などでローカルに配信して開く

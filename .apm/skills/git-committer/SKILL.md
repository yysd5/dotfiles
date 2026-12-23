---
name: git-committer
description: Gitのcommitについてのガイドライン。commitを作成する前に使用する。
user-invocable: false
---

# Gitのcommitについてのガイドライン

- 1コミットには1つの変更だけを入れる。戻すときに、その変更だけを戻せるようにするため
- 1行目はprefix付きのサマリー。現在形で、50文字以内（日本語なら25文字くらい）
- 補足を書くときは2行目を空ける。本文の幅は72文字以内
- 本文には、差分で分かる「何を」より「なぜ」を書く。差分だけで意図が分かるなら本文は要らない
- 「バグ修正」「レビュー指摘対応」で済ませず、何のバグか、どの指摘かを書く
- 使用ツールに関する文言（`Generated with Claude Code`、`Co-Authored-By: Claude`）は入れない

例:

```text
feat: ログイン試行回数の制限を実装

一定時間内のユーザーごとのログイン試行回数を
制限する機能を追加。これにより、ブルートフォース
攻撃を防ぎ、システム全体のセキュリティを向上させる。
```

prefixは次から選ぶ。コミットの単位を意識するためのものなので、分類で悩みすぎない。

```text
feat: A new feature
fix: A bug fix
docs: Documentation only changes
style: Changes that do not affect the meaning of the code
refactor: A code change that neither fixes a bug nor adds a feature
perf: A code change that improves performance
test: Adding missing or correcting existing tests
chore: Changes to the build process or auxiliary tools and libraries
```

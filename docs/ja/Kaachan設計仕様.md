# 👩 Kaachan 設計仕様

> **位置づけ：** 本ドキュメントはSlime FWの静的解析ツールKaachan（とその周辺）の実装詳細を記録する開発用資料。概要は [フレームワーク（案）](./🤤%20僕の考えた最強の次世代Webアプリケーションフレームワーク（案）.md) を参照。

---

## Fat Logic防止戦略

Logic層が最初から持つ最大のリスクは、**ドメイン分割（Lv6）前に際限なく肥大化すること**だ。「行数だけ監視してちゃんとドメイン切れと言う」だけでは機能しない。4つのアプローチを組み合わせて対処する。

### ① ドメインprefixによる命名規則の強制

Logic関数には**ドメインを示すprefixを必須**とする。`userCan*`・`orderCan*`・`paymentCan*` のように。Lv4でStore関数に `find*`/`create*` を要求したのと同じ発想の拡張で、命名するだけでドメイン境界の「下書き」が生まれる。Kaachanが違反を静的解析で検出する。

### ② `logic/` フォルダへの中間昇格

Lv6のドメイン分割は「store・workflow・logicをセットで切り出す」大仕事だ。その前に**ロジックだけ先に整理する中間ステップ**として `logic/` フォルダへの昇格を許可する。`logic/user.ts`・`logic/order.ts` のように関心事ごとに分割でき、これが将来のドメイン分割の雛形になる。Lv6移行の敷居が高くて踏み出せない状況の緩和にもなる。

### ③ 型依存グラフによる関心事分離の自動検出

各Logic関数が「どの型を参照しているか」はts-morphによるAST解析で取得できる。**互いに型依存が一切交差しない関数群は、異なるドメイン候補として機械的に検出できる。** Kaachanが検出して提示する：

```
⚠️ logic.tsで型依存が交差しないグループを検出しました
  Group A: userCanCreate, userCanUpdateProfile（User型系）
  Group B: orderCanPlace, orderCanShip（Order/Item型系）
  → logic/user.ts と logic/order.ts への分割を検討してください（prefix命名とも一致）
```

### ④ Kaachan と rulesファイルの役割分担

| 役割 | 担当 |
|---|---|
| 行数・prefix混在・型依存の非交差を検出（客観的事実） | Kaachan（静的解析） |
| 「なぜ分けるか」の文脈理解と具体的な分割案 | rulesファイル経由のAI |
| 「どこで切るか」の最終判断 | ユーザー ＋ AI との対話 |
| 統合・切り直しの兆候の検出（同じdomainの組の呼び出し、薄いdomain） | Kaachan（💡 Hintから上げない） |

AIの提案の形（候補・出所ラベル・現状維持）と統合・切り直しの扱いは、[ドメイン整理 設計方針](./ドメイン整理%20設計方針.md)が正本。

Kaachanが「何が起きているか」を検出し、rulesファイルが「どうすべきか」をAIに伝える。静的解析とAIの役割を明確に分担することで、どちらか単独では担えない部分を補い合う。

### エスカレーション段階（3段階）

| 段階 | 条件 | 種別 |
|---|---|---|
| 💡 Hint | 300行 / 関数10個 超過 | 情報提供 |
| ⚠️ Warning | 500行超過 または prefix混在 または 型依存グラフで非交差グループ検出 | 構造的問題あり |
| ❌ Error | `logic/`内の各ファイルが300行超 または prefix混在が未解消 | 移行を阻止 |

> 重大度の正は共通定義パッケージの `src/rules-catalog.ts`（`logic-size-hint` / `logic-size-warning` / `logic-folder-file-too-large`）。この表は説明用で、値を変えるときはそちらを編集する。

---

## ドメインの軸の検査（Lvに依らない）— 案

> **本節は案であり、Kaachanにはまだ入っていない。** 考え方は[ドメイン整理 設計方針](./ドメイン整理%20設計方針.md)が正本。

Kaachanの検査は2種類に分かれる。

| | 層の軸 | ドメインの軸 |
|---|---|---|
| 例 | `logic-imports`・`logic-throws`・`store-naming` | 行数・フォルダのファイル数の上限、`domain-pair-coordinated`・`domain-folder-thin` |
| 前提 | Slime Architectureの層ファイル（`route.ts`・`workflow.ts`…） | 無い。TypeScriptのプロジェクトなら何でも |
| 重大度 | Lvに連動する | Lvに依らない |

今のKaachanは、Lvを判定できない（`route.ts` が無い）と、どのルールも走らない。ドメインの軸の検査もLvに縛られているので、Webアプリ以外のプロジェクトでは何も検査しない。Webアプリ以外の実践例（`u83ism/emoji-rogue`）がKaachanを使えず、行数とフォルダのファイル数だけを見る検査スクリプト（約200行）を自作したのはこのためだ。

### 案

1. **Lvを判定できなくても、ドメインの軸の検査は走らせる。** Lvを判定できないときに止まるのは、層の軸の検査だけにする
2. **検査**：ファイルの行数とフォルダのファイル数の上限（💡 Hint → ❌ Error）、統合・切り直しの兆候（💡 Hintのまま）
3. **理由付きの例外**：上限を超えたまま残してよいのは、人間が裁可した理由を記録したときだけにする。ファイルは先頭のコメント、フォルダは例外の一覧ファイルに書く。理由が空なら例外にしない。ルールごと全部を切る `--disable-rule` とは別物
4. **重大度の持ち方**：`src/rules-catalog.ts` の重大度（`SeverityStep`）はLvを前提にしている。Lvに依らない重大度を持てる形を足す

### 決めたこと（2026-12-17）

- **既存のFat系ルールとの関係**：Fat系ルールは、ドメインの軸の検査を層ファイル向けに特化させたものと位置づける。層ファイル（`workflow.ts`・`parse.ts`・`logic.ts` と、`parse/`・`logic/` の中のファイル）はFat系ルールの段階（1ファイルのうちはWarningまで、フォルダへ昇格してからError）に従い、汎用の行数の検査からは外す。汎用の検査を足しても、同じファイルへの二重の指摘や、昇格の段階を飛ばすErrorは出ない
- **閾値は設定で変えられるようにする**：Slime Architectureは300行、emoji-rogueは200行（目安150）・フォルダ15ファイル（目安10）と、プロジェクトによって合う値が違うため

- **ファイルの行数の上限の既定値は300行**：Slime Architectureの `parse/`・`logic/` の中のファイルと同じ値にそろえる。小さく保ちたいプロジェクトは設定で下げる
- **行数の規則が無かった所も縛る**：`store.ts`・`client.ts`・`route.ts`・`app/`・`shared/` なども汎用の上限の対象にする。今の利用者（among-us-stats）にも新しい指摘が出始めうるが、行数で止めて分割を促すことが、Webアプリ以外の実践例で一番効いた部分だったため

- **目安とフォルダのファイル数の既定値**：ファイルの目安は200行（💡 Hint）。フォルダは、テスト以外のソースファイルが10を超えたら💡 Hint、15を超えたら❌ Error（emoji-rogueの実績値）
- **`app/route.ts` も汎用の行数の検査から外す**：専用の行数の検査（`app-route-size`、500行超で⚠️ Warning）を持つ層ファイルなので、上のFat系ルールと同じ扱いにする

ルールは共通定義パッケージ0.2.0の `src/rules-catalog.ts` に、ドメインの軸のルール（`axis: "domain"`）として登録した：`file-size-hint`・`file-too-large`・`folder-size-hint`・`folder-too-many-files`。Lvを判定できないときの重大度は `getLevelIndependentSeverity` で引く。

### 決めたこと（2026-12-31、KaachanのIssue #1・#2）

- **例外には、認めた大きさの上限も記録する**：理由だけの例外は、認めた後にどれだけ大きくなっても許可され続けた。記録した大きさを超えたら、元のErrorを再び出す。大きさの記録が無い例外は、理由が空のときと同じく、例外として扱わない
- **例外が許すのは、上限を超えることだけ**：目安のHintは、例外があっても出す
- **要らなくなった例外はErrorにする**（`unused-exception`、共通定義パッケージ0.3.0で追加）：上限以内に収まっている、対象が無い、検査の対象外のどれか。残しておくと、後で再び上限を超えたときに、新しい判断を経ずに昔の理由で許可される。消すだけで直り、設計の判断は要らない

### 決めること
- **走査の対象**：今は `.ts` だけを見ている。`.tsx` を含め、テストファイルを数から外す
- **目安のHintの出し方**：emoji-rogueでは、いま変更しているファイルにだけ出すと効いた。gitの状態を読むことになるので、オプションにするか、AIの手順に任せるか

---

## Fat Parse問題

Fat Logicと同じ構造的リスクが `parse.ts` にも存在する。mpywさんの[なんちゃってクリーンアーキテクチャ記事](https://zenn.dev/yumemi_inc/articles/ce7d09eb6d8117)で「FormRequestはcreate用とupdate用で別ファイルにする（共通化しない）」と指摘されていたように、parse.tsも肥大化しやすい。特にLv6以降でドメインが増えると「createUser・updateUser・listUsers・placeOrder…」が1ファイルに混在する問題が起きる。

`logic.ts` → `logic/` の中間昇格パターンと同じ対処が有効：

```
parse.ts      # 初期（閾値超過でparse/へ昇格を促される）
parse/
  createUser.ts
  updateUser.ts
  listUsers.ts
  placeOrder.ts
```

**Logic との差異：** parseは「同一スキーマを複数エンドポイントで使う」ケースが正当に存在するため、「共通化禁止」は課さない（共通化を許容したまま肥大化だけ検知する）。Kaachanの閾値・エスカレーション段階はlogicと同方針でよい。

---

## エラーHTTP境界マッピング

**DomainError / TechnicalError の二分類**を採用する（mpywさんの[進化的アーキテクチャ記事](https://zenn.dev/yumemi_inc/articles/ebc6e634fa57a1)の例外設計から着想）。

| 分類 | 意味 | HTTPコード |
|---|---|---|
| **DomainError** | LogicのResult err / 業務的な拒否（ビジネスルール違反） | 4xx |
| **TechnicalError** | 未捕捉throw / DB障害等（技術的障害） | 500 |

エラーコードは型として宣言し（Lv3〜5は `errors.ts`、Lv6以降は `domains/xxx/errors.ts`）、HTTPステータスとの対応表は `slime.config.ts` に置く。対応表は `satisfies Record<DomainErrorCode, number>` で全コードの登録を型で強制する。

```ts
// slime.config.ts
export default {
  errors: {
    USER_ALREADY_EXISTS: 409,
    OUT_OF_STOCK: 422,
  } satisfies Record<DomainErrorCode, number>,
}
```

| Lv | 業務上の拒否の表し方 |
|---|---|
| Lv3〜4 | workflowが型つきの `DomainError` を投げる |
| Lv5〜 | LogicとclientのResult errを、workflowが早期returnでrouteまで返す |

Slimeが自動カバーする範囲：Parse失敗→400 / Middleware拒否→401/403/429 / 業務上の拒否→対応表の4xx / 未捕捉throw→500。エラー応答はProblem Details（RFC 9457）形式で、拡張メンバー `code` にエラーコードを入れる。LogicとドメインはHTTPを一切知らなくて済む。

**Kaachanの検査：** workflowが素の `Error` を投げていたら警告する（業務上の拒否なら500になってしまうため）。Lv5以降は `DomainError` のthrowにも、`err()` で返すよう指摘する。重大度は `src/rules-catalog.ts` を参照。

---

## 依存方向静的検査

deptrac（PHP）や`dependency-cruiser`（JS/TS）相当の**ドメイン間・層間の依存方向チェック**をKaachan内で実行する設計。Lv6以降で有効になる。

### 検査対象ルール（レベル連動）

Kaachanが既に持つ制約ルールをimportグラフ解析で自動検証する：

| ルール | 検出方法 | 適用Lv |
|---|---|---|
| 依存宣言にないdomain間参照・宣言の循環の禁止 | importグラフ解析＋依存宣言 | Lv6〜 |
| domainからorchestrate/への参照禁止 | importグラフ解析 | Lv7〜 |
| WorkflowがORMを直接importしない | importグラフ解析 | Lv4〜 |
| infrastructureフォルダ外のORM直接操作禁止 | importグラフ解析 | Lv9〜 |

依存ルールはアーキテクチャレベルに連動して自動設定されるため、`slime migrate --to-level 7` でLvが上がると検査対象も自動で増える。

### 実装方針

`dependency-cruiser`を組み込む（外部依存として追加）か、Kaachan内で独自実装するかは要検討。

| 方針 | 利点 |
|---|---|
| `dependency-cruiser`を組み込む | ルール定義の標準化・既存のecoシステムと互換 |
| Kaachan内で独自実装 | Slime固有のルール体系（レベル連動）との統合が容易 |

現時点では`dependency-cruiser`を組み込む方向が有力。Slime固有のレベル連動ルールは`dependency-cruiser`の設定ファイルをSlimeが動的生成する形で対応できる。

---

## rulesファイル詳細設計

静的解析の限界として触れた「ドメインをどう切るか」「マイグレーションをどうやってするか」という問題に対し、rulesファイル経由で間接的に介入できる可能性がある。

**「FWからAIを呼ぶな」方針との整合性：** FWがAIをAPI呼び出しするのではなく、**AIが動く前提条件（rulesファイル）をFWが整備する**という構造であり、起動者はあくまでユーザー。矛盾しない。

### Lv5のrulesファイル例

```markdown
# Generated by slime export:rules (Level: 5)

## ドメイン分割の提案ルール
workflow.ts または logic.ts が 300行 / 関数10個 を超えている場合：
1. ユーザーにドメインモデリングを提案する
2. ビジネス上の関心事のまとまりをユーザーと一緒に言語化する
3. 候補のまとまり・名前（既存語彙／AI造語の出所ラベル付き）・現状維持の選択肢をそろえて提案し、ユーザーの承認を得てから構成を変える
4. Lv6移行を示唆する（`slime level:next` で構造確認）

## Slime Lv5 制約
- Logic関数はドメインprefixを付けること（userCan*, orderCan* など）
- Logic関数はResult型で返すこと（throwしない）
- Logic関数はテストを書くこと
- parseはDB接続不可
```

### KaachanとrulesファイルのHintの閾値を同期する

**KaachanのHintとrulesファイルの閾値を同じ数値に保つ**ことが重要で、「Kaachanが警告を出す」→「AIが提案を続ける」という一貫したメッセージをユーザーが受け取れる。

閾値は、rulesテンプレート（`rules/_content/lv*.md`）にKaachanの既定値と同じ数値を書いておく形で同期する。`export:rules` はテンプレートをそのまま出力し、数値を差し込む処理は持たない。閾値をCLIから変える手段もないので、ずれは生じない（閾値を変えられるようにするときは、差し込み処理と合わせて設計し直す）。

### rulesファイルの出力先

`export:rules` の出力先は、共有パッケージの `RULES_TARGETS`（`src/rules-targets.ts`）が正。対応ツールと配置先は [AI-rulesテンプレート 設計方針](./AI-rulesテンプレート%20設計方針.md) を参照。

| `--target` | 出力先 |
|---|---|
| `claude` | `CLAUDE.md` |
| `codex` | `AGENTS.md` |
| `gemini` | `.gemini/styleguide.md` |
| `cursor` | `.cursor/rules/slime.mdc` |

```bash
slime export:rules --target cursor   # .cursor/rules/slime.mdc のみ生成
slime export:rules --target claude   # CLAUDE.md のみ生成
slime export:rules                   # 全ターゲットを一括生成（デフォルト候補）
```

---

## opt-inのルール

検査項目の一覧で「opt-in」と書いたルール（`defer-suggestion` 等）は、既定では報告しない。誤検知が多くなりやすく、全員に出すとノイズになるためである。使うときは、ルールごとに明示して有効にする。CLIでは `--enable-rule defer-suggestion` のように指定し、設定ファイルでは `enabledRules` に列挙する（`enabledRules: ["defer-suggestion"]`）。

# IAPを既存セッションから実作業に使う

フックを設定する前に、今のCodexセッションからIAPのCLIを明示的に呼び、目的と実際の成果を照合する手順。最初の一件には、公開可能な文書やコードなど、今必要な成果を選ぶ。以下の作業例は導入説明用で、第三者の利用実績ではない。

## 準備するもの

Node.js 22.13以降と、この配布物の `checkpoint.mjs` を使う。追加パッケージやAPIキーは不要。CLI自身はモデルを起動せず、成果を読む・条件別に評価する部分は現在のCodexセッションが担う。

以下はmacOS/Linuxのシェル例。`iap_cli` は手元の既存ファイル、`iap_case` は今回使う専用フォルダーの絶対パスへ置き換える。既存案件の `.iap/contract.json` を上書きしない。サンプルの `guide.md` は、今回の実成果ファイルへ置き換える。

```sh
iap_cli='/absolute/path/to/iap-codex/checkpoint.mjs'
iap_case='/absolute/path/to/your-work'
node --version
mkdir -p "$iap_case/.iap"
```

この直接実行では `manage.mjs install` を使わない。`.codex/hooks.json`、`AGENTS.md`、Codexの信頼設定は追加しない。新しい案件は所有者が許可した場所に限る。

## 目的と、見る成果を先に決める

専用フォルダーの `.iap/contract.json` を次の形で保存する。これは省略のない入力例。完成条件は仕事に合わせて書き換え、着手前に合意した条件を、未達だからという理由で弱めない。

```json
{
  "format": "iap-codex-contract/0.1",
  "revision": 1,
  "purpose": "既存セッションからIAPを使う手順を、読者がたどれる文書にする。",
  "criteria": [
    {"id": "C1", "text": "準備、入力、評価、再開までの手順がある。"},
    {"id": "C2", "text": "確認できたことと未確認の効果を区別している。"}
  ],
  "excluded": ["フックや信頼設定の変更", "別案件への導入"],
  "files": ["guide.md"],
  "nextAction": "実際のguide.mdを読み、不足する手順を補う。"
}
```

`files` は案件フォルダー内の相対パス。1〜16件のUTF-8テキスト、各64,000バイト以下で、シンボリックリンクや外のファイルは使えない。画像やブラウザー表示は直接読めないため、確認した事実の記録を指定する。その記録の存在と、媒体への再接続・実行履歴の真正性は別。

### 成果が大きく、観測できないとき

64,000バイトは1ファイルごとの上限で、文字数ではない。日本語を含むUTF-8文書は、文字数が少なくても上限を超えることがある。まず `observe` の各ファイルの `status` と `error` を読む。`unobserved` / `unreadable_or_unsupported` はサイズ超過だけでなく、ファイルの種類・UTF-8・読み取り中の変更・シンボリックリンクなどでも返る。エラー名だけでサイズが原因と決めない。

次のコマンドで、指定した実ファイルのバイト数とSHA-256を確認できる。`artifact` は案件内の正本または観測用ファイルへ置き換える。これはサイズと同一性の確認で、IAPの観測成功や内容の正しさを証明するコマンドではない。

```sh
artifact="$iap_case/guide.md"
node --input-type=module - "$artifact" <<'JS'
import fs from 'node:fs';
import { createHash } from 'node:crypto';
const file = process.argv[2];
const data = fs.readFileSync(file);
console.log(JSON.stringify({
  file,
  bytes: data.length,
  withinSizeLimit: data.length <= 64_000,
  sha256: createHash('sha256').update(data).digest('hex')
}, null, 2));
JS
```

上限超過なら、正本を切り捨てたり上限を上げたりせず、次の順で扱う。

1. 正本を保持し、そのパス・バイト数・SHA-256と、観測不能だった事実を記録する。
2. 条件の判断に必要な内容を、意味のまとまりで分割するか、観測用の抜粋・投影へ保存する。どれも案件内の通常のUTF-8ファイルとし、各64,000バイト以下、`files` 全体で16件以内に収める。UTF-8文字の途中をバイト位置で切らない。
3. 分割なら元に連結して正本と一致するか、投影なら対象ID・件数・必要な全フィールドの値が元と一致するかを照合し、結果と正本SHAを残す。要約が同じ意味に見えることやハッシュの記載だけでは、対象の取りこぼしがない根拠にならない。
4. 目的・完成条件を弱めず、`contract.json` の `files` を新しい観測対象へ変更し、`revision` を上げる。`observe` → `template` をやり直し、今観測できたファイルの実在引用から条件別評価を作り直して `record` → `verify` へ渡す。残る未観測・未確認は `unknown` とし、`ready` にしない。

正本を別に読めていても、IAPが未観測のファイルを引用根拠にすると `quote_not_in_observed_source` で保存を拒否する。観測IDの差し替えや引用の作り替えで通さず、観測可能な根拠を整える。記録には「投影を観測・評価した」と書き、正本全体を直接観測できたことにはしない。分割・投影に伴う作成と照合も追加の手間として残す。

### 記録を保存するとき

`.iap/` は依頼・評価・引用を含むローカル記録になる。秘密や顧客情報を入れない。Gitを使う場合は保存前に除外を整え、追跡済みでないかも確認する。直接実行は `.gitignore` を自動追加しない。除外規則を足しても追跡済みファイルや過去の履歴は非公開にならない。`observe` の出力をCodexに読ませることも、通常のCodex処理の対象になる。

## 成果を読んで、途中評価を保存する

```sh
node "$iap_cli" handoff "$iap_case"
node "$iap_cli" observe "$iap_case"
node "$iap_cli" template "$iap_case"
```

新規案件の `handoff` が未評価なのは通常の開始状態。Codexに目的と実成果を読ませ、`template` が返したフィールド名・観測IDを保持して評価JSONを作らせる。たとえば次のように頼める。

各 `checks` と `scope` の `evidence` は、次のように `file` と `quote` を持つ配列にする。これは評価JSONの一部の例で、単独では `record` に渡さない。

```json
{
  "evidence": [
    {"file": "guide.md", "quote": "実際に観測した本文からの短い引用"}
  ]
}
```

`file` は今回の `observe` が読めたファイルのパス、`quote` はその内容に実在する完全一致の部分文字列（2,000文字以内）。上の名前と引用は実成果へ置き換える。`path` というキーでは保存できず、現行CLIでは `quote_not_in_observed_source` などが返る場合がある。引用が本文にあっても拒否されたら、引用先のキーが `file` かも確認する。入力形式は拒否出力の `assessmentHelp.evidence` でも確認できる。

> 今観測した実成果を条件ごとに評価してください。未完成はnot_met、観測できない点はunknown。各判断に実際のファイルから短い引用を付け、scopeと次の一手も記入してください。達成値を先に決めず、保存後の出力も確認してください。

評価案を `.iap/review-draft.json` に保存したら、標準入力で渡す。JSONの組み立てを本人の日々の仕事にしない。

```sh
node "$iap_cli" record "$iap_case" < "$iap_case/.iap/review-draft.json"
node "$iap_cli" verify "$iap_case"
```

`valid: true, ready: false` は評価の形式が有効でも仕事は未完了という状態。保存に成功したことだけで完了にはしない。`valid: false` なら `problems` を読み、実成果を再観測して評価を作り直す。終了コード0も、意味判断の正しさや依頼者の検収を認証しない。

### 評価入力を拒否されたとき

`disposition` は仕事の状態で、実行するコマンド名とは別に選ぶ。

| 値 | 選ぶ場面 |
| --- | --- |
| `revise` | 範囲内で作業や確認を続ける。未達・未確認の条件をそのまま残す |
| `needs_human` | 既存の依頼や権限では決められない判断がある。必要な判断と次の一手を記す |
| `ready` | 観測対象をすべて読め、全条件が`met`、範囲が`within`で、今回の区切りに達した |

`share` は共有文を生成するコマンドで、`disposition` の値には使えない。共有文は途中の`revise`や`needs_human`からも生成できる。共有するために条件を`met`へ変えない。

たとえば `invalid_disposition_or_next_action` で拒否されたら、出力の `assessmentHelp.disposition` と、空でない `nextAction` を確認する。拒否された評価は保存されず、既存の `.iap/assessment.json` は残る。ただし、その既存評価が現在の成果にも有効かは別に確認する。

1. エラー出力を残し、`observe`・`template`から実成果と現在の観測IDを読み直す。
2. 三つの状態と、具体的な`nextAction`を選び、各条件・範囲・引用も現在の成果に照らして評価する。
3. `record`へ渡し、`verify`の`valid`と`ready`を別々に読む。`stale_observation_or_contract`なら古い観測への評価を流用せず、再観測からやり直す。

`ready_with_unknown_or_unmet`なら、成功値で埋めず、必要な仕事を続けるか未達を残して`revise`にする。`ready`は媒体での公開・依頼者の検収・外部への送信を意味しない。

## 修正後と中断からの再開

実成果を修正したら `observe` と `template` から評価を更新する。古い評価JSONの観測IDだけを書き換えて流用せず、今の本文と引用を読み直す。

```sh
node "$iap_cli" observe "$iap_case"
node "$iap_cli" template "$iap_case"
# Codexが実成果から評価を作り直し、同じrecordとverifyへ渡す
node "$iap_cli" share "$iap_case"
node "$iap_cli" handoff "$iap_case"
```

`share` は共有文のローカル生成まで。送信や公開は別の操作で、共有先に合わせて自由記述を確認する。次のセッションでは `handoff` と実成果から再開する。目的が変わったなら、その変更を反映してから評価する。

## この使い方で分かること

手動CLI照合は、AIが明示的に呼んだ時点の目的と成果の対応を残す。本人の気づきに依存しない支援を目指すIAPの一部を、既存作業へ使う入口になるが、節目の呼出しを忘れる余地は残る。今回の手動実行だけでは、自動フックや本人の脱線検出・復帰効果を検証できない。

イベントで照合を促したい場合は、READMEのフック導入手順へ進む。Codexは非管理フックの正確な定義に対するレビューと信頼を要求する。[公式のフック信頼手順](https://learn.chatgpt.com/docs/hooks#review-and-trust-hooks)を参照し、直接CLIで使えたことをフックの信頼・自動発火の成功に置き換えない。

短いメモやIssueのチェックリストで十分な仕事もある。IAPでは条件・観測対象の選定、引用付き評価、変更後の再観測が増える。第三者の利用・負担差・時間短縮はこの手順だけでは測れない。まず今必要な一件で、準備と照合に増えた操作を含めて記録し、次に改善する一点を選ぶ。

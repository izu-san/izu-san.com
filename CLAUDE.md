# CLAUDE.md

いづさん（Izu-san）のポートフォリオサイト `izu-san.com` のリポジトリ。ユーザー向けの文章（Issue、コメント、コミットメッセージ、PR、README）は日本語で書く。

## 概要

- Astro による静的サイト。日本語（`/`）と英語（`/en/`）を同じ内容で同時公開する。
- 公開先は S3 + CloudFront。インフラは AWS CDK で管理する（`docs/infra.md`）。
- 本番: https://izu-san.com ／ プレビュー: https://preview.izu-san.com（Basic 認証あり）
- 作業は GitHub Issues（`izu-san/izu-san.com`）に紐付ける。共通の流れは `github-issue-work` スキル、このリポジトリの固有ルールは下の「Issue の作業」に従う（2026-11-30 に YouTrack の `ZJS` プロジェクトから移行。過去の `ZJS-N` はコミットや docs に履歴として残る）。

## 設計仕様書

- 設計仕様書は YouTrack の記事 `ZJS-A-1`「いづさん ポートフォリオサイト 設計仕様書」だった。YouTrack は VPS の廃止（2026-11-30）で使えず、参照できない。リポジトリに写しはない。
- 仕様の手がかりは、リポジトリ内の次の資料にある。作業前に関係するものを読む。
  - `docs/infra.md`: AWS の構成（旧仕様書 §8）、公開ワークフロー（§9.2）、ロールバック（§9.3）など
  - `CONTRIBUTING.md`、`README.md`: ブランチ運用、対象外（ブログ、問い合わせフォーム、会員登録、ライトテーマなど）
  - `.github/pull_request_template.md` のチェックリスト: 避ける表現（グラデーション、角丸カードの繰り返し、習熟度バーなど）
- 旧仕様書の章番号（§3 など）が docs やテンプレートに残っているが、本文は読めない。判断が旧仕様書の内容に依存するときは、推測で決めずサイト所有者に確認する。
- 新しく決めたことは `docs/` に書く（Issue のコメントだけに残さない）。

## ブランチ運用

- `main`: 本番公開用（GitHub の既定のブランチ）。push で本番公開される。
- `preview`: 共有プレビュー用。push でプレビュー公開される。
- 作業ブランチ `<Issue 番号>-<短い英語の説明>` → `preview`（`--no-ff`）→ 表示確認 → `preview` から `main` へ PR（マージコミット、squash しない）。
- `main` への直接 push は禁止（GitHub のブランチ保護で PR 必須、管理者にも適用）。小さな修正でも作業ブランチ → `preview` → PR を経由する。
- PR では検証のみを行い、AWS 権限を付けない。マージはサイト所有者が行う。
- PR のマージ後は、マージコミットが `main` にしか無く、`preview` が必ず `main` より遅れる。サイト所有者への確認なしで、`main` を `git pull --ff-only` で最新にし、`preview` に `main` を取り込んで `git push origin preview` し、`gh run list` で verify の結果を確認する。`preview` は削除しない。ほかの Issue の未反映の変更が `preview` に載っている場合だけ、取り込む前にサイト所有者へ扱いを確認する。

## Issue の作業（github-issue-work の固有ルール）

`github-issue-work` スキルの手順のうち、次をこのリポジトリ向けに置き換える・足す。

- パブリックリポジトリなので、Issue・コメント・PR は誰でも読める。非公開の会社名、個人情報、プレビューの認証情報、AWS のアカウント固有の値を書かない。
- Issue テンプレート（`.github/ISSUE_TEMPLATE/`）は外部からの報告用。作業用の Issue は `gh issue create --body-file` で作ってよい。
- ブランチは `main` から切る: `git switch main` → `git pull --ff-only` → `git switch -c <N>-<短い英語の説明>`（例: `12-add-profile-section`）。
- コミットメッセージの末尾に `(#N)` を付ける（例: `プロフィールセクションを追加 (#12)`）。Dependabot の更新 PR・コミット（`chore(deps): ...`、`chore(ci): ...`）には付けない。
- ロジック・インフラ・認証に関わるコミットの前に、`/security-review` などでシークレットの混入（プレビューの認証情報、AWS キー）と権限の広がりを確認する。
- UI を作る・直すときは、`.claude/skills/` の `impeccable` などのデザインスキルを使ってよい。避ける表現（上記「設計仕様書」）と対象外に反しない。
- 仕様に関わる決定（配色・書体・バージョン固定など）をしたら、反映先の docs と文案をサイト所有者に提案し、了承後に書く。報告のコメントに、更新した docs と要点を書く。
- レビュー待ちにする手順（スキルの 6 の 2 を置き換える）。PR は作業ブランチから出さず、`preview` を head、`main` を base にする。
  1. 作業ブランチを `git push -u origin <ブランチ>` で push する。
  2. `preview` に反映する前に、`git fetch` のうえ `git log origin/main..origin/preview` で、`main` に未反映のほかの変更が載っていないか確かめる。載っていれば、内容をサイト所有者に伝えて扱いを確認する。
  3. `preview` への反映をサイト所有者に提案し、了承を得てから行う: `git switch preview` → `git pull --ff-only` → `git merge --no-ff <ブランチ>` → `git push origin preview`。
  4. `gh run list` / `gh run view` でプレビュー公開の Actions の結果を確かめ、失敗したらログを読んで直す。サイト所有者にプレビューでの表示確認を頼む。
  5. 表示確認が済んだら、`gh pr create --base main --head preview` で PR を作る。タイトルは `<日本語のタイトル> (#N)`。本文は `.github/pull_request_template.md` の項目に沿って書き、先頭に `Closes #N` を書く。`preview` に複数の Issue の変更が載っているときは、`Closes` を Issue ごとに並べる。すでに `preview` から `main` への PR が開いていれば、新しく作らず本文を更新する（本文の更新は全置換なので、今の本文を `gh pr view --json body` で読んでから行う）。
  6. `gh pr checks` で PR の検証（型・コンテンツ・日英の必須項目・ビルド）を確かめる。PR では公開されない。失敗したら作業ブランチで直し、3 から繰り返す。
  7. PR の URL を Issue のコメントに残し、ラベルを `レビュー待ち` にする。マージはサイト所有者が行う（`gh pr merge` は使わない）。`main` へのマージで本番公開される。
- マージ後の後始末（スキルの 7 に足す）。上の「ブランチ運用」のとおり `preview` に `main` を取り込む。作業ブランチは消すが、`main` と `preview` は消さない。本番公開の Actions が成功したか `gh run list` で確かめ、必要に応じて公開内容（HTTPS、日英ページ、404）を確認する。
- 作業時間の記録（旧 YouTrack の `log_work`）はしない。

## 確認コマンド

Node.js は `.nvmrc`、pnpm は `package.json` の `packageManager` で固定している。

```bash
pnpm install --frozen-lockfile  # 依存関係の取得（ロックファイルどおり）
pnpm check                      # 型チェック（astro check）。コンテンツの検証も含む
pnpm test                       # スキーマ検証のテスト（翻訳の欠落などを検出）
pnpm build                      # 静的ファイルを dist/ に生成
pnpm verify                     # check・test・build をまとめて実行（CI と同じ検証）
pnpm dev / pnpm preview         # 開発サーバー / ビルド結果の確認
```

コンテンツのスキーマは `src/lib/schemas.ts`、データは `src/content/`。日英の欠落や空欄、定義外の項目は `pnpm check` と `pnpm build` で失敗する。

## 守ること

- 日英は同じ内容を揃える。片方だけの変更で終わらせない。
- シークレット、プレビューの認証情報（ハッシュを含む）、AWS キー、非公開の会社名、個人情報をコミットしない。パブリックリポジトリである。
- 対象外（ブログ、問い合わせフォーム、会員登録、ライトテーマなど）を実装しない。
- AWS・DNS・GitHub の設定変更は、実行前にサイト所有者へ確認する。既存の MX・TXT などの DNS は変更しない。
- ライセンス: ソースコードは MIT、掲載コンテンツ（`src/content/`、`src/assets/` など）は All rights reserved。
- エージェント関連のディレクトリ（`.claude/agents/`、`.claude/skills/` など）は追跡しない（`.gitignore` 参照）。作業の手順は、グローバルの `github-issue-work` スキルとこのファイルに置く。

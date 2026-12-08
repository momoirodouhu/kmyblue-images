# kmyblue-images

[kmycode/mastodon](https://github.com/kmycode/mastodon) (kmyblue) のマルチアーキテクチャ Docker イメージ（`linux/amd64`, `linux/arm64`）を宣言的にビルド・公開するリポジトリです。

## 仕組み

1. **Renovate による自動追従**
   - `versions/latest.txt`: 最新の `kmyblue` リリース（メジャー更新含む）を自動追従します。
   - `versions/prev.txt`: 1 つ前のメジャー系統を自動追従します。
2. **PR 時のビルド検証**
   - `pull_request` で `amd64` / `arm64` のビルドとスモークテストを実行し、通過後に Renovate が自動マージします。
3. **マージ後の公開＆リリースノート統合**
   - `main` へのマージで GHCR (`ghcr.io/momoirodouhu/kmyblue-images`, `-streaming`) へ push し、GitHub Release を作成します。
   - リリースノートには `kmycode/mastodon` の変更点に加え、追従先である本家 `mastodon/mastodon` のリリースノートも自動で統合されます。
4. **メジャー繰り上げ時の自動シフト**
   - `versions/latest.txt` のメジャーバージョンが上がった際、ワークフローが自動で `versions/prev.txt` と `renovate.json` の `allowedVersions` を旧メジャーへ繰り上げます。

## リポジトリ初期設定（GitHub 上）

- **Settings → General → Pull Requests**: `Allow auto-merge` を有効化（Renovate の `platformAutomerge` 用）
- **Settings → Actions → General → Workflow permissions**: `Read and write permissions` を有効化（GitHub Release 作成・メジャー繰り上げコミット用）
- **Branch protection / Ruleset (`main`)**: `build` ジョブを必須ステータスチェックに設定（任意）
- **Renovate**: [Mend Renovate App](https://github.com/apps/renovate) をリポジトリにインストールして自動追従（またはセルフホスト Renovate）

# AGENTS.md

Apple Silicon Mac 1台分の設定を `mise bootstrap` で宣言するリポジトリ。

宣言は `mise.toml` に集約し、手順は README.md に書く。

## 前提

- mise は 2026.9.12 以上が必要（`min_version`）。PATH 上に別の mise があり得るので、作業前に `command -v mise` と `mise --version` を確認する。
- Homebrew 本体は使わない。`brew:` / `brew-cask:` は mise が `/opt/homebrew` へ直接入れる。`brew` コマンドや Homebrew のインストールを前提にした hook・スクリプト、`brew:mise` を足さない。
- 公開リポジトリなので、秘密値・トークン・個人のローカル設定を入れない。`config.fish`・`.gitconfig`・`~/.ssh/config` は marker ブロックだけを管理し、ブロック外はマシンごとの領域として触らない。
- `mise.toml` に `[tools]` は書かない。リポジトリの `[tools]` はリポジトリ配下でしか有効にならず、マシン全体には適用されない。全体で使う CLI は `[bootstrap.packages]` に書き、Homebrew 本家にないものは `dotfiles/mise/config.toml` の `[tools]` に書く。mise の registry にあれば名前で、なければ `github:` で書く。bun・go・node のようなランタイムも `dotfiles/mise/config.toml` に書く。
- `auto_update` のような global_only の設定は、`mise.toml` の `[settings]` に書いても無視される。`dotfiles/mise/config.toml` に書く。このファイルは `~/.config/mise/config.toml` に symlink するので、`mise use -g` の変更もそのままリポジトリの差分になる。

## 構成

- `mise.toml`: パッケージ、macOS defaults、Dock、LaunchAgent、ログインシェル、dotfiles、bootstrap タスク、`doctor.checks`。
- `dotfiles/`: `[dotfiles]` の source。Karabiner はディレクトリごと、`fish_plugins` はファイルを symlink で管理する。GUI や `fisher install` の変更がそのままリポジトリの差分になる。Karabiner の `automatic_backups/`・`assets/` は `.gitignore` で除外している。

## 検証

変更後に実行する。どれも書き換えを伴わない。

```bash
mise bootstrap status
mise bootstrap --dry-run
mise doctor project
git diff --check
```

- `mise run bootstrap` と `mise bootstrap`（`--dry-run` なし）は検証ではない。Fish プラグインや dotfiles、macOS 設定を書き換える。頼まれていなければ実行しない。
- このマシンでの dry-run 成功は、新しい Mac での成功を意味しない。導入済みの Formula は定義の評価が省かれ、`status` も `installed` と表示する。新しい Mac での導入を確かめていない範囲は、報告で明記する。

## パッケージを足すとき

- 自分で更新するツール（claude・codex・agy）は、`[bootstrap.hooks.post-packages]` で、`~/.local/bin` になければ公式インストーラを実行し、更新はツールに任せる。mise で入れると更新が `minimum_release_age` の分だけ遅れ、ツールの自動更新も切る必要がある。自分で更新しないツール（git-surgeon）は、`dotfiles/mise/config.toml` の `[tools]` に書き、`tool_update.global_auto` で mise に更新させる。
- サードパーティ tap の Formula は、`[bootstrap.packages]` に `brew:owner/tap/name` で書いてよい。Cask と同じく、hook で入れた Ruby 3 で定義を評価する。mise は bottle を使わずに Formula の install 処理を実行するので、Homebrew と同じには動かない。ダウンロードしたバイナリをそのまま置く Formula（ax）は、実行権のないファイルが入る。足す前に `mise bootstrap packages apply <package>` で入れて、コマンドが動くか確かめる。GitHub Releases のバイナリを置くだけの CLI は、Ruby が要らない `github:` で `dotfiles/mise/config.toml` に書く。
- tap の Cask は、定義の評価に Ruby 3 が要る。macOS の Ruby は 2.6 なので、`[bootstrap.hooks.pre-packages]` で mise の Ruby 3 を入れ、mise はそれを見つけて使う。hook は apply のときしか動かないため、新しい Mac で最初の bootstrap より前に実行した `status` と `--dry-run` は失敗する。mise の DSL が対応していない記述があると、Ruby があっても失敗する。
- `[bootstrap.packages]` は種類ごとにアルファベット順を保つ。
- keg-only の Formula は `/opt/homebrew/bin` にリンクされない。curl は macOS にあるため keg-only で、入れても `/usr/bin/curl` が使われていた。足す前に `https://formulae.brew.sh/api/formula/<name>.json` の `keg_only` を確かめる。
- エージェントのスキルは、`npx skills add -g` で入れたままにせず、`mise.toml` の `skills` タスクに出所と名前を書く。タスクは `~/.agents/skills` にないものだけを入れる。

## パッケージを外すとき

- `[bootstrap.packages]` から消しても、入っているパッケージは残る。`mise bootstrap packages prune --dry-run` で消える対象を確かめてから `prune` し、残った空の `Cellar/<name>/` を `mise run cleanup` で消す。どちらも頼まれたときだけ実行する。
- `packages upgrade` は古い版を Cellar に残す。`mise run cleanup` は、`opt/<name>` のリンク先以外の版を消す。ただし upgrade 後も `/opt/homebrew` 配下のリンクが古い版を指したままのことがある（openssl@3・libx11）。リンクが向いている古い版は消さずに残し、`opt/<name>` が最新の版を指していない Formula は丸ごと飛ばす。`--dry-run` で対象を確かめてから、頼まれたときだけ実行する。残った版を手で消すときは、消したあとにリンク先のないリンクが残っていないか調べる。

## dotfiles を変えるとき

- `mise dot apply` と `mise bootstrap` は、対象を指定しないと宣言された dotfiles をすべて適用する。marker ブロックの外は残り、実ファイルを symlink に置き換える操作は拒否される。このマシンに適用するときは、`mise dot apply <target> --dry-run` で確かめてから対象を絞る。`--force` を使う前に既存ファイルを退避する。
- `mise dot add --source <相対パス>` は相対パスの symlink を作り、リンクが壊れる。追加後は `readlink <target>` と `test -e <target>` でリンク先が存在するか確かめ、壊れていれば `mise dot apply <target>` で作り直す。
- symlink の source を移動・改名すると、既存マシンのリンクが切れる。
- パッケージは dotfiles より先に入る。Karabiner のインストーラが `~/.config/karabiner` を先に作るため、新しい Mac では `--force-dotfiles` を付けて bootstrap する。
- `fisher update` は、取得に失敗したプラグインを `fish_plugins` から消す。bootstrap タスクはこれに備えて実行前の一覧を控え、変わっていたら元に戻して失敗させる。この処理は消さない。変えたときは、成功時に一覧が変わらないことと、失敗時に元に戻ることを確かめる。

## 文書とコミット

- README は日本語。手順を変えたら README も直す。
- コミットメッセージは英語（Conventional Commits）。

# Web開発環境 (web-dev: igakutteru / monosite)

Zola製ブログ `monosite` も同じコンテナで開発する。`dev web monosite` で開く。
Zola・Pagefind・翻訳用Pythonの導入と検証は [monosite.md](monosite.md) を参照。

`web-dev` は、Node + Python のWebアプリ開発用のコンテナ。最初のプロジェクトは
[igakutteru](https://github.com/0-0mfuji/igakutteru) (医師国家試験の問題検索サービス: React 19 + Vite / Hono on Cloudflare Workers /
Drizzle + Turso / Pythonのデータパイプライン)。**サーバーを作り直しても、この手順で再現できる。**

> 名前の `web` は、用途 (Webアプリ開発) の意味。`dev --web` (DeepSeek HarnessのWeb UI) とは別物。
> プロジェクトは `dev web igakutteru` のように、`グループ/プロジェクト` で開く ([usage.md](usage.md#1つのコンテナに複数のリポジトリを置く))。

## ritoi

### Hono からローカル Turso への HTTP 接続を確認する

Mac のこのリポジトリから実行する。開発サーバーが停止中でも実行できる。

```sh
./scripts/ritoi-turso-check
```

ritoi を開いている DSH や Codex からは、`web-dev` 内の同じ確認コマンドを
直接実行する。SSH は不要。

```sh
~/.local/bin/ritoi-turso-check --local
```

`web-dev` 上で `turso dev` を起動し、ritoi の Hono に
`/api/health/ready` をリクエストする。Hono は
`http://127.0.0.1:18080` の libSQL に接続し、成功するとコマンドに
`200 OK` が表示される。テスト用 DB とサーバーは終了時に片付ける。
`dev web ritoi` で使う開発 DB とポートはそのまま使える。

`web-dev` には ritoi の pnpm 依存関係、Turso CLI、`sqld` が必要。
コンテナを作り直して `sqld` が見つからない場合は、`web-dev`
（x86_64 Linux）で以下を一度実行する。

```sh
(
  set -eu
  version=0.24.32
  archive=libsql-server-x86_64-unknown-linux-gnu.tar.xz
  url="https://github.com/tursodatabase/libsql/releases/download/libsql-server-v$version/$archive"
  work_dir=$(mktemp -d)
  trap 'rm -rf -- "$work_dir"' EXIT
  cd "$work_dir"
  curl -fsSLO "$url"
  curl -fsSLO "$url.sha256"
  sha256sum -c "$archive.sha256"
  tar -xf "$archive"
  mkdir -p "$HOME/.local/bin"
  install -m 0755 "$(find . -type f -name sqld -print -quit)" "$HOME/.local/bin/sqld"
)
```

## 目次

- [構成と、入れるもの](#構成と入れるもの)
- [ゼロから作る手順](#ゼロから作る手順)
- [動作確認](#動作確認)
- [日々の使い方](#日々の使い方)
- [うまくいかないとき](#うまくいかないとき)
- [実機での確認状況](#実機での確認状況)

## 構成と、入れるもの

コンテナ (`web-dev`、`provision/agents.sh` の `install_web`) には、**どのWebプロジェクトでも要る道具だけ**を入れる。
プロジェクト固有の依存は、プロジェクトの lockfile で入れる。

| 層 | 内容 | 管理するところ |
| --- | --- | --- |
| コンテナ | Node 22、corepack (pnpm)、`uv` + Python 3.12、`git-lfs`、`gh`、`zip` / `unzip`、`turso` (版とSHA-256を固定)、GPU (`libcuda1`) | `dotfile_infra/provision` |
| プロジェクト (JS) | pnpm 11.0.3 (`packageManager`)、React 19 / Vite 8 / Tailwind 4 / DuckDB-Wasm / Storybook / wrangler (devDependency) / Playwright | `pnpm-lock.yaml` |
| プロジェクト (Python) | `pipeline/requirements.txt` (duckdb、lindera-python、torch、transformers、spacy ほか) | `pipeline/.venv` |
| 秘密 | `.env`、`apps/worker/.dev.vars` | **Git管理外。手で置く** |
| 生成物 | `data/igakutteru.db` (gitignore) | `pipeline/build.py` で作るか、Macから持ち込む |

入れない / 使わないもの:

- **Ollama**: `llm_tagger.py` の `qwen3:14b` は、GPUのVRAM (8GB) に対して重い。OpenAI などのAPIプロバイダーを使う。
- **vllm**: `requirements.txt` でコメントアウトされている。

## ゼロから作る手順

前提: [server.md](server.md) のホスト構築と、[environments.md](environments.md) の `tofu apply` が済んでいること。

### 1. コンテナを作る (サーバー上)

`~/dotfile_infra/terraform.tfvars` の `dev_instances` に、`terraform.tfvars.example` の `web` を写す。

```hcl
web = {
  cpu       = 8
  memory    = "16GiB"       # Vite / torch / DeepSeek Harness のビルド (12GiB以上) 用
  disk_size = "150GiB"      # .git 2GB + data/ 14GB + node_modules + venv(torch)
  ip        = "<webのIP>"  # 他と重ならない値に
  web_port  = 8015          # スマホ用 (DeepSeek HarnessのWeb UI)
}
```

```sh
cd ~/dotfile_infra && git pull
tofu plan        # 追加1・削除0 を確認
tofu apply
```

`~/.config/dev/provision.env` の `MOBILE_MAP` に `web-dev:8015` を足す。

### 2. 中身を整える (サーバー上)

```sh
./provision/run web-dev
```

初回は DeepSeek Harness のビルドがあり、数分かかる (16GiBの上限が要る)。ログに次が出る。

```
[provision] web: node v22.x / uv 0.13.1 / python 3.12.x / git-lfs x.y.z: ok
[provision] turso 1.0.34: installed
```

### 3. Mac: SSH

`~/.ssh/config.local` (Git管理外) に足す。

```
Host lang-dev cpu-dev os-dev video-dev web-dev     # 共通設定の行に web-dev を足す

Host web-dev
    HostName <webのIP>        # tfvars の web の ip
```

[config/projects.conf](../config/projects.conf) の `web/igakutteru` 行は、すでに入っている。

```
web/igakutteru  web-dev  ~/src/igakutteru  web-dev  git@github.com:0-0mfuji/igakutteru.git  git  -  5173=dev:web,6006=storybook
```

- `vcs` は `git` のまま。igakutteru は `git worktree` (`.claude/worktrees`) を使うので、jj の colocate にしない。
- `preview` 列の `5173=dev:web,6006=storybook` は、ViteとStorybookをコンテナ内で起動し、それぞれSSHトンネルでMacのブラウザに開く指定。起動済みなら再利用する。

### 4. clone して、LFS を取る

```sh
dev --zed web igakutteru        # 自動clone (privateはMacのsshエージェントを転送)
# コンテナ内で
cd ~/src/igakutteru && git lfs pull      # data/ontology.duckdb (LFS)
```

### 5. 秘密を置く (Macから)

**Git管理外のファイル。リポジトリにも、チャットにも貼らない。** 秘密なので、自動では配置しない (自分で実行する)。
無くても、clone・インストール・テスト・Viteの起動までは動く。Worker (`pnpm dev`) と、APIキーを使うパイプラインの段階で必要になる。

```sh
scp ~/home/igakutteru/.env                 web-dev:~/src/igakutteru/.env
scp ~/home/igakutteru/apps/worker/.dev.vars web-dev:~/src/igakutteru/apps/worker/.dev.vars
```

`.dev.vars` の `WEB_ORIGIN` は、Viteのoriginと一致させる (既定 `http://localhost:5173`)。Macのブラウザから
トンネルで開くので、そのままでよい。

### 6. JS の依存と Playwright (コンテナ内)

```sh
cd ~/src/igakutteru
pnpm install --frozen-lockfile
pnpm --filter web exec playwright install --with-deps chromium     # テスト用。aptの依存も入る (sudo)
```

### 7. Python のパイプライン (コンテナ内)

```sh
cd ~/src/igakutteru/pipeline
export UV_HTTP_TIMEOUT=600     # torch のCUDAライブラリは大きく、既定の30秒だとタイムアウトする
P=.venv/bin/python
uv venv --python 3.12 .venv
# torch は、ホストのドライバ550 (CUDA 12.x) に合わせて cu126 の索引から先に入れる (PyPIの既定は CUDA 13 で動かない)
uv pip install --python $P torch --index-url https://download.pytorch.org/whl/cu126
# owlready2 (sdist) は、ビルド環境の packaging が古く失敗する。先にビルド用を入れ、そのパッケージだけビルド分離を外す
uv pip install --python $P "setuptools>=77" "packaging>=24.2" wheel
uv pip install --python $P -r requirements.txt -r requirements-control-plane.txt --extra-index-url https://download.pytorch.org/whl/cu126 --no-build-isolation-package owlready2
# テスト用。pyarrow は reference candidate corpus のテストでも必要
uv pip install --python $P 'pytest>=9,<10' pyarrow 'mistralai>=2,<3'
$P -c "import duckdb; c=duckdb.connect(); c.execute(\"INSTALL vss FROM 'https://extensions.duckdb.org'\"); c.execute('LOAD vss')"
$P -c "import duckdb, torch; print(duckdb.__version__, torch.__version__, torch.cuda.is_available())"   # 1.5.6 2.14.1+cu126 True
```

リポジトリの README にある ipadic 辞書の取得と `web/public/ipadic.zip` の作成も、同じ手順で行う (初回のみ)。

2026-10-22 のコードは `mistralai.client.models` (SDK 2系) を使う一方、
`requirements-ocr-worker.txt` は SDK 1系を指定している。同じ `.venv` に重ねると
パイプライン本体のOCRテストが壊れるため、このワーカー用requirementsは本体環境に重ねない。
この制約の不整合は検証記録にも記載している。

### 8. データを用意する (Macから持ち込む)

clone では取れない、**gitignore されたデータ**がある (問題DB、辞書、画像、パイプラインの中間ファイルなど)。秘密ではないので、
Macから持ち込める。[scripts/push-ignored](../scripts/push-ignored) が、圧縮 (zstd) してバッチごとに送る。

```sh
# Macで実行。まず、何がどれだけ送られるかを確認する
scripts/push-ignored --dry-run \
  --exclude '^web/public/igakutteru\.db$' --exclude '(^|/)local\.db' --exclude '^\.claude/' \
  web-dev ~/home/igakutteru '~/src/igakutteru'
# 問題なければ、--dry-run を外して実行する (数十分かかる。Macをスリープさせない)
```

- **送らないもの** (既定): 秘密 (`.env*` / `.dev.vars` / 鍵)、`node_modules` / `.venv` / `dist` / `.wrangler` などの依存・ビルド成果物・キャッシュ。
  `--exclude REGEX` で、さらに外せる。上の例の3つは、Vite が再生成するコピー、`turso dev` が作り直すローカルDB、Mac固有の `.claude/` の設定。
- 100MB以上のディレクトリは、1つずつ別のバッチ。完了したバッチは `~/.config/dev/push-ignored/web-dev-igakutteru.done` に記録され、
  **途中で切れても、再実行で続きから**送る。最初から送り直すときは、このファイルを消す。
- 受け側は `tar --skip-old-files`。既にあるファイル (gitで取れたもの含む) は上書きしない。
- 受け側に `zstd` が要る (provision が入れる)。

`web/public/images` は、Macでは絶対パスのシンボリックリンクなので、web-dev では相対パスで作り直す。

```sh
ssh web-dev 'cd ~/src/igakutteru && ln -sfn ../../data/images web/public/images'
```

**照合する** (件数とサイズ。Macのファイルシステムと違うので、`du` ではなく実ファイルで比べる)。

```sh
# Mac
cd ~/home/igakutteru && for d in data/question data/drug_pipeline_runs data/ontology_raw data/images; do
  printf '%s ' $d; find $d -type f ! -name .DS_Store | wc -l | tr -d ' '; done
# web-dev (件数が同じならOK)
ssh web-dev 'cd ~/src/igakutteru && for d in data/question data/drug_pipeline_runs data/ontology_raw data/images; do printf "%s " $d; find $d -type f | wc -l; done'
```

Macのデータを使わず、コンテナで作るなら `cd pipeline && .venv/bin/python3 build.py` (パイプラインの全工程は、APIキーなどの秘密が要る)。

### 9. 開発サーバーを起動する

```sh
dev web igakutteru        # Zed + Web UI + Vite + Storybook (通常 localhost:5173 / :6006)
dev --preview web igakutteru    # Vite + Storybook
```

Worker (臨床ノートなどのサーバー同期) も使うときは、コンテナ内でルートから `pnpm dev` (`turso dev` + `wrangler dev`)。
Worker を起動せずに `/notes` を開くと `Failed to fetch` になる。

## 動作確認

Macとのコード・データ照合およびテスト結果は [2026-10-22 の検証記録](web-validation-2026-10-22.md) を参照。

サーバーでしか確認できない項目。上から順に。

| # | 確認 | 期待する結果 |
| --- | --- | --- |
| 1 | `./provision/run web-dev` | 終了コード0。`web: ... ok`、`turso ... installed` |
| 2 | コンテナ: `node -v; pnpm -v; uv --version; git lfs version; turso --version` | すべて版が出る (pnpm は `packageManager` の版を初回に取得) |
| 3 | `dev --zed web igakutteru` | `~/src/igakutteru` がcloneされ、Zedで開く |
| 4 | `git lfs pull` 後に `ls -lh data/ontology.duckdb` | 数百MB (LFSのポインタ=数百バイトではない) |
| 5 | `pnpm install --frozen-lockfile` | エラーなし |
| 6 | `pnpm --filter web test` / `pnpm --filter @igakutteru/worker test` | vitest が通る |
| 7 | `pnpm --filter web lint` | エラーなし |
| 8 | `dev --preview web igakutteru` | Macの localhost:5173 が 200、画面が出る |
| 9 | `pipeline/.venv/bin/python3 -c "import torch; print(torch.cuda.is_available())"` | `True` |

パイプラインも含めて検証する場合は、プロジェクトのルートで以下を実行する。
`pnpm test` だけでは Worker のテストしか実行されない。

```sh
pnpm --filter @igakutteru/worker test
pnpm --filter web test
pipeline/.venv/bin/python3 -m pytest pipeline --runslow -q
pnpm design:test
node --test scripts/agent-staging-preflight.test.mjs
pnpm --filter web lint
pnpm lint:design
pnpm lint:storybook
pnpm build:web
pnpm --filter web test:navigation
pnpm --filter web test:visual
pnpm --filter web test:question-import-real
pnpm --filter web test:design
```

`--runslow` はモデルをロードするテストも含める。公式PDFを使うテストには `data/question/` が必要。
`test:design` は先に Storybook をビルドするため、そのビルドが失敗するとブラウザテストには進まない。
実GitHubを書き換える Worker のE2Eは、専用のトークンとテストブランチを指定しない限りスキップされる。
長時間の検証は `systemd-inhibit` で自動Suspendを抑止する。

## 日々の使い方

```sh
dev web igakutteru        # Zed + Web UI + Vite + Storybook
dev --preview web igakutteru
```

- Viteのトンネルは、開いている間は自動Suspendを止める。4時間で閉じる (`DEV_WEB_TUNNEL_TTL`)。
- 長いビルド・torch の計算は、CPU / GPU の使用で自動Suspendを止める (GPUは使用率で検知)。
- GPU (VRAM 8GB) は、`video-dev` / `blender-dev` と分け合う。重い計算は、1つずつ。
- ブランチ運用とデプロイ (`staging` / `main`) は、igakutteru の `CLAUDE.md` / `DEPLOY.md` に従う。
  Cloudflare は `wrangler login` (ブラウザが要る) ではなく、環境変数 `CLOUDFLARE_API_TOKEN` を使う。

## うまくいかないとき

| 症状 | 確認 |
| --- | --- |
| provision が `web: apt install FAILED` | ログのパッケージ名。Debianの版で名前が違うことがある (`WEB_PKGS`) |
| provision が `turso: checksum FAILED` | `versions.env` の `TURSO_VERSION` と `TURSO_SHA256` |
| `provision` が DeepSeek Harness のビルドで落ちる (SIGKILL) | メモリ上限。12GiB以上 (推奨16GiB) |
| clone が失敗する | Macのsshエージェントに鍵があるか (`ssh-add -l`)。privateリポジトリは、エージェント転送で認証する |
| `data/ontology.duckdb` が数百バイト | `git lfs pull` を実行していない (`git lfs install` は provision 済み) |
| `pnpm` が見つからない / 版が違う | `corepack enable` 済みか。`packageManager` の版が、初回に取得される |
| Viteが開かない | コンテナの `~/.cache/preview-5173.log`。`node_modules` があるか。`--host 127.0.0.1` が効いているか |
| `/notes` で `Failed to fetch` | Worker が未起動。ルートで `pnpm dev`。`WEB_ORIGIN` とViteのoriginが一致しているか |
| `torch.cuda.is_available()` が False | `nvidia-smi` が通るか。torchが CUDA 13 のビルドになっていないか (cu126 の索引で入れ直す) |
| `playwright install --with-deps` が失敗 | Debian 13 のaptパッケージ名の違い。エラーに出る不足ライブラリを `apt install` する |
| `requirements.txt` が `Failed to build owlready2` | ビルド環境の `packaging` が古い。上の手順7のとおり、先に `setuptools>=77 packaging>=24.2 wheel` を入れて `--no-build-isolation-package owlready2` |
| torch の取得が `operation timed out` | `export UV_HTTP_TIMEOUT=600` |
| `requirements.txt` が解決しない | Python 3.12 か。torch / spacy / transformers の組み合わせ。まず `requirements-control-plane.txt` だけ入れる |

## 実機での確認状況 (2026-10-21、web-dev を新規構築)

確認できたこと:

- `tofu apply` (追加1・削除0)、`./provision/run web-dev` が `EXIT=0`。node 22.23.3、uv 0.13.1、Python 3.12.15、git-lfs 3.6.1、turso 1.0.34、gh 2.46.0 が入り、GPU (RTX 3070 Ti) も見える。
- `dev` と同じ経路 (`project-clone`、Macのsshエージェント転送) で、private の igakutteru が `~/src/igakutteru` に clone できる。`git lfs pull` で `data/ontology.duckdb` (567MB) が取れる。
- `pnpm install --frozen-lockfile` (pnpm 11.0.3 は corepack が取得)、**worker のテスト 462件、web のテスト 673件が通る**。`playwright install --with-deps chromium` が Debian 13 で通る。
- `dev --preview web igakutteru` で、コンテナ内で `dev:web` (Vite 8) が `--host 127.0.0.1 --port 5173` で起動し、Macの localhost:5173 が 200 (タイトル「医学っている？」)。
- Python: `.venv` (3.12) に duckdb 1.5.6、torch 2.14.1+cu126 が入り、`torch.cuda.is_available()` が `True`。`requirements.txt` が全部入る (owlready2 は上記の回避策)。

- Macから持ち込んだ3つのデータ (DB 392MB、辞書、画像 3465ファイル) が、チェックサム・ファイル数ともに一致する。ヘッドレスChromiumで開くと、アプリが「データベースはインストール済みです」と表示し、Worker (`:8787`) 以外のリクエスト失敗は無い (DBの取得は、テスト終了で中断しただけ)。

まだ確認していないこと:

- 秘密 (`.env` / `.dev.vars`) を使う Worker (`pnpm dev`: `turso dev` + `wrangler dev`)、APIキーを使うパイプラインの段階。
- `pipeline/tests` (pytest)、`pnpm lint`、Playwright のE2E。
- 自動Suspendの入れ替え (`sudo ./server/install-suspend.sh`) は、まだ。入れ替えるまで、長いビルドは検知されない。

## Flow の GPU 描画と性能計測

`dev web flow-aligned-painterly-cloud-rendering` は Vite をコンテナ内の 5174 番で起動し、
SSH トンネルで Mac のブラウザに `/volume.html?preset=high` を開く。
最新の体積雲の実装を high プリセットで表示する。この画面は Mac の GPU で描画する。
`/` は初期の W1 実装で、体積雲とは別のページ。

RTX 3070 Ti での計測はコンテナ内で実行する。

```sh
cd ~/src/Flow-Aligned-Painterly-Cloud-Rendering-for-Interactive-Web-Experiences
npm run build
npm run perf
```

Flow の性能計測は既定で実機 GPU を要求し、ソフトウェア描画なら失敗する。
`experiments/volume/perf.json` の `environment` が NVIDIA を示すことを確認する。
画像回帰テストは既定の SwiftShader を維持する。比較用のソフトウェア計測は
`CHROME_GPU=swiftshader npm run perf -- --out experiments/volume/perf-swiftshader.json`。

描画ライブラリは `dotfile_infra` の `provision/agents.sh` で管理する。
サーバーでそのリポジトリを `git pull --ff-only` した後、`./provision/run web-dev` を実行する。

### Flow2 のプレビュー

`dev web flow-aligned-painterly-cloud-rendering2` は `dev:product` を起動し、
5176 番の `/` にプロダクト向けサイトを開く。
`product/vite.config.ts` と `product/public/` を使用する。
初回のアセット生成はプロジェクト内で `npm run assets:product` を実行する。
研究用ビューアはルートの `dev` スクリプトを別ポートで起動して使用する。

#### Flow2 の公式実装を調べるためのツール

`web-dev` のプロビジョニングは C++20 のビルド環境、CMake、`glslc`、
Vulkan ヘッダとリンク用ライブラリ、GLFW の X11 / Wayland 開発依存を導入する。
公式ソースの Mandrill とその依存は、公式リポジトリのチェックアウトで
`git submodule update --init --recursive` を実行して取得する。

Vulkan ヘッダと GPU の対応 API は別。現在の RTX 3070 Ti とドライバ 550.163.01 は
デバイス API 1.3.277 を報告するため、Vulkan 1.4 を要求する公式レンダラの実行条件は満たさない。

学習・評価用の PyTorch、NumPy、SciPy、tqdm、matplotlib、OpenEXR、
flip-evaluator は Flow2 または公式実装のプロジェクト環境に入れる。
PyTorch の CUDA 版は既存環境と揃える。データセット生成には Blender の Python
（bpy、mathutils）を使い、生成した EXR を学習環境から参照する。

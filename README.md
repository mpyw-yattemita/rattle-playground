# rattle-playground

[Rattle](https://github.com/anthropics/rattle) を手元で動かして試すためのリポジトリ。Rattle は Anthropic が 2026-12-17 に公開した Rust 風の言語で、契約（`requires` / `ensures`）を AnTT で書き、x86-64 の実行ファイルのバイト列まで正しさを証明する。研究プレビューで、保守もされていない。

> [!IMPORTANT]
> Rattle が作るのは x86-64 Linux（glibc なし）向けの実行ファイルだけで、配布済みのコンパイラもない。そのため Mac では、linux/amd64 のコンテナ（Docker Desktop の Rosetta）の中でソースからブートストラップする。本家の目安は 12 コア・32 GiB で 4〜6 時間。Rosetta ではもっとかかる。

## 準備

| 必要なもの | 用途 |
|---|---|
| mise | ホストのタスク（`mise.toml`）を動かす |
| Docker Desktop | linux/amd64 のコンテナ。「Use Rosetta for x86_64/amd64 emulation」を有効にし、メモリを 32 GB 以上に上げる |

コンテナ内の Rust（`nightly-2026-08-15` と musl target）と Bazelisk は、[`docker/mise.toml`](docker/mise.toml) に従って mise が入れる。

```sh
git clone --recurse-submodules https://github.com/mpyw-yattemita/rattle-playground.git
mise run bootstrap   # イメージを作り、crate を取得し、裏でブートストラップを始める
mise run logs        # 進み具合を見る
```

結果は `vendor/rattle/rattle/build/rattle`。

## タスク

| タスク | 中身 | ネットワーク |
|---|---|---|
| `mise run image` | コンテナのイメージを作る | あり |
| `mise run fetch` | `antt` の crate を `cargo fetch --locked` で取得する。コードは実行しない | あり |
| `mise run bootstrap` | `bootstrap.sh` をコンテナ `rattle-bootstrap` で裏で動かす。`REBUILD=1` を付けると、できているコンパイラから作り直す（約 45 分） | なし |
| `mise run logs` | ブートストラップの出力を追う | - |
| `mise run shell` | コンテナのシェル | なし |
| `mise run rattle -- ARGS` | できたコンパイラを動かす | なし |

第三者のコードを実行するステップは、すべて `--network none` のコンテナで動かす。

## 試すもの

[`playground/`](playground) は、Rattle のルールを submodule から使う Bazel モジュール（本家の `tests/outside` と同じ形）。

| パス | 中身 |
|---|---|
| [`playground/hello`](playground/hello) | Rust 方言のプログラム。契約なしで安全性だけ証明される |
| [`playground/clamp`](playground/clamp) | `requires` と名前付きの `ensures` を持つ関数 |

証明しないビルドなら Bazel は要らない。

```sh
mise run rattle -- build --unproved playground/hello
```

証明するビルドは Bazel を使う（`bazel build //clamp` など）。Bazel の依存（`rules_rust` など）を取得するにはネットワークが要り、取得のときに Starlark のリポジトリルールが動く。

Claude Code で書くときは、本家の skill（`rattle` と `antt`）を [`.claude/skills`](.claude/skills) からリンクしてある。

# llama.confg v0.9

llama.cpp の `llama-server` 用パラメータ設定ツール。FINAL FANTASY XI Config 風のウィンドウで、タブを切り替えながら設定し、起動コマンドを生成する。設定は保存でき、llama-server を再起動すると反映される。

## 使う（リンクを押すとそのまま動く）

GitHub Pages で公開しているので、リンクを押すとブラウザでそのままツールが開く。設定は開いたブラウザ内に保存される。

- **日本語 (jv0.9)**：[llama-confg-jv0.9.html](https://tonosamasongusu.github.io/llama.confg/llama-confg-jv0.9.html)
- **英語 (ev0.9)**：[llama-confg-ev0.9.html](https://tonosamasongusu.github.io/llama.confg/llama-confg-ev0.9.html)

単体 HTML としてダウンロードして使うこともできる。

- **日本語ダウンロード (jv0.9)**：[直接ダウンロード (raw)](https://raw.githubusercontent.com/tonosamasongusu/llama.confg/main/llama-confg-jv0.9.html)
- **英語ダウンロード (ev0.9)**：[直接ダウンロード (raw)](https://raw.githubusercontent.com/tonosamasongusu/llama.confg/main/llama-confg-ev0.9.html)

全体バージョンは **v0.9**。日本語版は **jv0.9**、英語版は **ev0.9**。ツール内の「日本語 / English」切り替えでも言語を変えられる。選んだ言語は端末に保存され、次回もその言語で開く。

## タブ（7つ）

1. **全般** — モデルパス、ホスト、ポート、コンテキスト長、スレッド数、--jinja など
2. **サンプリング** — temperature、top-k、top-p、min-p、repeat penalty など
3. **並列・性能** — 並列数、バッチサイズ、ubatch、continuous batching など
4. **KVキャッシュ** — キャッシュの量子化タイプ（K/V）、キャッシュ再利用など
5. **GPU** — GPU モデルのリストボックス（メーカー別 74機種）、VRAM 容量に応じたオススメ設定ボタン、適用ボタン（確認ダイアログ付き）
6. **高速化** — 投機的デコーディング（MTP / `--spec-type draft-mtp` など）
7. **起動コマンド** — Windows 向け `llama-server.exe` コマンドを生成。コピーと `.bat` ダウンロード付き

## 特徴

- 数値はすべて**スライダー＋数値入力の連動**（スライダーを動かすと数字が変わり、数字を直接入力するとスライダーも動く）。現在の設定値が常に表示される。
- 各項目の「?」ヘルプは、スライダーの横にポップアップで表示される（標準の×ボタンで閉じる）。全体ヘルプもある。
- 最初に「このツールは自己責任でご使用ください」ページが表示される（第1条〜第9条の免責事項、参考リンク付き）。「スキップ」ボタンで読まずに進める。「次回から表示しない」チェックで次回から表示しない。画面下のリンクからいつでも再表示できる。
- 「初期設定に戻す」ボタン付き。
- 5つのプリセットと、名前付きプロファイルの保存・読み込み・削除ができる。
- 設定を変更すると起動コマンドが自動で作り直される。
- GPU モデルを選ぶと、VRAM 容量に応じたオススメ設定（レイヤーオフロード数、デバイス、Flash Attention、KV オフロード／量子化、コンテキスト長）を反映できる。NVIDIA は CUDA、AMD / Intel は Vulkan（Intel は SYCL への変更も可）が選ばれる。

## 使い方

1. 自宅 PC に llama.cpp が入っていること（`llama-server.exe` を使う）。
2. このツールで設定を決める。
3. 「起動コマンド」タブでコマンドをコピーするか、`.bat` をダウンロードする。
4. `llama-server` を再起動すると設定が反映される。

GPU は入っていない CPU のみの PC でも動く前提で作ってある。GPU 関連の設定は全部入っているが、デフォルトは無効／自動になっている。GPU を積んだら同じツールで設定を変えられる。

## 生成コマンドの例（デフォルト、ポートを 9090 に変更した場合）

```
llama-server.exe -m "C:\models\model.gguf" --host 127.0.0.1 --port 9090 -c 8192 -t 8 --threads-batch 8 -np 1 --cache-reuse 256 --temp 0.8 --top-k 40 --top-p 0.95 --min-p 0.05 --repeat-penalty 1.1
```

Claude によるコマンドレビュー（2026-12-08）を反映済み。`--defrag-thold` は廃止されたため削除し、`-b 2048`、`-ub 512`、`--cont-batching`、`--repeat-last-n 64`、`--n-predict -1`、`--cache-type-k/v f16` はデフォルト値のため生成コマンドから省略される。`--jinja` のトグルを追加した。コンテキスト長 8192 は最近のモデルには小さめで、RAM（GPU 使用時は VRAM）が許せば 32768 など大きめに上げることがヘルプに書いてある。

## このリポジトリの形について

このツールは Muse の TypeScript スペースとして作られたもの（React クライアント + サーバーアクション + Drizzle、実行環境は Bun）。そのままの形でソースを置いてある。`package.json` の `@hatch/space-sdk` は Muse 実行環境内のパス（`file:/opt/hatch/...`）を指しているため、このリポジトリをそのまま Windows PC でビルドして動かすことはできない。Muse 上で動かすためのソース保存が目的。

設定そのものはツール上で完結する。生成された `llama-server.exe` コマンドは、そのまま Windows の llama.cpp で使える。単体 HTML（上記のダウンロード）はブラウザだけで動く。

## 既知の注意点

- 初回表示のとき、まだ何も保存していないのに「● 保存済み」と表示されることがある。デフォルト値で初期化されているため。直さないことにした（2026-12-08）。
- 単体 HTML の言語について：ダウンロードしたファイルは、その言語が既定で開くようになっている。ただし、同じブラウザで以前にホスト版ツール（または逆の言語の単体ファイル）を使っていて言語設定が保存されている場合、その保存済み言語が既定を上書きすることがある。その場合はファイル内の「日本語 / English」ボタンで切り替えられる。

## 資料

- `docs/gpt-review-request-2026-12-08.md` — ChatGPT に投げたレビュー依頼文（英語）。生成コマンドの妥当性、CPU のみの PC でのデフォルト、不足しているパラメータ、MTP の是非などを聞いている。

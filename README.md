# MedGemma 2 （[Google公式ガイド](https://developers.google.com/health-ai-developer-foundations/medgemma/get-started) ）

MedGemma 2 E4Bの4／8ビット混合精度版をLiteRT-LMで実行する．
Googleの推奨RAMは12 GB以上です．

[Google公式ガイド](https://developers.google.com/health-ai-developer-foundations/medgemma/get-started)

## 環境構築

- リポジトリのルートで，仮想環境を作成する．

```bash
uv sync --locked
```

- Hugging Faceにログインし，[量子化モデルの配布ページ](https://huggingface.co/litert-community/medgemma-2-e4b-it-litert-lm)で利用条件に同意する．

- 同じアカウントの読み取り権限付きトークンで認証し，モデルを保存する．
```bash
uv run hf auth login
uv run hf download litert-community/medgemma-2-e4b-it-litert-lm  medgemma-2-e4b-it.litertlm --local-dir "$HOME/.local/share/medgemma2"
```

## CPUで実行

```bash
uv run litert-lm run "$HOME/.local/share/medgemma2/medgemma-2-e4b-it.litertlm"  --backend=cpu --prompt="MRIとは何か，日本語で一文で説明してください．"
```

対話を続けたい場合は，`--prompt="..."` を省いて，以下のコマンドを用いる．

```bash
uv run litert-lm run "$HOME/.local/share/medgemma2/medgemma-2-e4b-it.litertlm" --backend=cpu 
```

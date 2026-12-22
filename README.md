# Webmaster - Hermes Agent pet

フードとヘッドホンをつけた、エンジニア風の蜘蛛のドット絵ペットです。[Hermes Agent](https://hermes-agent.nousresearch.com/docs) のデスクトップ・CLI で、エージェントの状態に合わせて動きます。

A pixel-art engineer spider (hood, headphones, round glasses) for Hermes Agent pets.

![preview](preview.png)

## スプライトシート仕様

- 1536 x 1872 px、透過 PNG（8列 x 9行、1コマ 192 x 208 px）。Codex / petdex 形式のアトラスです。
- 行の並びとコマ数: idle 6 / running-right 8 / running-left 8 / waving 4 / jumping 5 / failed 8 / waiting 6 / running 6 / review 6
- `running-left` は `running-right` を左右反転したものです。

| Hermes の状態 | ペットの動き |
|---|---|
| 何もしていない | idle |
| ツール実行中 | running |
| 思考中 | review |
| 承認待ち（ユーザー待ち） | waiting |
| ターン完了 | waving |
| 計画完了 | jumping |
| エラー | failed |

## 動作確認

- Hermes Agent（デスクトップ）で動作確認済みです。
- ChatGPT デスクトップアプリ（macOS）でも表示を確認済みです。ChatGPT / Codex のペット形式（1536 x 1872、8 x 9）と同じアトラスで、`pet.json` に `spriteVersionNumber` がなくても読み込まれました。
- Codex CLI と ChatGPT web は未確認です。

## ChatGPT / Codex で使う

```sh
mkdir -p ~/.codex/pets/webmaster
cp pet.json spritesheet.png ~/.codex/pets/webmaster/
```

その後、ChatGPT アプリの設定の「Pets」で「Refresh」を押して選びます。

## インストール

```sh
mkdir -p ~/.hermes/pets/webmaster
cp pet.json spritesheet.png ~/.hermes/pets/webmaster/
hermes config set display.pet.slug webmaster
hermes config set display.pet.enabled true
```

デスクトップでは、設定の「外観」からも選べます。

## 制作

ベース画像とアニメーションの各行は Google Gemini（`gemini-3-pro-image`）で生成し、背景除去・切り出し・アトラス化は自作スクリプトで行いました。

## ライセンス

[CC BY 4.0](LICENSE)。クレジット表記（作者: HIR0-728）をすれば、改変・再配布・商用利用ができます。

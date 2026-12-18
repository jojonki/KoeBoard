# モデルと依存のライセンス

KoeBoard はモデルを同梱しません。設定画面でユーザーが選んだモデルだけを、ライセンスの URL を提示して同意を得たあとに、固定コミットから取得して SHA-256 を検証します。

## 採用モデル

| モデル | ライセンス | 取得元 | 注意 |
|---|---|---|---|
| Haas-ja-v1.0(量子化 ONNX、既定) | Apache-2.0 | [oboroge0/Haas-ja-v1.0-onnx-quantized](https://huggingface.co/oboroge0/Haas-ja-v1.0-onnx-quantized) | 原著は Third Intelligence。ONNX 版は非公式変換。詳細は[下記](#haas-ja-v10-のライセンス)を参照してください |
| Haas-ja-v1.0 jojonki(量子化 ONNX、個人話者適応) | Apache-2.0 | [jojonki/Haas-ja-v1.0-jojonki-onnx-quantized](https://huggingface.co/jojonki/Haas-ja-v1.0-jojonki-onnx-quantized) | 原著は Third Intelligence。特定話者(jojonki)向けの非公式ファインチューニング・ONNX 変換版。詳細は[下記](#haas-ja-v10-のライセンス)を参照してください |
| Haas-ja-v1.5 jojonki(量子化 ONNX、個人話者適応) | Apache-2.0 | [jojonki/Haas-ja-v1.5-jojonki-onnx-quantized](https://huggingface.co/jojonki/Haas-ja-v1.5-jojonki-onnx-quantized) | 原著は Third Intelligence。特定話者(jojonki)向けの非公式ファインチューニング・ONNX 変換版(`intended` フィラー除去内蔵)。詳細は[下記](#haas-ja-v15-のライセンス)を参照してください |
| reazonspeech-k2-v2(int8、軽量) | Apache-2.0 | [reazon-research/reazonspeech-k2-v2](https://huggingface.co/reazon-research/reazonspeech-k2-v2) | リポジトリに LICENSE ファイルはなく、モデルカードの表記に基づきます |

モデルの重みのライセンスと、学習データ(ReazonSpeech、Common Voice、YODAS など)の利用条件は別の話です。商用利用では学習データの条件も確認してください。たとえば ReazonSpeech コーパスは CDLA-Sharing-1.0 で、利用目的は著作権法第 30 条の 4 に定める情報解析に限られています。

### Haas-ja-v1.0 のライセンス

| | 原著 | KoeBoard が取得する ONNX 変換版 | KoeBoard が取得する話者適応 ONNX 版 |
|---|---|---|---|
| モデル | [Haas-ja-v1.0](https://huggingface.co/third-intelligence/Haas-ja-v1.0) | [Haas-ja-v1.0-onnx-quantized](https://huggingface.co/oboroge0/Haas-ja-v1.0-onnx-quantized) | [Haas-ja-v1.0-jojonki-onnx-quantized](https://huggingface.co/jojonki/Haas-ja-v1.0-jojonki-onnx-quantized) |
| 提供者 | Third Intelligence, Inc. | oboroge0(非公式変換。Third Intelligence の公認ではありません) | jojonki(非公式の話者適応・変換版。Third Intelligence および oboroge0 の公認ではありません) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)(重みと推論コード。第三者のコンポーネントはそれぞれのライセンスに従います) | [Apache License 2.0](https://huggingface.co/oboroge0/Haas-ja-v1.0-onnx-quantized/blob/7f5ab0a4b1bf39db78afd6691eeecbc4f9d42e39/LICENSE) | [Apache License 2.0](https://huggingface.co/jojonki/Haas-ja-v1.0-jojonki-onnx-quantized/blob/64c41b688b3af4deea5fc2c70f42b51a4f3869f4/LICENSE) |
| ライセンスの根拠 | モデルカードの表記 | リポジトリの `LICENSE` と `NOTICE` | リポジトリの `LICENSE` と `NOTICE` |

ONNX 変換版の `LICENSE` と `NOTICE` は、モデルと一緒にモデルのフォルダーへ取得します。`NOTICE` の全文は次のとおりです。

```text
Haas-ja-v1.0-onnx-quantized

This is a modified version of Haas-ja-v1.0 by Third Intelligence
(https://huggingface.co/third-intelligence/Haas-ja-v1.0),
revision 660728d39019e5e065046154beca44ac9a66a540, licensed under the Apache License 2.0.

Changes from the original:
- Converted the weights from NeMo format to ONNX for use with sherpa-onnx.
- Quantized the encoder (pointwise convolutions to int8, MatMul weights to 4-bit).
- Flattened the prediction network's state into two tensors, and added the ONNX
  metadata sherpa-onnx expects.

conversion/fla_cpu_shim.py reimplements decode-time kernels of flash-linear-attention
(https://github.com/fla-org/flash-linear-attention, MIT License) in pure PyTorch.

This conversion is unofficial and is not endorsed by Third Intelligence.
```

話者適応 ONNX 版(`jojonki/Haas-ja-v1.0-jojonki-onnx-quantized`)の `NOTICE` の全文は次のとおりです。

```text
Haas-ja-v1.0-jojonki-onnx-quantized

This is a modified, fine-tuned, and quantized derivative of Haas-ja-v1.0 by
Third Intelligence (https://huggingface.co/third-intelligence/Haas-ja-v1.0),
licensed under the Apache License 2.0.

The ONNX export and 4-bit/int8 quantization pipeline follows
oboroge0/Haas-ja-v1.0-onnx-quantized
(https://huggingface.co/oboroge0/Haas-ja-v1.0-onnx-quantized,
revision 7f5ab0a4b1bf39db78afd6691eeecbc4f9d42e39, Apache License 2.0), including
conversion/fla_cpu_shim.py which reimplements decode-time kernels of
flash-linear-attention (https://github.com/fla-org/flash-linear-attention,
MIT License) in pure PyTorch.

Changes from the original Haas-ja-v1.0:
- Fine-tuned only the upper 12 FastConformer encoder layers (layers 12-23) with
  the KDA prediction network, TDT joint network, lower 12 encoder layers, and
  all BatchNorm running statistics strictly frozen, using speaker-adapted
  quiet/mumbling Japanese developer/AI-agent speech (VibeKey microphone) plus
  clean solo Japanese NLP podcast anchor utterances (native vocabulary aligned;
  zero uppercase/OOV byte-fallback tokens).
- Applied WiSE-FT weight-space ensembling (alpha = 0.85 * fine-tuned + 0.15 * base).
- Exported to sherpa-onnx compatible ONNX and quantized the encoder (pointwise
  convolutions to int8, MatMul weights to 4-bit symmetric block-size 32).

This model is an unofficial personal adaptation and is not endorsed by
Third Intelligence or oboroge0.
```

### Haas-ja-v1.5 のライセンス

| | 原著 | KoeBoard が取得する話者適応 ONNX 版 |
|---|---|---|
| モデル | [Haas-ja-v1.5](https://huggingface.co/third-intelligence/Haas-ja-v1.5) | [Haas-ja-v1.5-jojonki-onnx-quantized](https://huggingface.co/jojonki/Haas-ja-v1.5-jojonki-onnx-quantized) |
| 提供者 | Third Intelligence, Inc. | jojonki(非公式の話者適応・変換版。Third Intelligence および oboroge0 の公認ではありません) |
| ライセンス | [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)(重みと推論コード。第三者のコンポーネントはそれぞれのライセンスに従います) | [Apache License 2.0](https://huggingface.co/jojonki/Haas-ja-v1.5-jojonki-onnx-quantized/blob/2d68d88936d60aa17fbd0e123229279d2a4f7ce6/LICENSE) |
| ライセンスの根拠 | モデルカードの表記 | リポジトリの `LICENSE` と `NOTICE` |

話者適応 ONNX 版(`jojonki/Haas-ja-v1.5-jojonki-onnx-quantized`)の `LICENSE` と `NOTICE` も、モデルと一緒にモデルのフォルダーへ取得します。`NOTICE` の全文は次のとおりです。

```text
Haas-ja-v1.5-jojonki-onnx-quantized

This is a modified, fine-tuned, and quantized derivative of Haas-ja-v1.5 by
Third Intelligence (https://huggingface.co/third-intelligence/Haas-ja-v1.5),
licensed under the Apache License 2.0.

The sherpa-onnx 4-bit MatMul / int8 pointwise Conv quantization recipe follows
oboroge0/Haas-ja-v1.0-onnx-quantized
(https://huggingface.co/oboroge0/Haas-ja-v1.0-onnx-quantized, Apache License 2.0).
The KDA prediction network ONNX export uses pure PyTorch math matching
third-intelligence/Haas-ASR (https://github.com/third-intelligence/Haas-ASR,
Apache License 2.0) with the `intended` (filler-suppressed) mode vector folded
into the label embedding table.

Changes from the original Haas-ja-v1.5:
- Fine-tuned all 24 FastConformer encoder layers with the KDA prediction
  network, TDT joint network, mode_tags, speaker_embedder, speaker_modulation,
  and all BatchNorm running statistics/affine parameters frozen, using one
  speaker's quiet and whispered Japanese dictation (Ulanzi VibeKey AU05,
  speed-perturbed x3) plus solo Japanese podcast anchor utterances from the
  same speaker (jojonki/lnlp-speech-ja).
- Exported to sherpa-onnx compatible ONNX with `intended` mode baked into
  decoder.onnx and quantized the encoder (pointwise convolutions to int8,
  MatMul weights to 4-bit symmetric block-size 32).

This model is an unofficial personal adaptation and is not endorsed by
Third Intelligence or oboroge0.
```

## 主なランタイム依存

配布物に含む依存すべてのライセンス文は、macOS 版は `KoeBoard.app/Contents/Resources/THIRD_PARTY_LICENSES.txt`、Windows 版は `THIRD_PARTY_LICENSES.txt` にあります。

| 依存 | ライセンス |
|---|---|
| sherpa-onnx | Apache-2.0 |
| ONNX Runtime | MIT |
| cpal | Apache-2.0 |
| global-hotkey / tray-icon / tao | Apache-2.0 または MIT |
| arboard | Apache-2.0 または MIT |
| Noto Sans JP(Windows 版に同梱、`assets/fonts/OFL.txt`) | SIL Open Font License 1.1 |
| WebView2Loader(Windows 版に同梱) | Microsoft WebView2 SDK のライセンス(再配布可) |
| MinGW-w64 / GCC ランタイム(Windows 版にリンク) | ZPL ほか、GCC Runtime Library Exception |

設計は [Handy](https://github.com/cjpais/Handy)(MIT)を参考にしていますが、コードは流用していません。

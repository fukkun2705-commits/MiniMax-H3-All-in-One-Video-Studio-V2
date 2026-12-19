# MiniMax H3 – All-in-One Video Studio V2

**All-in-One ComfyUI Workflow for MiniMax H3**

**REF2VA / T2VA / I2VA / FLF2VA | Up to 7-Clip Generation | Part Continuation | 2D Latent Upscale + Pass2 | RTX VSR | Face Refine | Audio Refine**

MiniMax H3の4つの動画生成方式を統合した、ComfyUI用オールインワン・ワークフローのVersion 2です。

専用の **H3 Scene Editor** で各Clipの設定を管理し、生成方式に応じたConditioningの切り替えを自動化します。最大7Clipの連続生成に加え、Part間の映像・音声のMotion Contextを引き継ぐことで、長尺動画の制作にも対応します。

V2では、高解像度化、長尺動画の省メモリ処理、顔補正、生成設定の管理を強化しました。RTX 3060 12GB・システムRAM 64GB環境を基準に検証しています。

V2 is an integrated workflow for four MiniMax H3 video generation modes. It provides a dedicated Scene Editor, up to seven clips per Part, AV Motion Context continuation, tiled 2D Latent Upscale + Pass2, RTX Video Super Resolution, Face Refine and Audio Refine. The workflow is designed around practical local generation on a 12GB VRAM GPU.

## 🎬 Video Tutorial / 動画解説

Watch the YouTube tutorial for an overview of V2, 
installation instructions, new features and video generation examples.

V2の新機能、導入方法、操作手順、生成サンプルを動画で解説しています。

▶ **[Watch the YouTube Tutorial](https://youtu.be/VVJJfpyJcIE)**


![MiniMax H3 – All-in-One Video Studio V2 workflow](workflow.png)

## Download / ダウンロード

- [MiniMax H3 – All-in-One Video Studio V2.json](MiniMax%20H3%20%E2%80%93%20All-in-One%20Video%20Studio%20V2.json)
- [ComfyUI-MiniMax-H3-Integrated](https://github.com/fukkun2705-commits/ComfyUI-MiniMax-H3-Integrated) — 専用カスタムノード / Integrated custom nodes
- [Version 1](https://github.com/fukkun2705-commits/MiniMax-H3-All-in-One-Video-Studio) — 前バージョン

JSONをダウンロードし、ComfyUIへ読み込んでください。Detailed instructions, model links and recommended settings are included as Notes in the workflow.

<!-- V2 YouTube tutorial URL: add the video link after it is available. -->

## V2 Highlights / V2の主な機能・改善点

| 機能 / Feature | 内容 / Description |
|---|---|
| 2D Latent Upscale + Pass2 | DaSiWaの空間タイル分割・メモリ予算管理を利用した高解像度化 |
| RTX VSR | Latent Upscaleとは独立してON/OFF・倍率設定が可能 |
| Fused Model | 4Step高速生成対応Fusedモデルを標準採用 |
| Long Video | 長尺動画の省メモリClip連結・音声同期 |
| Clip CrossFade | AUTO / ON / OFFによるClip間の映像ブレンド調整 |
| Face Refine Plus | SAM3.1の顔マスクを利用した顔補正 |
| Face Refine Auto Bypass | 顔の有無・追跡対象の顔サイズによる補正の省略 |
| FR Subject Select | 複数人物が登場する場合の顔補正対象選択 |
| Audio Refine | 映像を維持した音声の追加補正 |
| Resolution Calculator | 初期解像度・各倍率・最終解像度の計算と目標解像度からの逆算 |

## Supported Generation Modes / 対応する生成方式

| Mode | Description / 内容 |
|---|---|
| REF2VA | Reference-to-Video & Audio：参照画像・動画・音声を用いた生成 |
| T2VA | Text-to-Video & Audio：テキストプロンプトから映像・音声を生成 |
| I2VA | Image-to-Video & Audio：開始画像1枚を使用 |
| FLF2VA | First/Last Frame-to-Video & Audio：開始画像と終了画像を使用 |

生成方式はH3 Scene Editorでプロジェクト単位に設定します。同一Part内で複数の生成方式を混在させる構成ではありません。

## Requirements / 動作環境

**検証環境 / Tested environment**

- Windows / Stability Matrix
- NVIDIA GeForce RTX 3060 — VRAM 12GB
- System RAM — 64GB
- MiniMax H3、SAM3、Model Sparse Attentionに対応したComfyUI

12GB環境での実用性を重視していますが、すべてのGPU、システムRAM容量、設定、生成尺での動作を保証するものではありません。RTX VSRを使用する場合は、対応するNVIDIA RTX GPUおよび実行環境が必要です。

## Installation / 導入手順

### 1. Required Custom Nodes / 必須カスタムノード

以下の8種類を導入してください。機能をOFFにする場合でも、ノードがワークフロー内に存在するため原則として導入が必要です。既に対応版を導入済みの場合は、再インストールする必要はありません。

#### ComfyUI Managerからインストール

| Custom Node | 用途 |
|---|---|
| [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes) | Set/Getによる共通設定値の受け渡し等 |
| [ComfyUI-DaSiWa-Nodes](https://github.com/darksidewalker/ComfyUI-DaSiWa-Nodes) | 2D Latent Upscale + Pass2（動作確認済み：0.5.72） |
| [ComfyUI_Nvidia_VFX_Nodes](https://github.com/Comfy-Org/ComfyUI_Nvidia_VFX_Nodes) | RTX Video Super Resolution |

#### 手動インストール / Git clone

| Custom Node | 用途 |
|---|---|
| [ComfyUI-MiniMax-H3-Integrated](https://github.com/fukkun2705-commits/ComfyUI-MiniMax-H3-Integrated) | Scene Editor、生成方式・Clip・Part・補正等の統合制御 |
| [ComfyUI-H3-Motion-Context-MultiRef](https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef) | Clip間・Part間の映像・音声の引き継ぎ |
| [ComfyUI-H3-FaceRefine](https://github.com/Carasibana/ComfyUI-H3-FaceRefine) | 顔検出・追跡・補正映像の合成 |
| [ComfyUI-H3-AudioRefine](https://github.com/Adudeguyman/ComfyUI-H3-AudioRefine) | 音声の追加補正 |
| [ComfyUI-H3-FaceRefine-Plus](https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus) | SAM3顔マスクを利用した補正（動作確認済み：0.2.0） |

V2では専用3D Latent Upscalerのカスタムノードおよび別途のComfyUI-sol-attnの導入は不要です。

### 2. Python environment / Python環境の確認

依存パッケージは、必ず対象のComfyUIが使用しているPython環境へインストールしてください。複数のComfyUI環境が存在する場合は、V2を実行する環境を選択します。

**Stability Matrix / Windows（コマンドプロンプトの例）**

ComfyUIを終了してから、実際のインストール先に合わせて以下を実行します。

```bat
cd /d "D:\StabilityMatrix\Data\Packages\<ComfyUI Package Name>"
call venv\Scripts\activate.bat
cd custom_nodes
```

上記はvenvを使用する構成例です。フォルダ名・ドライブ・仮想環境の場所はそれぞれの環境に合わせてください。

**Standard ComfyUI / 単体インストール**

ComfyUIが使用する仮想環境を有効化してから、ComfyUIの `custom_nodes` フォルダへ移動してください。

Windows Portable版で組み込みPythonを使用する場合は、`python -m pip` の代わりに付属の `python_embeded\python.exe` でpipを実行してください。通常のPortableフォルダ構成でComfyUIのcustom_nodesを作業フォルダにしている場合は、`..\..\python_embeded\python.exe -m pip` となります。

### 3. Manual installation commands / 手動導入コマンド

以下のコマンドは、ComfyUIの `custom_nodes` フォルダで実行します。インストール済みのノードを重複してcloneしないでください。

```bash
git clone https://github.com/fukkun2705-commits/ComfyUI-MiniMax-H3-Integrated.git
python -m pip install -r ComfyUI-MiniMax-H3-Integrated/requirements.txt
```

```bash
git clone https://github.com/seitanism/ComfyUI-H3-Motion-Context-MultiRef.git
```

```bash
git clone https://github.com/Carasibana/ComfyUI-H3-FaceRefine.git
python -m pip install -r ComfyUI-H3-FaceRefine/requirements.txt
```

```bash
git clone https://github.com/Adudeguyman/ComfyUI-H3-AudioRefine.git
```

```bash
git clone https://github.com/AnniCodex/ComfyUI-H3-FaceRefine-Plus.git
python -m pip install -r ComfyUI-H3-FaceRefine-Plus/requirements.txt
```

各配布元のREADMEに記載された依存パッケージ・動作条件も確認してください。

**既にIntegratedを導入済みの場合：** V2対応の最新版に更新してください。Git cloneで導入している場合は、ComfyUIを終了し、custom_nodesフォルダから次のコマンドを実行します。

```bash
cd ComfyUI-MiniMax-H3-Integrated
git pull
python -m pip install -r requirements.txt
```

手動導入の場合は既存フォルダをバックアップし、最新版の同名フォルダへ置き換えてください。独立した旧Integratedノードが残っていて同じノードIDが重複する場合のみ、該当フォルダをcustom_nodesの外に移動してください。詳しくはIntegratedのREADMEを参照してください。

Face Refineで使用するInsightFaceにはONNX Runtimeが必要です。また、Light Audio FinishではSciPyを使用します。既に正常に動作している場合は、再インストールする必要はありません。

### 4. Model Download / モデルのダウンロード

標準構成では4Step高速生成対応Fusedモデル、Sol VAE、2D Latent Upscalerを使用します。Fusedモデルには別途高速化LoRAを追加する必要はありません。

| Model | 配置先（ComfyUI/modelsからの相対パス） |
|---|---|
| [minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors](https://huggingface.co/MATLOWAI/minimax-h3-fused-turbo-int8-convrot/resolve/main/diffusion_models/minimax_h3_fused_refdelta_r1024_turbo8_mystic07_int8_convrot.safetensors) | diffusion_models/ |
| [qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/text_encoders/qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors) | text_encoders/ |
| [minimax_h3_sol_vae_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_sol_vae_int8_convrot.safetensors) | vae/ |
| [minimax_h3_audio_vae_fp32.safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3/resolve/main/vae/minimax_h3_audio_vae_fp32.safetensors) | vae/ |
| [minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors](https://huggingface.co/LBH-123-AI/Minimax_h3_latent_Upscaler/resolve/main/minimax_h3_latent_upscaler_2d_conv_v1/minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors) | latent_upscale_models/ |
| [sam3.1_multiplex_fp16.safetensors](https://huggingface.co/Comfy-Org/sam3.1/resolve/main/checkpoints/sam3.1_multiplex_fp16.safetensors) | checkpoints/ |
| [face_yolov8m.pt](https://huggingface.co/Bingsu/adetailer/resolve/main/face_yolov8m.pt) | ultralytics/bbox/ |
| [person_yolov8m-seg.pt](https://huggingface.co/Bingsu/adetailer/resolve/main/person_yolov8m-seg.pt) | ultralytics/segm/ |

`sam3.1_multiplex_fp16.safetensors` はFace Refine Plusの顔マスク生成に使用します。

**Stability Matrix**

共有Models設定が有効な場合、Diffusionモデル・Text Encoder・Video/Audio VAE・Detector用モデルは、ComfyUIから参照できる共有Models側の該当フォルダに配置できます。SAM3.1もComfyUIが認識するチェックポイントフォルダへ配置してください。

2D Latent Upscalerの配置先の例：

```text
Data/Packages/<ComfyUI Package Name>/models/latent_upscale_models/
    minimax_h3_latent_upscaler_2d_conv_v1_fp16.safetensors
```

**Standard ComfyUI**

上記の表に従って `ComfyUI/models/` 配下に配置します。必要なフォルダが存在しない場合は作成してください。

- 既に導入済みのモデルは再ダウンロード不要です。
- 共有Modelsの構成やサブフォルダを使用している場合、ComfyUIがモデルを認識する場所へ配置し、モデルローダーで正しいモデルを選択してください。
- モデルの配布条件・ライセンスは各モデルの配布ページを参照してください。

### 5. Installation check / インストール後の確認

1. ComfyUIを再起動します。
2. 起動ログにIMPORT FAILEDがないことを確認します。
3. V2のJSONを読み込み、Missing Nodeが表示されないことを確認します。
4. 各モデルローダーでモデルが認識されていることを確認します。
5. H3 Scene Editorを開き、短い動画から生成テストを行います。

## Quick Start / 基本的な操作方法

### H3 Scene Editor

1. ワークフロー内の **H3 Scene Editor URL** のNoteを参照して、Scene Editorを開きます。
2. 新規プロジェクト（例：Project01）を作成します。
3. Generation Modeを選択し、使用する各ClipのDuration、参照素材、Promptを設定します。1Clipの動画尺は最大15秒です。
4. **「全Clipを保存」** をクリックします。
5. Scene Editorに表示されるパスをコピーし、ワークフローの `SCENE PROJECT JSON PATH` に貼り付けます。

例：

```text
H3_Scene_Projects/Project01/scenes.json
```

プロジェクトごとにScene JSONを切り替えて使用できます。新規プロジェクト作成直後に以前のDurationが残る場合は、ComfyUIを再起動して動画尺表示を確認してください。

### Part1 / 新規生成

| 設定項目 | 値 |
|---|---|
| PART MODE | Part1 NEW |
| Current Part Slot | 1 |
| Use Clip Total | 1～7（今回使用するClip数） |
| Previous Part video_path | 空欄 |
| Clip CrossFade | AUTO |
| Face Refine / Audio Refine | 必要に応じてON（通常はOFFから開始） |

Resolution Selector、Latent Upscale / Pass2、RTX VSRを設定し、`Total Part Duration Out` と `H3 Auto Duration Report` を確認して生成します。

### Part2以降 / 継続生成

Scene Editorで次のPartの各Clipを設定・保存し、以下のように設定します。

| 設定項目 | 値 |
|---|---|
| PART MODE | Part2+ CONTINUE |
| Current Part Slot | 今回のPart番号（2、3、4…） |
| Use Clip Total | 今回使用するClip数 |
| video_path | 直前に生成した独立PartのMP4パスを手動入力 |
| tail_frames | 22（標準値を維持） |

Motion Contextに使用するNative AV LatentはPart番号によって保存・読み込みが管理されます。`ComfyUI/output/h3_part_context/integrated_parts/` に保存されるAV Latentと、MP4は必ず同じ生成回・同じPartのものを使用してください。同じPart番号で再生成するとAV Latentが上書きされるため、複数プロジェクトで利用する場合は適宜バックアップしてください。

各PartのMP4は独立した動画として出力されます。長尺動画を完成させるには、同じ出力解像度・fpsに統一し、Part1、Part2、Part3の順に連結してください。

ComfyUI標準ノードを使う連結例：

```text
Load Video → Concatenate Video → Save Video
```

Clip境界・Part境界の滑らかさは生成内容によって異なります。継続生成が完全な映像の一致を保証するものではありません。

## Resolution and Quality / 解像度・画質設定

### Latent Upscale + Pass2

2D Latent UpscaleでVideo Latentを拡大し、Pass2によって再生成することで細部の描写を向上させます。

標準設定：Pass2 Steps = 2、Pass2 Denoise = 0.18、Sampler = euler。

### RTX VSR

必要に応じてNVIDIA RTX Video Super Resolutionで最終出力解像度を拡大します。Latent Upscale / Pass2とは独立してON/OFFできます。

### Recommended Settings / 参考設定（16:9）

| Target | Initial MP | 1st Pass | Latent Scale | RTX VSR Scale | Final Resolution |
|---|---:|---:|---:|---:|---:|
| 1080p class・速度優先 | 0.2 | 608 × 352 | 1.85x | 1.70x | 1904 × 1088 |
| 1080p class・バランス | 0.4 | 864 × 480 | 1.80x | 1.25x | 1960 × 1080 |
| 1080p class・高精細 | 0.8 | 1216 × 672 | 1.35x | 1.205x | 1966 × 1080 |

上記は標準構成の設定例です。GPU環境や題材に応じて調整してください。768pクラス、1:1、その他のアスペクト比については、ワークフロー内の参考設定を使用できます。全設定で実機検証を行ったものではありません。

**H3 Resolution & Scale Calculator** では、アスペクト比・初期MP・Latent Scale・RTX VSR Scaleから出力解像度を計算し、目標解像度から各倍率を逆算できます。計算結果はワークフローの管理パネルに手動で設定してください。

## Face Refine / 顔補正

被写体が遠く顔が小さい場合などに、顔を検出・追跡して補正します。Face Refine PlusのSAM3.1マスクを使用した補正、補正対象の選択、不要な顔補正の自動バイパスに対応します。

- **FR Subject Select**：複数人物が登場する場合に補正対象を選択します。
- **FR Skip Face Height (px)**：追跡対象の顔が十分大きいと判定できる場合に補正を省略します。標準値120、0で顔サイズによる省略判定を無効化します。

Face Refineは追加の生成時間を必要とするため、必要な場合のみ使用してください。顔の検出・サイズ判定は画質を自動評価する機能ではありません。

## Audio Refine / 音声補正

生成映像を維持しながら、音声を追加処理で補正します。標準Fusedモデルでは改善効果が限定的な場合があるため、通常はOFFを推奨します。生成内容に応じてON/OFFを比較してください。

## Clip CrossFade / クリップ間の映像ブレンド

| Generation Mode | AUTO（標準） | ON | OFF |
|---|---|---|---|
| REF2VA | ON | ON | OFF |
| T2VA | OFF | ON | OFF |
| I2VA | OFF | ON | OFF |
| FLF2VA | ON | ON | OFF |

AUTOは生成方式に応じた自動切替です。ゴーストを自動検出する機能ではありません。Clip境界にゴーストや映像の乱れが発生した場合にはOFFを試してください。OFFでもMotion Contextの22フレームの引き継ぎ、音声同期、Part間の連携は維持されます。

## Performance / 生成速度

RTX 3060 12GB・システムRAM 64GB環境での検証例：

| Generation Mode | Clip / Duration | Initial MP | Final Resolution | Generation Time |
|---|---|---:|---:|---:|
| REF2VA | 6Clip / 約60秒 | 0.8 | 1966 × 1080 | 約1時間29分 |

条件：Latent Scale 1.35x、RTX VSR Scale 1.205x、Face Refine OFF、Audio Refine OFF。

生成速度・メモリ使用量は、題材、動画尺、生成方式、解像度、使用モデル、GPU環境によって変動します。初めて利用する場合は0.2～0.4 MP程度の短い1Clip生成から始めることを推奨します。

### Optional launch argument / 任意の起動オプション

対応環境では、以下の起動引数で処理速度が改善する場合があります。

```text
--fast fp16_accumulation
```

Stability MatrixではExtra Launch Argumentsに追加できます。利用環境によって数値精度・安定性に影響する場合があります。必須ではありません。問題がある場合は外してください。

## Notes / 注意事項

- 詳細な操作手順、モデルの配置、参考解像度設定はワークフロー内のNotesを参照してください。
- 必要なカスタムノードとモデルはそれぞれの配布元から取得します。本リポジトリには外部カスタムノードのソースやモデル本体を同梱していません。
- 動画の生成結果は題材や設定によって異なります。映像の完全な連続性、補正品質、生成速度を保証するものではありません。

## License

MIT License — see [LICENSE](LICENSE).

The workflow is distributed under the MIT License. External custom nodes, the MiniMax H3 models and other model weights remain subject to their respective licenses.

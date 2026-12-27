---
name: obs-avatar-exe
description: >-
  Create a lightweight Windows standalone EXE 2.5D streaming avatar for OBS Studio (webcam + mic + transparent Spout2 output) from a character image.
---

# OBS Avatar EXE

キャラクター画像から、OBS Studio 用の軽量 Windows 単体 EXE（Webカメラ連動・マイク反応・背景透過 Spout2 出力）を段階的に作成する手順です。Windows 環境（または WSL2 から Windows ホストのツールを実行できる環境）を前提とします。

詳細リファレンス：
- 画像切り抜き・パーツ分割・切替判断：[asset-pipeline.md](./references/asset-pipeline.md)
- Rust 実装仕様・ビルド・OpenGL/Spout2 設定：[windows-rust-spec.md](./references/windows-rust-spec.md)

---

## Step 1: 参照画像の確認

画像を `read_file` で確認し、次を整理する。

- 構図と向き（正面 / 斜め 3/4、バストアップ / 腰上）
- 動かせる部位（耳・髪・鼻/口・しっぽ・リボン・タッセル等の装飾）
- 目と顔の装飾（眼鏡・モノクル・眼帯・前髪のかかり具合）
- 発光・演出要素（HUD・魔法陣・オーラ等の焼き込み有無）
- 背景除去リスク（細いグリッド線、粒子、輪郭外の薄い装飾、厚塗り同色境界）。**透過済み PNG の場合はアルファ分布を確認**し、焼き込みドロップシャドウ（`RGB=(0,0,0), alpha=5..80`）の有無を調べる
- 全身絵の場合は、OBS `512×512` 出力で顔・まばたきが見えやすいよう胸上〜腰上トリミングの要否を確認する

## Step 2: Windows 環境の確認

PowerShell で読み取り専用の確認を実行する。ユーザーに環境スペックを質問しない。

- OS・GPU・メモリ：`Get-CimInstance Win32_OperatingSystem`, `nvidia-smi` または `Win32_VideoController`
- カメラ・マイク：`Get-PnpDevice -Class Camera,Image,AudioEndpoint -Status OK`
- OBS Studio と Spout2 プラグイン（`obs-spout2-plugin` または `win-spout`）の有無（`C:\Program Files\obs-studio`、`C:\ProgramData\obs-studio\plugins`、`$env:APPDATA\obs-studio\plugins`）
- 開発ツール：`rustc --version`、`cargo --version`、Visual Studio MSVC Build Tools（`$vs = "${env:ProgramFiles(x86)}\Microsoft Visual Studio\Installer\vswhere.exe"; (Test-Path $vs) -and (& $vs -latest -products * -requires Microsoft.VisualStudio.Component.VC.Tools.x86.x64 -property installationPath)` が非空であること）、`python --version`（画像前処理のみで使用）

**必須ツール不足ゲート**：`rustc` / `cargo` / MSVC Build Tools のいずれかが未検出の場合は、**Step 4 のビルドへ進まずに停止**し、公式インストーラーまたは `winget` の導入手順を提示する（MSVC Build Tools の例：`winget install --id Microsoft.VisualStudio.2022.BuildTools --override "--passive --wait --norestart --add Microsoft.VisualStudio.Workload.VCTools --includeRecommended"`）。導入後に上記確認を再実行し、検出確認できてから Step 4 へ進む。

> **WSL2 から Windows ホストを操作する場合**：`powershell.exe` が標準入力待ちでハングしないよう常に `powershell.exe -NoProfile -NonInteractive -InputFormat None -Command '...' < /dev/null` で呼び出す。Rust プロジェクト／ビルド先は `\\wsl.localhost\...` ではなく Windows NTFS（例：`C:\Users\<user>\projects\<app>`）に置くと MSVC ビルドが高速・安定する。

## Step 3: 仕様の合意

制作前に、必要な判断事項だけを推奨案付きで簡潔に確認する（`ask_question` または箇条書き）。

1. **OBS 連携方式**：Spout2 直接透過（推奨・無料プラグイン 1 つ導入・メモリ最小）。※本スキルの Rust 実装仕様は **Spout2 直接透過 EXE 専用**。`ブラウザソース`（プラグイン不要・メモリ増）を選んだ場合は別設計（HTML/Web/CEF 構成）へ分岐する
2. **構図・フレーミングと向き**：胸上〜腰上トリミング（推奨・顔が見やすい） / 全身、および元イラストの向き維持（推奨） / 正面寄りに調整
3. **動かす部位・動的演出**：Step 1 で確認した具体的な部位から選択（頭・呼吸・まばたき・視線・声連動・揺れ物・コード描画の発光演出）
4. **表情切替と操作**：表情 3〜5 種（例：通常 / 笑顔 / ドヤ / 驚き / 警告）。キー操作はウィンドウ選択時のみ有効＋ミニ表示バーを既定にする
5. **プロジェクト・EXE 配置フォルダ**（例：`%LOCALAPPDATA%\<app>\bin\<app>.exe` またはユーザー指定パス）

合意後に Step 4 へ進む。

## Step 4: Phase 1（最小構成 EXE の作成と動作確認）

1. **透過立ち絵の作成**（[asset-pipeline.md](./references/asset-pipeline.md)）
   - 画像前処理専用の Python 仮想環境で `birefnet-general` により背景除去し、小ノイズ除去＋距離変換 alpha bleed / defringe を適用する。
   - 市松・グリーン（`#00c85a`）・暗背景（`#10141c`）の 3 背景合成画像を `read_file` で目視確認し、グリッド残り・フチ・宝石や装飾の透けがないことを確認する。
2. **Rust 単体 EXE の実装と単体テスト**（[windows-rust-spec.md](./references/windows-rust-spec.md)）
   - 姿勢推定・One Euro Filter・ばね物理・音声エンベロープ・BlazeFace アンカー/NMS/ROI を実装し、`cargo test` を通す。
   - `ort`（BlazeFace + 478 点 FaceLandmarker + 眼鏡対応 `OCEC` 目開閉分類器 `ocec_c.onnx`）、`nokhwa`（MSMF カメラ）、`cpal`（WASAPI マイク）、`eframe`/`glow` オフスクリーン `RGBA8` FBO、`spout2-rs` ゼロコピー送信、日本語フォント、ミニ表示バー、ウィンドウ選択時のみ反応する `1`〜`5` キー、`--self-test` を実装する。
3. **ビルド・配置・セルフテスト・実画面確認**
   - `cargo build --release` を実行する。
   - 上書き前に起動中の `<app>.exe` があれば停止し（`Stop-Process -Name <app> -Force -ErrorAction SilentlyContinue`）、出力フォルダへ `<app>.exe`・**直下の** `target\release\*.dll`（`DirectML.dll` 等。`target\release\deps\*.dll` の proc-macro DLL はコピーしない）・透過 PNG・`.onnx` モデル（BlazeFace / 192 / 256 / `ocec_c.onnx`）を配置する。
   - `<app>.exe --self-test` を実行し、`SELF_TEST_OK`・Fast192 と Iris256 **両方**の同一プロセス内 ONNX 出力形状・`eye_ocec=([2])`・Spout SDK バージョン・カメラ/マイク検出結果を確認する。
   - **`<app>.exe --verify-window <png>` を実行し、実ウィンドウ描画を確認する（必須）**：通常の GUI＋Spout2 送信経路を数フレーム動かした後、ウィンドウのバックバッファ（`painter.intermediate_fbo()` / FBO `0`）を `glReadPixels` で保存し、非黒画素率と PNG の目視（`read_file`）でアバター・背景・下部 UI バーがすべて表示されることを確認する。オフスクリーン FBO 読み出し（`--render-qa`）だけでは、デフォルト FBO `0` への復元漏れによる**真っ黒画面**を検知できない。
   - **`0xC00D3704`（`MF_E_HW_MFT_FAILED_START_STREAMING`）対応プレイブック**：`--bench` やカメラ初期化が `0xC00D3704` を返した場合は、別アプリがカメラを排他利用中の可能性が高い。読み取り専用で候補プロセス（`Get-Process` / `Get-CimInstance Win32_Process`）と Windows 11 カメラ使用状態レジストリ（`HKCU:\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\webcam\*` および `...\NonPackaged\*` で `LastUsedTimeStop -eq 0` の項目）を確認し、**無関係なプロセスは絶対に強制終了せず**、検出結果をユーザーへ報告してアプリ終了／解放を依頼する。カメラが占有継続中・未検出の間は、`BlinkMode::AutoBlink`（`auto_blink_wave`）と独立稼働する WASAPI マイク連動で描画・Spout2・口パク確認を継続できる。
4. **OBS 接続案内**
   - 無料プラグイン `obs-spout2-plugin` を導入 → ソース「`Spout2 Capture`」を追加 → 送信元名を選択 → 合成モード `Alpha Premultiplied` を推奨。

## Step 5: Phase 2〜3（パーツ分割・2.5D リグ実装と切替判断）

[asset-pipeline.md](./references/asset-pipeline.md) のルールに従って進める。

1. 静的発光・HUD を除いたクリーン素体と、耳裏・鼻裏・目裏・装飾裏を補完した背面プレートを作成する。
2. 動かすパーツごとにのりしろを持たせて切り出し、すべてに alpha bleed を適用して `rig.json`（中心点・奥行き・重なり順・ばね定数）へ記録する。
3. 多段メッシュ変形・適応サブステップばね物理（30fps・50ms コマ落ちでも非振動）・不透明スライドまぶた/視線・眼鏡対応まばたき方式（両目同期・ヒステリシス／自動まばたき）・発話連動・表情演出を実装する。
4. **視覚 QA と品質判断**：両端だけでなくまばたき中間フレームストリップ（`0.00〜1.00`）と最大振り角のストレスポーズを `read_file` で確認する。顔を左右に振ったときに長い鼻・耳・立体装飾の破綻や継ぎ目が解消しない場合は、同じトラッカー・マイク・UI・シェーダーを残して 3D モデル（GLB/VRM）描画または差分切替方式へ切り替える判断を提示する。

## Step 6: Phase 4（配信運用向け仕上げ）

1. 実際のゲーム起動・OBS 録画状態でタスクマネージャーのメモリ・CPU 使用量を確認する。
2. 出力解像度（`512` / `768` / `1024`）・スムージング・マイクしきい値・演出位置を調整する。
3. 設定保存（`config\settings.json` の原子書き込み）と EXE 単体起動を確認して完了とする。

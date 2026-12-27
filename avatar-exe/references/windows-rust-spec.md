# Windows Rust 実装・ビルド仕様

Python・Node.js・OBS ブラウザソース（CEF）を使わない、Windows 単体 EXE のリファレンス仕様です。

## 1. 検証済み `Cargo.toml`（Edition 2021）

```toml
[dependencies]
eframe = { version = "0.38", default-features = false, features = ["glow", "default_fonts"] }
glow = "0.17"
glam = "0.34"
image = { version = "0.25", default-features = false, features = ["png"] }
ort = "2.0.0-rc.15"
serde = { version = "1", features = ["derive"] }
serde_json = "1"
ureq = "3"

[target.'cfg(windows)'.dependencies]
spout2-rs = { version = "0.1.1", default-features = false, features = ["gl"] }
nokhwa = { version = "0.10", features = ["input-native"] }
cpal = "0.18"
```

### クレート API 注意点
- **`spout2-rs`**：`Cargo.toml` のクレート名は `spout2-rs`、Rust コード内のモジュール名は `spout2`。`x86_64-pc-windows-msvc` ツールチェーンが必要。主要シグネチャ：
  - `pub fn sdk_version() -> String`（`--self-test` で出力）
  - `pub unsafe fn Sender::in_current_context(name: &str) -> spout2::Result<Sender>`
  - `pub unsafe fn Sender::send_texture(&mut self, texture: u32, target: u32, width: u32, height: u32, invert: bool, host_fbo: u32) -> spout2::Result<()>`（`bool` ではなく `Result<()>`）
  - OBS 側プラグインフォルダ名は導入元により `obs-spout2-plugin` または `win-spout` のいずれかになる。
- **`glow 0.17.x`**：検証済みの状態退避パターン：
  - `get_parameter_i32(DRAW_FRAMEBUFFER_BINDING | READ_FRAMEBUFFER_BINDING | CURRENT_PROGRAM | VERTEX_ARRAY_BINDING | TEXTURE_BINDING_2D | ACTIVE_TEXTURE)` を `std::num::NonZeroU32::new(id as u32).map(glow::NativeFramebuffer | NativeProgram | NativeVertexArray | NativeTexture)` へ変換して退避する。
  - 矩形・マスク・フラグは `get_parameter_i32_slice(VIEWPORT | SCISSOR_BOX, &mut [0i32; 4])`、`get_parameter_bool_array::<4>(COLOR_WRITEMASK)`、`is_enabled(...)` で取得する。
  - `blend_func_separate` / ブレンド式を変更する場合は `BLEND_SRC_RGB` / `BLEND_DST_RGB` / `BLEND_SRC_ALPHA` / `BLEND_DST_ALPHA` / `BLEND_EQUATION_RGB` / `BLEND_EQUATION_ALPHA` も `get_parameter_i32` で退避・復元する。
  - `tex_image_2d` は `glow::PixelUnpackData::Slice(None | Some(bytes))`、`read_pixels` は `glow::PixelPackData::Slice(Some(&mut raw))` を渡す。
- **`eframe 0.38.x` / `egui 0.38.x`**：`egui_glow` は `use eframe::egui_glow;` で再エクスポートされており別クレート追加は不要。`eframe::App` の描画メソッドは `fn ui(&mut self, ui: &mut egui::Ui, frame: &mut eframe::Frame)`。パネル API は `egui::Panel::left/right/top/bottom(id).show(ui, |ui| ...)` および `egui::CentralPanel::default().show(ui, |ui| ...)`（`ctx` ではなく `ui` を渡す）。`FontDefinitions::font_data` の値は `Arc<FontData>`（`Arc::new(egui::FontData::from_owned(bytes))`）。`CallbackFn` 内の検証済み取得式：
  ```rust
  egui_glow::CallbackFn::new(move |info, painter| {
      let gl = painter.gl();
      let host_fbo = painter.intermediate_fbo(); // Option<glow::Framebuffer>
      let vp = info.viewport_in_pixels();
      let viewport_px = [vp.left_px, vp.from_bottom_px, vp.width_px, vp.height_px];
      let [sw, sh] = info.screen_size_px;
      // spout2 向けの u32 ID: host_fbo.map_or(0, |f| f.0.get()), color_tex.0.get()
  })
  ```
- **`ort 2.0.0-rc.15`**：プロセス内で作成できる `Environment` は **1 つのみ**（2 回目の `ort::init().build()` は `"only one environment is allowed per process"` で失敗する）。`static Mutex<Option<Environment>>` でシングルトン化して全モデル切替・カメラ再接続で再利用し、`Session::builder(&env)?` へ渡す。`ndarray` クレートは不要で、最小呼び出し形は次の通り：
  ```rust
  use ort::{
      ep,
      environment::{Environment, GlobalThreadPoolOptions},
      session::{builder::GraphOptimizationLevel, Session},
      value::TensorRef,
  };
  let tp = GlobalThreadPoolOptions::default()
      .with_intra_threads(1)?
      .with_inter_threads(1)?
      .with_spin_control(false)?;
  let env = ort::init()
      .with_global_thread_pool(tp)
      .with_execution_providers([ep::CPU::default().with_arena_allocator(false).build()])
      .build()?;
  let mut session = Session::builder(&env)?
      .with_optimization_level(GraphOptimizationLevel::Level3)?
      .with_intra_threads(1)?
      .with_inter_threads(1)?
      .with_parallel_execution(false)?
      .with_intra_op_spinning(false)?
      .with_inter_op_spinning(false)?
      .with_memory_pattern(false)?
      .commit_from_file(model_path)?;
  let input = TensorRef::from_array_view(([1usize, 3, h, w], &blob[..]))?;
  let outputs = session.run(ort::inputs![input])?;
  ```
  `try_extract_tensor::<f32>()?` は `(&Shape, &[f32])` を返す。`SessionOutputs::iter()` から得た借用を関数外へ返さず、その場で処理するか `Vec<f32>` へコピーする。`--self-test` では Fast192 と Iris256 の **両方** を同一プロセス内で連続ロードして検証する。`ort` の既定 feature により Windows では `target\release\` **直下**に `DirectML.dll` が生成されるため（CPU EP 稼働時もリンク解決のため同梱）、`target\release\*.dll` 直下ファイルのみ `.exe` と同じフォルダへコピーする（`target\release\deps\*.dll` の proc-macro DLL は除く）。なお `ureq = "3"` は不足 `.onnx` の自動ダウンロード補助用（事前配置時は不要）。
- **`cpal 0.18.x`**：`device.build_input_stream(config, ...)` は `StreamConfig` を値渡しで受け取る（`&config` ではない）。デバイス名は `device.description()?.name()` で取得する（`device.name()` は廃止）。`config.sample_rate` は `u32` 型エイリアス（`.0` は不要）。
- **`nokhwa 0.10.x`**：`compatible_camera_formats()` には `1 fps` の待機用ディスクリプタを返すカメラがあるため `frame_rate() >= 15` でフィルタする。形式変更は実行中インスタンスの書き換え（上流メソッド名が `set_camera_requset` と綴り誤りしている点にも注意）を避け、プローブ用 `Camera` を `drop` した後に `RequestedFormatType::Exact(best)` で開き直すと MSMF リソースロックを回避しやすい。
- **`glam 0.34.x`**：`Mat4::perspective_rh_gl` も `Mat4::look_at_rh` もないため、標準の列優先 `perspective_rh_gl(fov_y, aspect, z_near, z_far)` と `look_at_rh(eye, center, up)` を自前で用意する。
- **スレッド境界**：`glow` レンダラーと `spout2::gl::Sender` は `!Send` のため `thread_local! { RefCell<...> }` で UI スレッド上に保持し、`App::on_exit(gl)` で破棄する。

## 2. ONNX 顔トラッキング

Apache-2.0 モデル（`yakhyo/mediapipe-face-mesh-onnx` weights リリース）：

- **検出器**：`face_detection_short_range.onnx`（約 470 KB）
  - URL：`https://github.com/yakhyo/mediapipe-face-mesh-onnx/releases/download/weights/face_detection_short_range.onnx`
  - 入力：`[1, 3, 128, 128]` RGB レターボックス、**`[-1.0, 1.0]`** 正規化、CHW
  - 出力：regressors `[1, 896, 16]`（枠 4 + キーポイント 6×2）、score logits `[1, 896, 1]`（sigmoid 適用）
  - 後処理：stride `[8, 16, 16, 16]` の 896 アンカー（`16×16×2`: `(x+0.5)/16, (y+0.5)/16` ＋ `8×8×6`: `(x+0.5)/8, (y+0.5)/8`）＋スコア重み付き NMS。出力テンソルは名前依存にせず要素数（`896*16` / `896`）で判別する。
- **ランドマーク（既定・軽量）**：`face_mesh_Nx3x192x192.onnx`（約 2.46 MB / 468 点）
  - URL：`https://github.com/yakhyo/mediapipe-face-mesh-onnx/releases/download/weights/face_mesh_Nx3x192x192.onnx`
  - 入力：`[1, 3, 192, 192]` 目の傾きを水平に回転補正した正方形 1.5 倍 ROI、RGB **`[0.0, 1.0]`** 正規化、CHW
  - 出力：`[1, 468, 3]`（クロップ座標系）＋ `[1, 1]` 存在ロジット（sigmoid 適用）
- **ランドマーク（高精度・虹彩対応オプション）**：`face_landmarker_Nx3x256x256.onnx`（約 4.86 MB / 478 点）
  - URL：`https://github.com/yakhyo/mediapipe-face-mesh-onnx/releases/download/weights/face_landmarker_Nx3x256x256.onnx`
  - 入力：`[1, 3, 256, 256]`、出力：`[1, 478, 3]` ＋ `[1, 1]`
- **眼鏡対応・目開閉分類器（推奨・MIT）**：`PINTO0309/OCEC` `ocec_c.onnx`（約 875 KB）
  - URL：`https://github.com/PINTO0309/OCEC/releases/download/onnx/ocec_c.onnx`
  - 入力：カメラ元画素から目尻〜目頭幅の `1.45×` を水平回転補正して切り出した `[2, 3, 24, 40]`（バッチ 0＝解剖学的左目／カメラ画像右 `362–263`、バッチ 1＝解剖学的右目／カメラ画像左 `33–133`。`mirror_x=true` 時に `apply_face_mirror` で左右入替し `rig.json` の画面左／画面右へ一致させる。左右端の昇順保証で上下反転を防止）、RGB **`[0.0, 1.0]`** CHW
  - 出力：`prob_open [2]`（CPU 実測約 **0.43 ms** / 両目一括）。ロジット変換は `p = prob.clamp(1e-4, 1.0 - 1e-4)`、`logit = (p / (1.0 - p)).ln().clamp(-5.0, 5.0)`。
  - **運用時**は未ロード時のみ EAR 方式へ自動フォールバック（ただし `--self-test` では 4 モデル配置済み前提で `eye_ocec=([2])` を必須検証とする）。
- **省 CPU / 省メモリ設定（必須）**：
  - `GlobalThreadPoolOptions::default().with_intra_threads(1)?.with_inter_threads(1)?.with_spin_control(false)?` を `ort::init().with_global_thread_pool(tp)` へ渡す（既定のスピン待機が CPU 使用率を数倍に押し上げる）。
  - `with_execution_providers([ort::ep::CPU::default().with_arena_allocator(false).build()])` でメモリアリーナ膨張を防ぐ。
  - 各 `Session::builder(&env)?` に `GraphOptimizationLevel::Level3`、`with_intra_threads(1)`、`with_inter_threads(1)`、`with_parallel_execution(false)`、`with_intra_op_spinning(false)`、`with_inter_op_spinning(false)`、`with_memory_pattern(false)` を指定する。
  - 入力バッファ（`det_blob` / `lm_blob`）を事前確保して `TensorRef::from_array_view` で再利用し、毎フレームのヒープ確保を避ける。
  - 信頼度 0.65 以上なら前フレームのランドマークから MediaPipe 公式 **`1.25×`（margin `0.125`）** ROI を再利用し（目の解像度を約 20% 向上）、検出器は未検出時または 30 フレームごとに再実行する。
- **カメラ取得とスロットル**：
  - `compatible_camera_formats()` で互換形式を確認し、640×360 / 640×480 前後・30fps 以下の低解像度形式を優先選択する（1080p/4K 選択によるデコード負荷を回避）。
  - `frame.decode_image::<RgbFormat>()` を呼ぶ**前**に経過時間を判定し、目標 `tracking_fps`（既定 30fps / 20fps 選択可）未満のフレームはデコードごと破棄する。
  - スロットル閾値は **`0.85 / tracking_fps`**（30fps なら `28.3 ms`）のようにマージンを持たせる（厳密な `1.0 / 30.0 = 33.3 ms` だと USB 揺らぎで 20fps に落ちる）。
  - 顔未検出が 2 秒以上続いた場合は 10 Hz にバックオフする。

### 姿勢・表情計算とばね安定性
- 画像座標 `(x, y, z)` を右手系 `(x, -y, -z)` へ変換し、`right`（`454-234` と `263-33` の平均）・`up_raw`（`10-152`）・`forward = right × up_raw` から直交基底を作って `pitch = asin(-forward.y)` / `yaw = atan2(forward.x, forward.z)` / `roll = atan2(right.y, up.y)` を求める。
- まばたきは EAR（MediaPipe 右目／画面左：`outer=33, inner=133, top=159/160, bot=145/144`、左目／画面右：`outer=263, inner=362, top=386/385, bot=374/380`）、視線は虹彩点 `468`/`473`、口開きは MAR（`13`/`14` vs `61`/`291`）から算出する。
- **`mirror_x` での左右反転と左右命名規約**：`rig.json` の `left_eye` / `right_eye` は **画面左 / 画面右**（UV `x` 昇順）で統一する。`mirror_x` 時は頭部 `yaw`/`roll`/`x` だけでなく、`apply_face_mirror` で `blink_l` と `blink_r` を入れ替え、`gaze_x` を反転させる。
- **まばたき安定化と眼鏡対策**：
  - 引き気味のカメラや眼鏡越しでは EAR 変化が 1px 未満になり破綻しやすいため、画像直接判定（**OCEC `ocec_c.onnx`**）を優先使用し、未取得時のみ EAR（最小差 **`>= 0.045`**）へフォールバックする。OCEC の 2 点校正は確率の飽和を解くためクランプ済みロジット空間 **`[-5, +5]`**（最小ロジット差 **`>= 1.0`**）で写像し、閉眼登録は単発最小値ではなく持続閉眼の **70 パーセンタイル** を記録する。
  - トラッキングモデル（Fast192 / Iris256）を切り替えたときはスケールが異なる古い `open_ear` / `closed_ear` を自動クリアする。
  - まばたき方式 `BlinkMode`（`CameraSynced` 両目同期・安定 / `CameraIndependent` 左右独立 / `AutoBlink` 自動まばたき）を備える（片目モノクル・眼鏡の反射や遮蔽リスクがある場合は **`CameraSynced` を既定推奨**）。`CameraSynced` は `(blink_l + blink_r) * 0.5` を、`CameraIndependent` は各目値を非対称 EMA の `BlinkHysteresis`（開→閉：`ema = 0.50 * ema + 0.50 * raw`・閾値 `0.65`、閉→開：`ema = 0.65 * ema + 0.35 * raw`・最短保持 `>= 0.12s`・閾値 `0.25`）へ通して `0.0 / 1.0` の二値ターゲットを作り、まばたきチャンネルは `OneEuroFilter` をバイパスする。`AutoBlink` 時は「閉眼登録」「瞬き感度」UI を無効化して案内を表示する。
  - 未検出時のフォールバックも `auto_blink_wave`（共通関数）を使い、未検出遷移時にはヒステリシス状態をリセットする。
- **16:9 フレームの等方正規化（必須）**：`estimate_pose_and_features` へ渡すランドマークで `x / fw`・`y / fh` と別々に割ると、16:9 カメラで縦方向が `1.78×` に引き伸ばされ EAR / MAR / pitch / roll が破綻する。中心 `0.5` の等方正規化 **`[x / fw, (y - fh * 0.5) / fw + 0.5, z / fw]`** を使う。
- **不透明スライドまぶたシェーダーと UV アーチ方向**：半透明クロスフェードは瞳の上に閉じ線が二重露出するため使わず、不透明まぶたを上下から開閉させる。下まぶたの開始位置は必ず虹彩の下端より外側に設定し、中間フレームで瞳の下部が平らに切れないようにする。テクスチャ UV（`v=0` 上、`v=1` 下）で開眼時の上まぶたアーチ（`∩`）を描くときは **`+curve * dx * dx`**（負符号にすると両端が上へ反り返る）。`blink = 1.0` で `|dx| <= 1` 全域にわたり `y_upper >= y_lower` となることを数式と中間フレームストリップで確認する。
- **単一メッシュ頭部変形の垂れ髪キンク防止**：長いツインテールや垂れ髪があるキャラで `y` のみで頭部ウェイトを切ると、ロール・ヨー時に肩付近で段差（キンク）が出る。耳より下では首／顔列（`|u - head_center.x|`）の外側の頭部ウェイトを水平方向に減衰させる。
- **ばね積分の安定性（必須）**：単一ステップの半陰オイラー法は高剛性ばねで 30fps（`dt ≈ 0.033s`）時に振動、50ms コマ落ちで発散する。`SpringValue::step` は `let dt = dt.clamp(0.0, 0.2);`、`let max_rate = self.stiffness.sqrt().max(self.damping).max(1.0);`、`let max_h = (0.25 / max_rate).min(1.0 / 120.0);` の適応サブステップ積分とし、使用する全ばね定数について `dt = 1/30` と `dt = 0.05` で単調収束・非発散を単体テストで検証する。
- **デバイス切断・設定エラー復帰**：
  - カメラ再接続・モデル切替時は `drop(camera)` 後に `120ms` の解放待ちを入れてから 3 回 × `250ms` リトライし、連続フレーム取得失敗（例：30 回）時はエラー通知＋自動再接続ループへ戻す。
  - マイクは WASAPI コールバック内で非ブロッキング `try_lock()` を使い、正常フレーム受信時に `stream_error` を自動解除する。エラー時は共有状態へ記録して UI に表示しつつ `poll_reconnect()` で `1.5s` 間隔・最大 `5` 回の自動再接続を行い、上限到達後も `force_reconnect()` で手動復帰できるようにする。
  - Spout2 は `send_texture` 失敗時に `sender = None` へ戻し、`2s` クールダウン付きで再初期化する。
  - `config/settings.json` の読込破損・保存失敗は無言で握りつぶさず UI に警告表示する。
- 姿勢・視線・口等の連続チャンネルには `OneEuroFilter`（`dt.max(1e-4)` ガード付き）を適用する。

## 3. OpenGL オフスクリーン FBO と Spout2 透過出力

> **黒画面防止（必須）**：`egui_glow` は `clear()` や `prepare_painting()` 内でデフォルトフレームバッファ **`0` を再バインドしない**。そのため、`GlRenderer::new`（`App::new` 内）や `create_fbo()` の末尾で **`DRAW_FRAMEBUFFER_BINDING` を必ず `None`（`0`）へ復元**し、`ARRAY_BUFFER` / `ELEMENT_ARRAY_BUFFER` / `VERTEX_ARRAY` / `TEXTURE_2D` をアンバインドする。オフスクリーン FBO をバインドしたまま返すと、egui UI とプレビュー描画がすべてオフスクリーン FBO へ流れてテクスチャ自己参照ループを起こし、**ウィンドウが真っ黒になる**。

`egui_glow::CallbackFn` 内で以下を守る。

1. `DRAW_FRAMEBUFFER_BINDING` / `READ_FRAMEBUFFER_BINDING` / `CURRENT_PROGRAM` / `VERTEX_ARRAY_BINDING` / `TEXTURE_BINDING_2D` / `ACTIVE_TEXTURE` / `VIEWPORT` / `SCISSOR_BOX` / `SCISSOR_TEST` / `BLEND` / `DEPTH_TEST` / `CULL_FACE` / `COLOR_WRITEMASK` を退避する（書き換える状態＝退避・復元する状態を一致させる）。**ホスト描画先とビューポートは、退避値任せにせず `host_fbo = painter.intermediate_fbo()` と `info.viewport_in_pixels()` を明示的に使う。**
2. オフスクリーン `RGBA8` FBO 描画前に **`SCISSOR_TEST` を必ず無効化** し、`(0, 0, 0, 0)` でクリアする。
3. アバター描画：`blend_func_separate(SRC_ALPHA, ONE_MINUS_SRC_ALPHA, ONE, ONE_MINUS_SRC_ALPHA)`（乗算済み RGBA を生成。フラグメントシェーダー出力は straight RGBA とし二重乗算を避ける）。
4. 発光・HUD 描画：`blend_func_separate(SRC_ALPHA, ONE, ONE, ONE_MINUS_SRC_ALPHA)`（輪郭外側の透過を維持）。
5. `host_fbo` と `viewport_px` を復元したうえで `spout.send_texture(color_tex_id, glow::TEXTURE_2D, size, size, true, host_fbo_id)` を呼ぶ（`invert = true` で上下反転を合わせる）。
6. **`spout.send_texture(...)` の直後にも再度 `host_fbo`・`viewport_px`・`SCISSOR_BOX`・`SCISSOR_TEST`・`color_mask(true, true, true, true)` を明示設定**し、プレビュー背景（市松 / 暗背景 / グリーン）を `BLIT_FRAG_SRC` 内のシェーダーで合成して **`BLEND` 無効の 1 クアッド描画**で出力する（毎フレームの CPU 市松矩形描画を避ける）。
7. 退避した GL 状態をすべて復元し（`draw_fbo` は `host_fbo`）、`ARRAY_BUFFER` / `ELEMENT_ARRAY_BUFFER` をアンバインドする。
8. ゲームの裏でも Spout2 更新が止まらないよう、`output_fps`（既定 `30`、`30 / 60` 切替可）に応じた `ctx.request_repaint_after(Duration::from_millis(1000 / output_fps))` を呼ぶ。

## 4. Windows UI・運用要件

- **日本語フォント**：`C:\Windows\Fonts\meiryo.ttc` → `YuGothM.ttc` → `msgothic.ttc` の順で `egui::FontDefinitions` に読み込む（`meiryo.ttc` は `YuGothM.ttc` よりメモリ消費が小さい）。
- **ホットキー安全性**：`1`〜`5` 等の表情切替は `ui.ctx().input(|i| i.focused) && !ui.ctx().egui_wants_keyboard_input()` のときだけ反応させる。
- **出力解像度 / FPS**：既定 `512×512`（`512` / `768` / `1024` 切替可）、既定 `30 fps`（`30 / 60` 切替可）。
- **ビルド・配置手順（PowerShell）**：
  ```powershell
  $BinDir = "$env:LOCALAPPDATA\<app>\bin"
  cargo test
  cargo build --release
  Stop-Process -Name "<app>" -Force -ErrorAction SilentlyContinue
  New-Item -ItemType Directory -Force "$BinDir\assets\poc", "$BinDir\assets\rig", "$BinDir\models", "$BinDir\config" | Out-Null
  Copy-Item "target\release\<app>.exe" "$BinDir\" -Force
  Get-ChildItem "target\release" -File -Filter "*.dll" | ForEach-Object { Copy-Item $_.FullName "$BinDir\" -Force }
  Copy-Item "assets\poc\avatar_poc.png" "$BinDir\assets\poc\" -Force
  # Phase 2 以降（リグ分割済みの場合に配置）
  if (Test-Path "assets\rig\rig.json") { Copy-Item "assets\rig\*.png", "assets\rig\rig.json" "$BinDir\assets\rig\" -Force }
  Copy-Item "models\*.onnx" "$BinDir\models\" -Force
  & "$BinDir\<app>.exe" --self-test
  & "$BinDir\<app>.exe" --verify-window "$PWD\assets\rig\qa_window.png"
  ```
- **CLI 診断契約（単一ソース）**：
  - `--self-test`：Phase 1 / Phase 2 で必須アセット範囲を分ける。
    - **Phase 1 必須**：POC PNG（`assets\poc\avatar_poc.png`）、ONNX 4 モデル（BlazeFace、`Fast192` と `Iris256` の**両方**、`ocec_c.onnx`）の同一プロセス内ロードとダミー推論出力形状（`[1,896,16]`/`[1,896,1]`、`[1,468,3]`/`[1,1]`、`[1,478,3]`/`[1,1]`、`eye_ocec=([2])`）、`spout2::sdk_version()`、カメラ・マイク一覧（`assets\rig\` は任意）。
    - **Phase 2 追加**：`assets\rig\rig.json` のスキーマ／不変条件と全リグ PNG の読み込み。合格時に `SELF_TEST_OK` と終了コード `0` を出力。
  - `--verify-window <png>`（必須）：Spout2 送信を有効にした**通常 GUI 経路**を 3 フレーム以上描画した後、プレビューの `CallbackFn` 末尾（全 UI 含め確認する場合は `Order::Foreground` 最終コールバック）で `gl.bind_framebuffer(READ_FRAMEBUFFER, host_fbo)`＋`gl.read_pixels` により実ウィンドウのバックバッファ（`info.screen_size_px` `[sw, sh]`）を読み出し、**上下反転（Y-flip）**して PNG 保存する。`r + g + b > 12` の非黒画素率 `non_black_pct` を算出し、**`non_black_pct >= 1.0%`** なら `WINDOW_VERIFY_OK ... non_black_pct=...` を出力し `ViewportCommand::Close` で終了、未満または保存失敗なら `WINDOW_VERIFY_FAILED` を出力して非 0 終了する。保存 PNG を `read_file` で目視確認する（オフスクリーン FBO 読み出しの `--render-qa` だけではデフォルト FBO 未復元の黒画面を検出できない）。
  - `--bench`（任意・実機カメラ確認）：ヘッドレスで `Fast192` 追跡ループを最大 150 フレーム（または 15 秒上限）実行し、カメラ名・選択形式・フレーム数・検出数・実測 fps・平均推論 ms・平均デコード ms・`frame_errs`/`decode_errs` を出力。他アプリ占有時は `0xC00D3704` 等を表示して異常終了せず診断可能にする。
- **実測目安（Ryzen 9 9950X3D、Fast192、1280×720 MJPEG、30.0 fps 同期）**：
  - `--bench`（ヘッドレス追跡単体）：150/150 フレーム検出 / **30.0 fps** / 推論 **2.06 ms** / デコード **6.25 ms** / CPU **0.79%** / RAM **45.3 MB**
  - GUI＋Spout2 実稼働時：CPU 約 **0.7%** / RAM 約 **150 MB**（20fps 時点の実測。NVIDIA GL/DX11 ドライバ＋Spout2 常駐費を含む）

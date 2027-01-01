# fast-head-pipeline

最短コスト・最小手戻りで人物の頭部3Dモデルを制作し、ベースカラー作成から Shader Editor での質感構築までを行うためのワークフロー／ログです。
### 完成イメージ
<img src="assets/renders/rendering-03.png" alt="完成イメージ" width="480" /><img src="assets/renders/rendering-04.png" alt="完成イメージ" width="480" />
### 他完成イメージ
<img src="assets/renders/HAlice-03.png" alt="他完成イメージ" width="480" /><
## 1. 推奨アドオンと注意点

- **有用なアドオン**: `F2`、`Draw Xray`
- **リトポロジー系アドオン**: `RetopoFlow 4`、`PolyQuilt` などの選択肢があるが、スナップ計算や Undo 履歴によるメモリ圧迫が大きくなる場合があるため、環境やメッシュ規模に応じて使い分ける

## 2. 作業環境（マルチディスプレイ構成）

- **デュアルディスプレイ推奨**
  - **サブディスプレイ**: 新しい Window を割り当て、さらに2分割して「正面」「側面」ビューを常時表示
  - **メインディスプレイ**: モデリング・編集作業に集中

## 3. リファレンス取り込みとモデリング（トポロジー設計）

1. 人物の顔写真を準備する。
   <img src="assets/renders/Front.jpg" alt="人物写真" width="50%" />
2. Blender の **Object Mode > Add > Image > Reference** から参照画像を取り込む。
3. 以下のトポロジーの流れを意識してリトポロジーを進める。
| トポロジー | HAliceトポロジー |
| :---: | :---: |
| <img src="assets/renders/Topology.png" alt="トポロジー" width="300" /> | <img src="assets/renders/HAliceTopology.png" alt="HAliceトポロジー" width="300" /> |
   1. **基本ループ**: 目・口・鼻の穴を囲むエッジループ
   2. **アイマスク状の流れ**: 眉 → コメカミ → 目の下を通り、鼻へつながる流れ
   3. **表情筋の流れ**: 口角上部からコメカミ方向へ抜ける流れ（笑顔を作る筋肉を意識）
   4. **頬骨の極点**: 頬骨の突起部分（Eポール＝5本のエッジが集まる箇所）
   5. **耳の構造**: 数字の「9」とアルファベット「Y」を意識した造形、および耳の穴の直前にある突起（耳珠／じじゅ）

## 4. UV展開とベースカラーマップ作成

1. モデリング完了後、UV エディターで UV 展開を行う。
2. テクスチャペイントで、顔写真データを **Stencil** として使い大まかなペイントを入れる。
3. **UV > Export UV Layout** で出力した画像と、テクスチャペイントで得た画像の2つを Photoshop 等のレイヤー機能で合成し、最終的な画像を **Shader Editor** のベースカラーマップ（`Image Texture`）として使用する。

## 5. Shader Editor での質感構築
  <img src="assets/renders/ShaderEditor.png" alt="Shader Editor" width="50%" />
色味を起点に、ツヤ（`Roughness`）と肌内部の透け感（`Subsurface`）を決め、微細なキメ（`Noise Texture` + `Bump` / `Normal Map`）を重ねてリアル寄りの肌質に仕上げる。

- **主な使用・検討ノード**
  - `Principled BSDF`（`Subsurface` / `Roughness` / `Normal` 各入力）
  - `Map Range`
  - `Noise Texture`
  - `Bump`
  - `Normal Map`
  - `ColorRamp`
  - `Mix`
  - `Mapping`
  - `RGB Curves`

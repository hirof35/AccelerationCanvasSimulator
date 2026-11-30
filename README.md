# 加速度シミュレーター（JavaScript版）

2次元空間における物体の加速度・速度・位置の変化をリアルタイムで計算・描画するシミュレーションツールです。  
固定タイムステップ（`dt = 1/60` 秒）による数値積分（セミインプリシット・オイラー法）と線形抗力（空気抵抗・減衰）に対応しています。

## 特徴

- **物理コアの分離（`src/simulation.js`）:** 描画に依存せず、ステップ実行や一括シミュレーションが可能
- **固定タイムステップ積分:** ディスプレイのリフレッシュレート（60Hz / 120Hz など）に左右されにくい挙動
- **リアルタイム描画（`src/AccelerationCanvasSimulator.jsx`）:** HTML5 Canvas 上で軌跡・速度ベクトル・加速度ベクトルを可視化
- **パラメータ操作:** 水平加速度、重力加速度、抗力係数をスライダーで調整し、ジャンプ（上向きインパルス）やリセットが可能

## ディレクトリ構成

```text
accel-simulator/
├── src/
│   ├── simulation.js                  # 物理演算エンジン（純粋な JavaScript）
│   └── AccelerationCanvasSimulator.jsx # React + Canvas 描画コンポーネント
└── README.md
物理モデルの概要各ステップ $\Delta t$ で合成加速度を計算し、速度・位置を順に更新します。合成加速度:$$a_x = a_{\text{input}, x} - k \cdot v_x, \quad a_y = g_y - k \cdot v_y$$速度更新:$$v_x \leftarrow v_x + a_x \Delta t, \quad v_y \leftarrow v_y + a_y \Delta t$$位置更新:$$x \leftarrow x + v_x \Delta t, \quad y \leftarrow y + v_y \Delta t$$※ $k$ は線形抗力係数（linearDrag）で、定加速度入力時に終端速度へ収束する挙動を表現します。使い方1. 物理エンジンの単体利用（Node.js / ブラウザ ES Modules）package.json に "type": "module" を設定している場合、そのまま実行できます。JavaScriptimport { AccelerationSimulator } from './src/simulation.js';

const sim = new AccelerationSimulator(
  { position: { x: 0, y: 0 }, velocity: { x: 0, y: 0 } },
  { dt: 0.1, constantAccel: { x: 2.5, y: 0 }, linearDrag: 0.1 }
);

const history = sim.simulateFor(3.0);
const last = history[history.length - 1];

console.log({
  time: Number(last.time.toFixed(1)),
  x: Number(last.position.x.toFixed(2)),
  vx: Number(last.velocity.x.toFixed(2)),
  ax: Number(last.acceleration.x.toFixed(2)),
});
2. React コンポーネントとしての利用React プロジェクトに src/AccelerationCanvasSimulator.jsx を配置し、親コンポーネントから読み込みます。JavaScriptimport { AccelerationCanvasSimulator } from './src/AccelerationCanvasSimulator.jsx';

export default function App() {
  return (
    <main style={{ padding: 24 }}>
      <h1>加速度シミュレーター</h1>
      <AccelerationCanvasSimulator/>
    </main>
  );
}
拡張アイデアキーボード操作: WASD や矢印キーで推進加速度を動的に変更複数物体・衝突判定: 複数の剛体配列をループ処理し、物体同士の反発を追加グラフ表示: 時刻ごとの位置・速度・加速度の推移グラフを併設

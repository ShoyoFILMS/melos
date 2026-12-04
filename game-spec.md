# MELOS 生成HTML（ゲーム）仕様書 — AI操作用リファレンス

MELOS のエディタ（`editor.html`）の「💾 ゲームHTMLを出力」で生成される **単一の `game.html`** の内部仕様。AIがこのゲームHTMLを**理解・操作・拡張**する際に読み込む前提で書かれている。

> 生成物は依存ライブラリなしの単一HTML。全ロジックは末尾の1つの `<script>` に入っている。エディタ側の仕様は `editor-spec.md` を参照。

---

## 1. 座標系とサイズ

- 単位はすべて**論理px**。原点は `#stage-container` の左上（0,0）。
- ゲームは `AREA_W × AREA_H` のAREAを**縦に `AREA_COUNT` 個積み重ねた**構造。出力時にエディタのステージ実寸（現在800×600）から決まる定数として `<script>` 冒頭に埋め込まれる：
  ```js
  const AREA_W = 800, AREA_H = 600, AREA_COUNT = 2; // 例
  ```
- **AREA index は 0 が最上部**。AREA `a` は Y座標 `[a*AREA_H, (a+1)*AREA_H)` を占める。
- プレイヤーのY座標 `py` は全AREAを通した**連続座標**。表示は `#stage-container` を `translateY(-(currentArea*AREA_H))` して1AREA分だけ見せる（トランジションなし＝瞬時切替）。
- **画面フィット**：`#camera` 全体を `transform: scale(s)`（`s = min(画面幅/AREA_W, 画面高/AREA_H, 1)`、アスペクト比維持・拡大は等倍まで）。ロード時と `resize` / `orientationchange` で再計算。**スケールは見た目だけで物理座標には影響しない**。要素の位置は常に `offsetLeft/offsetTop`（論理値）で扱うこと。

---

## 2. DOM構造

```html
<div id="camera">            <!-- 表示窓。JSで width=AREA_W, height=AREA_H。transform:scale で画面フィット -->
  <div id="stage-container"> <!-- width=AREA_W, height=AREA_COUNT*AREA_H。translateYでカメラ移動 -->
    <div id="player"></div>
    <!-- 配置要素がここに展開される（§3） -->
  </div>
  <div id="clear-screen">🎉 STAGE CLEAR!!</div>  <!-- クリア時に display:flex -->
</div>

<div id="touch-controls">    <!-- スマホ用。@media(pointer:coarse) でのみ表示 -->
  <button id="btn-left">◀</button>  <button id="btn-right">▶</button>   <!-- 左下 -->
  <button id="btn-down">▽</button>  <button id="btn-jump">⤒</button>    <!-- 右下 -->
</div>
```

### 配置要素の共通形式
```html
<div class="<クラス>" id="<一意ID>" data-area="<AREA番号>"
     [data-kind="heading|image|sound|video"]
     [data-trigger="area|stand"]      <!-- sound/videoのみ -->
     [data-plain="1"]                 <!-- 装飾オフ -->
     [data-fn="onInteract_N"]         <!-- interactableのみ -->
     [data-target="<要素ID>"]          <!-- warpのみ -->
     style="left:..; top:..; width:..; height:..;[ font-size:..;]">内容</div>
```
- `id` は全要素で一意（既定 `el-1`, `el-2`, ...）。`top` は **AREAオフセット込みの絶対座標**。
- `data-area` はその要素が属するAREA index。ワープ/リスポーン/メディア再生のAREA判定に使われる。

---

## 3. 要素タイプ（クラス）と物理挙動

| クラス | 名称 | 挙動 |
|---|---|---|
| `platform` | 足場 | 全方向ソリッド。上に着地（許容8px）、下から頭ぶつけ（許容8px）、横は壁。 |
| `oneway` | 通り抜け足場 | **上から降りてきた時のみ着地**（許容2px）。下・横は素通り。 |
| `checkpoint` | チェックポイント | 重なると復活地点を更新。取得中は `.active` が付く（1つだけ）。 |
| `hazard` | 戻り | 重なると復活地点（スタート or 直近CP）へ即リスポーン。 |
| `interactable` | インタラクト | 重なり＋**下キーを押した瞬間**に `data-fn` のグローバル関数を呼ぶ。 |
| `warp` | ワープ | 重なり＋**下キーを押した瞬間**に `data-target` の要素中心へ移動＋AREA切替＋速度リセット。押しっぱなしでは再発火しない（相互ワープ対策）。 |
| `empty` | 空 | 当たり判定なし。画像・HTMLを入れる器。 |
| `start` | スタート | 単一。スポーン地点（中心X、上端-40）。`data-area` が初期AREA。無い場合は (20,20)/AREA0。 |
| `goal` | ゴール | 単一。重なると `cleared=true`、クリア画面表示、ループ停止。 |

### AREA境界・世界境界
- 中間境界：上下のAREAへ**運動量を保持したまま**移動（カメラ瞬時切替）。
- 最上端＝天井（`vy=0` で停止）。最下端＝床（着地・`grounded=true`）。左右＝壁（クランプ）。

---

## 4. 内容の種類（data-kind）と表示CSS

要素の「見た目の中身」はエディタで設定され、以下のCSSで表示される：

```css
[data-area] { white-space: pre-line; }                 /* テキストの改行(\n)がそのまま表示される */
[data-area] img { max-width: 100%; max-height: 100%; }
[data-area] iframe, [data-area] video { width: 100%; height: 100%; border: 0; pointer-events: none; }
[data-kind="heading"] { font-size: 28px; font-weight: 800; }   /* 見出し（inline font-size があればそちらが優先） */
[data-plain] { background: transparent !important; border-color: transparent !important;
               box-shadow: none !important; color: #000; }      /* 装飾オフ＝背景/枠なし・黒文字 */
```

| data-kind | 中身のHTML | 備考 |
|---|---|---|
| （なし=text） | 平文（`\n` 改行入り可） | pre-line で改行表示 |
| `heading` | 平文 | 28px/太字の定型スタイル |
| `image` | `<img src="...">` | |
| `sound` | `♪<audio src="..." preload="auto"></audio>` | ♪は可視ラベル |
| `video` | YouTube→`<iframe src="https://www.youtube.com/embed/ID?enablejsapi=1..." allow="autoplay; encrypted-media">` ／ ニコニコ→`<iframe src="https://embed.nicovideo.jp/watch/ID?jsapi=1&playerId=1" allow="autoplay; encrypted-media">` ／ mp4→`<video src="..." preload="auto" playsinline>` | |

### src の形式（3種類が混在しうる）
- **パス参照**：`src="assets/pic.png"` 等。**実ファイルを game.html から見たその場所に配置する必要がある**（エディタの既定モード。出力が軽い）。
- **URL参照**：`https://…`。再生時にアクセス可能であることが前提。
- **Base64埋め込み**：`data:...`。単一ファイル完結（重い）。

### 装飾オフ（data-plain）
物理挙動は**そのまま**（見えない足場に黒文字が乗る等が可能）。見た目だけ背景/枠/影を消し文字を黒にする。

---

## 5. 音・動画の再生制御（data-trigger）

- 対象は `[data-trigger]` を持つ全要素。中のメディアは `querySelector('audio,video,iframe')` で取得。
- **`data-trigger="area"`**：プレイヤーが**その要素のAREAにいる間**再生。AREAに入ると最初から再生、出ると一時停止。
- **`data-trigger="stand"`**：プレイヤーが**その要素の上に着地している間**再生（`groundedOnEl === その要素`）。乗ると最初から、降りると一時停止。※足場系タイプに設定した場合に意味を持つ。
- **自動再生の解禁**：ブラウザのポリシーにより、最初のキー入力/タッチ（`audioUnlocked=true`）までは再生しない。以降は自動制御。
- **YouTube** は `enablejsapi=1` のiframeに `postMessage` で**JSON文字列**コマンド送信（`playVideo` / `pauseVideo` / `seekTo`）。外部スクリプト不使用。
- **ニコニコ動画** は `jsapi=1` のiframe（`embed.nicovideo.jp`）に `postMessage` で**オブジェクト**送信（`{sourceConnectorType:1, playerId:'1', eventName:'play'|'pause'|'seek'}`、seek時は `data:{time:0}`）。iframe の `src` に `embed.nicovideo.jp` を含むかで YouTube と判別（`isNico()`）。非公式APIのため将来変更の可能性あり。
- **ニコニコ iframe の再生成**：ニコニコのプレイヤーは、コンテナのサイズ・描画が確定する前（初期HTMLのパース時点）に読み込まれると「非表示」と判定されてプレイヤーが初期化されない。このため `load` 後に `recreateNicoFrames()` で `embed.nicovideo.jp` の iframe を属性ごと作り直し、サイズの確定したコンテナ内で再読み込みさせる（YouTube/mp4 には不要なので対象外）。
- ループ再生はしない（メディア自体の `loop` 属性を足せば可能）。

---

## 6. 物理定数と状態変数

```js
const GRAVITY = 0.6, MOVE_SPEED = 5, JUMP_FORCE = -12;
const P_W = 30, P_H = 30;    // プレイヤーサイズ
```

### グローバル状態（`<script>` トップレベルの `let`）
| 変数 | 意味 |
|---|---|
| `px, py` | プレイヤー左上の論理座標（`py` は連続座標） |
| `vx, vy` | 速度 |
| `grounded` | 接地状態（ジャンプ可能か） |
| `groundedOnEl` | いま乗っている足場要素（毎フレーム再計算。最下端の床では null） |
| `cleared` | クリア済みか（true でループ停止） |
| `currentArea` | 現在表示中のAREA index |
| `downPrev` | 前フレームの下キー状態（エッジ判定用） |
| `audioUnlocked` | 初回入力済みか（メディア再生解禁） |
| `respawnX, respawnY, respawnArea` | 復活地点 |

> ⚠️ `let` 宣言のため **`window.px` ではアクセス不可**。同一ページ実行コンテキストでは素の識別子 `px` 等で参照する。
> `keys` と `loop / updateCamera / rect / overlap / respawn / fitScale / playMedia / pauseMedia / updateMedia` は `DOMContentLoaded` のクロージャ内にあり、**外部から直接呼べない**。
> `onInteract_N` は関数宣言なので `window.onInteract_N` で参照・上書き可能。

---

## 7. 入力モデル

| 操作 | キーボード | タッチ |
|---|---|---|
| 左 / 右 | ←→ / A D | `#btn-left` / `#btn-right` |
| ジャンプ | ↑ / W / Space（接地時のみ） | `#btn-jump` |
| 下（調べる/ワープ） | ↓ / S | `#btn-down` |

- 下キーは**エッジ判定**：`downEdge = keys.down && !downPrev`。インタラクトとワープはこの瞬間だけ発火。
- キーボードは `window.onkeydown/onkeyup`。タッチは各ボタンの `pointerdown/up/leave/cancel`。どの入力でも `audioUnlocked = true` になる。

---

## 8. ゲームループの処理順（1フレーム）

1. `cleared` なら停止。`downEdge` 算出。
2. `vx` 決定、`vy += GRAVITY`、次位置 `nx, ny` 計算。`grounded=false; groundedOnEl=null;`
3. **AREA境界判定**（上：AREA--/天井、下：AREA++/床）。
4. `platform`（全方向、着地で `groundedOnEl` 記録）→ `oneway`（上からのみ、同）の順に衝突解決。
5. 左右の壁クランプ。`px, py` 確定。
6. `checkpoint` 重なり → 復活地点更新＋`.active` 付替え。
7. `hazard` 重なり → `respawn()`（位置・速度・AREAを復元）。
8. `downEdge` かつ `interactable` 重なり → `window[data-fn]()` 呼び出し。
9. `downEdge` かつ `warp` 重なり → 飛び先中心へ移動＋AREA切替＋速度0（最初の1つだけ）。
10. `goal` 重なり → `cleared=true`、クリア画面。
11. `updateMedia()`（AREA/接地の変化に応じ再生・一時停止）。
12. プレイヤー描画、`downPrev` 更新、`requestAnimationFrame(loop)`。

---

## 9. インタラクトの対の関数

インタラクト要素には `data-fn="onInteract_N"` が付き、**グローバル関数が自動生成**されている：
```js
function onInteract_1() {
    // TODO: el-XX が作動したときの処理を記述
    console.log('el-XX が作動しました');
}
```
- `N` は出力時の連番（**要素IDとは別**。エディタで再出力すると採番が変わりうるが、要素と関数の対応は `data-fn` で常に取れる）。
- AIはこの関数本体を書き換えて挙動を実装する。**手書きした本体はエディタの読み込み機能で保持される**（editor-spec.md §読み込み参照）。

---

## 10. AIによる操作・拡張の方法

### 状態を読む（同一ページのコンソール/eval）
```js
px, py, vx, vy, currentArea, grounded, cleared   // 素の識別子で
```

### 入力を送る（プレイヤーを動かす）
`keys` には触れないので**イベントをdispatch**する：
```js
window.dispatchEvent(new KeyboardEvent('keydown', { key: 'ArrowRight' }));
window.dispatchEvent(new KeyboardEvent('keyup',   { key: 'ArrowRight' }));
window.dispatchEvent(new KeyboardEvent('keydown', { key: ' ' }));        // ジャンプ
window.dispatchEvent(new KeyboardEvent('keydown', { key: 'ArrowDown' })); // 調べる/ワープ
window.dispatchEvent(new KeyboardEvent('keyup',   { key: 'ArrowDown' }));
```
タッチUI経由なら `document.getElementById('btn-right').dispatchEvent(new PointerEvent('pointerdown',{bubbles:true}))`（解除は `pointerup`）。

### 要素を調べる
```js
document.querySelectorAll('.platform, .oneway, .checkpoint, .hazard, .interactable, .warp, .empty');
el.dataset.area / el.dataset.kind / el.dataset.trigger / el.dataset.plain;
warpEl.dataset.target;      // ワープ先の要素ID
itEl.dataset.fn;            // 対の関数名
```

### インタラクトの挙動を実装/差し替え
```js
onInteract_1 = function() { /* 好きな処理 */ };
```

### 注意点
- 位置は `offsetLeft/offsetTop`（scaleの影響を受けない論理値）で扱う。特定AREA `a` 内のローカルYは `py - a*AREA_H`。
- ループは `requestAnimationFrame` 駆動。**非表示タブではブラウザにスロットリングされ停止**するため、ヘッドレス検証時は注意。
- パス参照のメディア（`src="assets/…"`）は、game.html から見たその場所に**実ファイルを置かないと表示/再生されない**。
- `file://` で開くとYouTube等が制限される場合がある。ローカルHTTPサーバ推奨。

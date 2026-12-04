# MELOS エディター（editor.html）仕様書 — AI更新用リファレンス

MELOS のステージエディタ `editor.html` の内部構造をまとめたもの。AIがエディタを**改修・拡張**する際に読み込む前提で書かれている。

> `editor.html` は単一HTML。左が編集UI（サイドバー＋盤面）、内部に「出力されるゲームのテンプレート」を内蔵しており、ボタン1つで `game.html` を生成する。生成物側の仕様は `game-spec.md` を参照。

---

## 1. ファイル全体構成

`editor.html` には **2つの `<script>`** がある：

1. **`<script id="game-template" type="text/template">`**
   出力される `game.html` の**丸ごとのひな形**（HTML＋CSS＋ゲームエンジン）。`type="text/template"` なので実行されず、テキストとして保持される。プレースホルダを置換して出力する。
2. **メインのエディタ用 `<script>`**（末尾）
   盤面編集・AREA管理・メディア・出力/読み込みなどエディタ本体のロジック。

### ⚠️ 最重要の落とし穴：`</script>` の扱い
HTMLパーサは文字列中でも `</script>` を見るとスクリプトを閉じてしまう。以下を厳守：

- **メインスクリプト内に生の `</script>` を書かない。** 置換で出力する際は `'<\/script>'`（バックスラッシュ入り。JS上は同じ意味）と書く。
  ```js
  .replace(/<\\\/script>/g, '<\/script>');   // ← 正しい
  ```
- **`game-template` 内のゲーム側スクリプトの閉じタグは `<\/script>`（エスケープ）で書く。** 出力時に上記 replace で正しい `</script>` に戻る。

これを破ると「エディタJSが丸ごと構文エラーで起動しない」等の致命的バグになる（過去に実際に発生）。

---

## 2. UI構造（サイドバー）

```
#menu-sidebar
├─ AREA操作
│   ├─ #area-indicator                     : 「AREA n / N」表示
│   ├─ #add-above-btn / #add-below-btn     : 現在の上/下にAREA追加して表示
│   ├─ #show-up-btn / #show-down-btn       : 上/下のAREAへ（端では disabled）
│   └─ #delete-area-btn                    : 現在のAREAを削除（1つしか無ければ disabled）
├─ 要素パレット : .palette-item[draggable][data-type]（9種）
├─ #selected-panel（選択時のみ表示）
│   ├─ #sel-id            : 選択要素のID表示
│   ├─ #type-select       : 種類変更（start/goal では非表示）
│   ├─ #warp-target-box   : ワープ選択時のみ。#warp-target で飛び先ID選択（全AREA横断）
│   ├─ #kind-box          : 内容の種類 #kind-select（テキスト/見出し/画像/音/動画）
│   │   └─ #media-box（画像/音/動画のとき表示）
│   │       ├─ #embed-mode    : アップロード方式（path=パス参照【既定】 / base64=埋め込み）
│   │       ├─ #prefix-box    : #asset-prefix フォルダ接頭辞（既定 "assets/"、pathモード時のみ表示）
│   │       ├─ #media-file    : ファイル選択（acceptは種類に応じ自動設定）
│   │       ├─ #path-hint     : 「実ファイルを◯◯に置いてください」等の案内
│   │       ├─ #media-url     : URL/パスの手入力欄
│   │       └─ #trigger-box   : #trigger-select 再生条件（area/stand。音/動画のみ表示）
│   ├─ #fontsize-box      : #font-size-input 文字サイズ(px)
│   ├─ #fixed-note        : start/goal選択時の注記
│   ├─ #plain-box         : #plain-toggle「出力時に装飾」チェック（既定ON）
│   └─ #delete-node-btn   : 要素削除（start/goal では非表示）
├─ #load-input-btn / #load-file-input : ゲームHTMLを読み込み（再編集）
└─ #save-output-btn : ゲームHTMLを出力

#workspace > #editor-stage-view : 盤面（800×600固定）。中に .editor-area を重ねる
```

---

## 3. データモデル

### AREA
- `areaEls: HTMLElement[]` … `.editor-area` の配列。**index 0 = 最上部**。
- 表示中のAREAのみ `display:block`、他は `none`。`currentArea` が現在index。
- 盤面 `#editor-stage-view`（800×600）内に各 `.editor-area`（100%×100%）を重ねる。

### 配置要素（ノード）のDOM
```html
<div class="editor-node type-<type>" data-type="<type>" data-id="el-N"
     [data-target="<id>"] [data-kind="..."] [data-trigger="..."] [data-plain="1"] [data-src="assets/x.png"]
     style="left/top/width/height[/font-size]">
  <div class="node-content">中身（テキスト or メディアHTML）</div>
  <div class="resize-handle"></div>
</div>
```

| 属性/プロパティ | 意味 |
|---|---|
| `data-type` | エディタ内部のタイプ（TYPESのキー） |
| `data-id` | 全要素で一意（`idCounter` で採番、`el-1`...） |
| `data-target` | ワープのみ。飛び先要素の `data-id` |
| `data-kind` | 内容の種類 `heading/image/sound/video`（text のときは属性なし） |
| `data-trigger` | 音/動画のみ。`area`（AREAに入ったら）/ `stand`（乗ったら） |
| `data-plain` | `"1"` で「出力時に装飾」オフ |
| `data-src` | **パス参照アップロードの出力用パス**。表示中の `.node-content` はBase64プレビューで、出力時にこのパスへ差し替える（§6） |
| `el._fnBody`（JSプロパティ） | 読み込んだゲームの `onInteract_N` 関数本体（文字列）。出力時に既定スタブの代わりに書き戻す |
| `el.style.fontSize` | 文字サイズ。inline なので heading の既定CSS(28px)より優先される |

### 要素タイプ定義 `TYPES`
```js
const TYPES = {
  start:      { label:'START',        cls:'start',        w:80,  h:20 },
  goal:       { label:'GOAL',         cls:'goal',         w:80,  h:20 },
  platform:   { label:'足場',         cls:'platform',     w:150, h:40 },
  oneway:     { label:'通り抜け足場', cls:'oneway',       w:150, h:20 },
  checkpoint: { label:'CP',           cls:'checkpoint',   w:40,  h:40 },
  hazard:     { label:'戻り',         cls:'hazard',       w:60,  h:40 },
  interact:   { label:'操作',         cls:'interactable', w:60,  h:40 },
  warp:       { label:'ワープ',       cls:'warp',         w:60,  h:40 },
  empty:      { label:'空',           cls:'empty',        w:60,  h:40 },
};
const FIXED_TYPES = ['start', 'goal']; // 全AREAで単一・削除不可・種類変更不可
const CLASS2TYPE  = { ...出力クラス→タイプの逆引き（interactable→interact に注意）... };
```
- 色は CSS の `.type-<type>`（パレットとノードで共用）。装飾オフの要素はエディタ上で点線枠＋半透明＋黒文字（`[data-plain]{color:#000}`）。

---

## 4. 編集操作

- **配置**：パレットを盤面へドラッグ＆ドロップ（`dragstart` で `data-type` を渡し、`drop` で中心配置の `createNode`）。
- **移動/リサイズ**：本体ドラッグ / 右下ハンドル。グローバル変数 `activeDrag/activeResize` ＋ `document` の `mousemove/mouseup`。
- **テキスト編集**：ダブルクリックで `contentEditable = 'plaintext-only'`（**改行が `<div>` ではなく `\n` で入る**）。blurで解除。メディア種類（image/sound/video）の要素は編集不可（HTMLが壊れるため）。
  - 注意：エディタの `.node-content` は `white-space:nowrap` のため、**編集画面では改行が1行に見える**が、`\n` はデータとして保持され、**出力ゲームでは `[data-area]{white-space:pre-line}` により改行表示される**。
- **選択**：クリックで `selectNode`（ハイライト＋パネル表示）。空白クリックで `deselect`。
- **種類変更**：`changeType(el,newType)` … class・data-type・（既定ラベルのままなら）ラベルを張替え。位置・サイズ維持。FIXED_TYPESへは変更不可。
- **単一インスタンス**：start/goal は `createNode` 時に `removeExisting` で全AREAから旧を削除。削除ボタン・種類変更UIは非表示（注記を表示）。

### AREA管理
| 関数 | 役割 |
|---|---|
| `makeAreaEl / reorderAreaDom / updateAreaUI / showArea(i)` | 生成・並べ替え・UI更新（ボタン活性含む）・表示切替 |
| `addAreaAbove()` / `addAreaBelow()` | 現在の上/下に挿入して表示 |
| `deleteCurrentArea()` | 現在のAREAを**中の要素ごと**削除。最後の1つは不可。start/goalが含まれる場合は警告を追加した confirm を出す |

---

## 5. 内容の種類（kind）とメディア

- `setKind(el, kind)` … `data-kind`/`data-trigger` を設定し、中身を切替（メディア→テキスト系はラベルに戻し `data-src` 解除。メディア間の変換は src を引き継ぐ）。
- `applyMedia(el, src)` … kind に応じて `.node-content` のHTMLを構築：
  - image → `<img src>` ／ sound → `♪<audio src preload="auto">` ／
  - video → YouTube URLなら `toYoutubeEmbed()` で `youtube.com/embed/ID?enablejsapi=1...` の `<iframe>`、ニコニコURLなら `toNicoEmbed()` で `embed.nicovideo.jp/watch/ID?jsapi=1&playerId=1` の `<iframe>`（いずれも `allow="autoplay; encrypted-media"`）、それ以外は `<video src preload="auto" playsinline>`。
- `currentMediaSrc(el)` … 中の img/audio/video/iframe の src を返す。
- `escAttr(s)` … `"` のみ `&quot;` にエスケープ。

### アップロード方式（#embed-mode、既定 = path）
ブラウザは実ファイルパスを渡さないため、**パス参照はファイル名＋接頭辞で組み立てる**：

| モード | 動作 |
|---|---|
| **path（既定）** | FileReaderでBase64を読み**プレビューとして表示**しつつ、`data-src = 接頭辞+ファイル名` を保持。**出力時にBase64をこのパスへ差し替える**（＝出力は軽い）。案内 `#path-hint` に「実ファイルを◯◯に置け」と表示 |
| base64 | Base64をそのまま `src` に。`data-src` は削除（＝出力もBase64。単一ファイル完結） |

- **要素ごとに独立**（混在可）。モード切替は「次のアップロード」から効く。
- `#media-url` に手入力すると**直接参照**になり `data-src` は解除（アップロードの上書き）。
- パス参照の実ファイルは **game.html から見た `接頭辞+ファイル名` の場所**にユーザーが自分で置く。editor.html を同じフォルダで開けば編集中も同パスで解決される。

### 文字サイズ / 装飾トグル
- `#font-size-input` → `el.style.fontSize`（空欄で解除）。編集画面に即反映、出力styleに含まれ、読み込みで復元。
- `#plain-toggle`（既定ON=装飾あり）→ OFFで `data-plain="1"`。出力ではゲームCSSが背景/枠/影を消し**文字を黒**にする。物理挙動は不変。

---

## 6. 出力処理（`#save-output-btn`）

1. `AREA_W/AREA_H = stageView.clientWidth/Height` を計測（現在800×600）。
2. `areaEls` を順に走査し、各ノードを **`top += area*AREA_H`** のオフセット付きでHTML文字列化：
   - 共通属性：`id` `data-area`、（あれば）`data-kind` / `data-trigger` / `data-plain`、style（font-size含む）。
   - `interact` … `class="interactable" data-fn="onInteract_N"`（Nは**出力時の連番**）。関数本体は `el._fnBody` があればそれ、無ければ既定スタブを `fnsHtml` へ。
   - `warp` … `class="warp" data-target`。
   - **中身**：kind がメディア（image/sound/video）なら `innerHTML`、それ以外（text/heading。emptyのテキストも）は `innerText`（`\n` 維持）。
   - **`data-src` があるメディア要素**は `inner.replace(/src="data:[^"]*"/, 'src="<パス>"')` で**Base64→パス差し替え**（Base64指定の要素はそのまま）。`data-src` 自体は出力に含まれない。
3. テンプレート置換：
   ```js
   template
     .replaceAll('__AREA_W__', AREA_W).replaceAll('__AREA_H__', AREA_H)
     .replaceAll('__AREA_COUNT__', areaEls.length)
     .replace('__NODES_PLACEHOLDER__', () => nodesHtml)     // 関数replacerで $ 誤置換を回避
     .replace('__INTERACT_FUNCTIONS__', () => fnsHtml)
     .replace(/<\\\/script>/g, '<\/script>');               // 閉じタグ復元
   ```
4. Blob化して `game.html` としてダウンロード。

### プレースホルダ一覧
| プレースホルダ | 置換内容 |
|---|---|
| `__AREA_W__` / `__AREA_H__` | AREA寸法（複数箇所→`replaceAll`） |
| `__AREA_COUNT__` | AREA数 |
| `__NODES_PLACEHOLDER__` | 全要素の `<div>` 群 |
| `__INTERACT_FUNCTIONS__` | インタラクトの対の関数群 |

---

## 7. 読み込み処理（`#load-input-btn` → `importGameHtml`）

出力した `game.html` を読み込んで**エディタ状態を復元**する（ラウンドトリップ）。

### フロー
`#load-input-btn` → 隠しfile input → FileReader → confirm → `importGameHtml(text)`。失敗は `alert`。**バリデーション先行**（`#stage-container` 不在なら throw）なので不正ファイルで既存作業は壊れない。

### 処理内容
1. `DOMParser` でパース、`AREA_W/H/COUNT` を正規表現で取得（フォールバックあり）。
2. `extractInteractBodies(text)` で `onInteract_N` の**関数本体**を抽出（`findMatchingBrace` は文字列/コメント/ネストを考慮）。
3. 既存AREAを全削除して作り直し、各要素を走査：
   - `CLASS2TYPE` でタイプ復元、`data-area` と `top - area*AREA_H` でローカル座標復元、`createNode(..., el.id)`。
   - `fontSize` / `data-kind` / `data-trigger` / `data-plain` を復元。
   - 中身：メディアkindは `innerHTML`、それ以外は `extractPlainText(el)`（**旧版が出力した `<div>`/`<br>` 改行も `\n` に正規化**）。
   - warp は `data-target`、interact は `_fnBody` を復元。
4. `idCounter` を既存 `el-N` の最大値に合わせ、`showArea(0)`。

### 往復で保持されるもの / されないもの
- **保持**：AREA構成・タイプ・ID・位置/サイズ・所属AREA・テキスト（改行含む）・文字サイズ・kind・再生条件・装飾オフ・ワープ先・**interactの手書き関数本体**・メディアHTML。
- **保持されない**：
  - ゲームテンプレート由来の定型部分（エンジンJS・CSS等）は読み込み対象外。出力のたびに**最新の `game-template` で再生成**される（＝エンジン改修後、既存ステージを読込→再出力するだけで反映できる）。
  - **パス参照要素のBase64プレビュー**：出力にはパスしか残らないため、読み込み後のプレビューは実ファイルが該当パスに存在する場合のみ表示される（仕様）。

---

## 8. 初期化

`init()` … AREA0を1つ作り、`createNode('start', 50, 500)` と `createNode('goal', 670, 100)` を配置して `showArea(0)`。

---

## 9. よくある改修タスクの手順

### 新しい要素タイプを追加する
1. `TYPES` にエントリ追加（`label/cls/w/h`）。
2. サイドバーに `.palette-item type-X`（`draggable data-type="X"`）を追加。
3. CSS に `.type-X`（パレット/ノード共用の色）を追加。
4. 変換可能にするなら `#type-select` に `<option value="X">` を追加。
5. **出力**：`game-template` に `.X` のCSSと**エンジンの挙動**を追加。特殊属性が要るなら出力処理に分岐を追加。
6. 単一インスタンスにするなら `FIXED_TYPES` と `createNode` の `removeExisting` 分岐を調整。
7. **読み込み対応**：`CLASS2TYPE` に「出力クラス→type」を追加し、importGameHtml の要素セレクタ（`.start, .goal, ...`）にもクラスを追加。往復で保持したい独自データがあれば import/export 両方に分岐を足す。

### ゲームの物理・挙動を変える
- `game-template` 内のゲーム側 `<script>`（`loop()` など）を編集。**閉じタグは `<\/script>`（エスケープ）**のまま維持。

### 盤面サイズ/スマホ対応
- 盤面は `#editor-stage-view`（CSS 800×600固定）。出力時にこの実寸が `AREA_W/AREA_H` として埋め込まれる。
- スマホ対応（カメラ `transform:scale`・タッチUI）は**出力テンプレート側のみ**にあり、エディタ編集画面には無い。

---

## 10. 検証の勧め（改修後）

- **出力ロジック**：Node等でテンプレートを読み、置換を再現して「クラス/属性/関数生成/`</script>`健全性/`node --check`」を確認。
- **エディタUI**：ローカルHTTPサーバ経由でブラウザに読み込み、`createNode`・`setKind`・`applyMedia` 等を直接呼ぶか、UIイベント（`dispatchEvent`）で操作して確認。ファイル選択は `DataTransfer` に `File` を入れて `change` を発火すれば再現できる。**本物の出力**は `URL.createObjectURL` と `HTMLAnchorElement.prototype.click` を一時差し替えてBlobを捕捉するとテストできる。
- **ラウンドトリップ**：構築→出力→`importGameHtml`→再出力で、要素数/位置/AREA/kind/trigger/plain/`_fnBody`/メディアsrc（パス/Base64）の往復を確認。不正文字列で既存状態が壊れないことも見る。
- ゲームの実挙動は `requestAnimationFrame` 駆動のため、**非表示タブでは停止**する点に注意（物理は決定的シミュレーションで別途確認するとよい）。

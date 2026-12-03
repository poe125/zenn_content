---
title: "サンタになって家から出られなくなるドット絵脱出ゲームを作った"
emoji: "🎅"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["javascript", "canvas", "gamedev", "pixelart", "githubpages"]
publication_name: nislab
published: false
---
# 私たちの研究室(Nislab)

https://nisk.doshisha.ac.jp/

# アドベントカレンダー 4 日目~

https://nisk-doshisha.github.io/nislab-advent-calendar/2026/

## はじめに
クリスマスなので、サンタが主人公の小さなドット絵ゲームを作りました。

今夜最後の家にプレゼントを届けたら、家から出られなくなってしまう……という、**少しホラーな脱出ゲーム**です。

![タイトル画面](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_title.png?raw=true =500x)

作るときに決めたルールは次の3つです。

- ライブラリを使わず、**HTML5 Canvas + 素の JavaScript** だけで作る
- ドット絵も音も**コードの中で作る**（画像ファイル・音声ファイルを使わない）
- **GitHub Pages** で公開して、ブラウザだけで遊べるようにする

なお、実装は Claude Code と相談しながら進めました。

## 遊んでみる
ブラウザですぐ遊べます。1回5〜10分くらいです。

https://poe125.github.io/santa-escape/

| キー | 操作 |
| --- | --- |
| 矢印キー / WASD | 移動 |
| Z / Space | 調べる・進む |
| X | キャンセル |

スマホでは画面下にボタンが出ます。ソースコードはこちらです。

https://github.com/poe125/santa-escape

:::message alert
ここから先はゲームの仕組みに触れるので、**ネタバレ**を含みます。先に遊んでもらえると嬉しいです。
:::

### ストーリー
1. 12月24日の深夜、屋根の上から煙突に入る
2. 暖かいリビングで、ツリーの下にプレゼントを置く
3. その瞬間、明かりが消えて「カチャリ」と鍵の閉まる音がする
4. 家の中を調べて手がかりを集め、玄関の番号錠を開けて脱出する

![屋根の上](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_roof.png?raw=true =400x)
![暖かいリビング](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_living.png?raw=true =400x)

プレゼントを置くと、同じ部屋がこうなります。

![暗転後のリビング](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_living_dark.png?raw=true =400x)

暗転すると時計が動き出し、**10分以内**に脱出できないとゲームオーバーです。
家の中には「あの子」もいます。

## 構成
ファイルは役割ごとに5つに分けました。HTML で順番に読み込むだけなので、ビルドツールも要りません。

| ファイル | 内容 |
| --- | --- |
| `main.js` | ゲームループ、入力、移動・当たり判定、描画、テキスト、タイマー |
| `sprites.js` | パレットとドット絵 |
| `maps.js` | 部屋のタイルマップ |
| `events.js` | 調べるイベント、ドア、エンディング |
| `audio.js` | 効果音と BGM |

### 160×144 の小さな画面を拡大する
ゲームボーイと同じ **160×144px** の canvas に描いて、CSS で拡大しています。
`image-rendering: pixelated` を付けると、拡大してもドットがぼやけません。

```html
<canvas id="game" width="160" height="144"></canvas>
```

```css
canvas {
  width: 100%;
  height: 100%;
  image-rendering: pixelated;
}
```

### 60fps 固定のゲームループ
`requestAnimationFrame` は画面のリフレッシュレートで呼ばれるので、120Hz のモニターだとゲームが2倍速になってしまいます。
経過時間をためておいて、**1/60秒ごとに1回だけ** `tick()` を進めるようにしました。

```js
let last = performance.now();
let acc = 0;
function loop(now) {
  acc += Math.min(100, now - last);
  last = now;
  while (acc >= 1000 / FPS) {
    tick();             // ゲームの状態を1コマ進める
    acc -= 1000 / FPS;
  }
  render();             // 描画は毎フレーム
  requestAnimationFrame(loop);
}
```

## ドット絵をコードで描く
ドット絵はすべて**文字列の配列**で書いています。1文字が1ピクセルで、`.` は透明です。

```js
santaD: [
  '...rrrw.',
  '..rrrr..',
  '.wwwwww.',
  '.skssks.',
  '.wwwwww.',
  'rrrwwrrr',
  '.rrkkrr.',
  '.kk..kk.',
],
```

`r` が赤、`w` が白、`s` が肌、`k` が黒です。エディタの上でなんとなく形が見えるのが気に入っています。

文字と色の対応は**パレット**として別に持っています。
パレットを「暖かい」と「冷たい」の2つ用意しておいて、暗転したら切り替えるだけで、家じゅうの色が一気に変わります。

```js
const PALETTES = {
  warm: { r: '#b13e53', w: '#f4f4f4', g: '#38b764', /* ... */ },
  cold: { r: '#5a1f2e', w: '#a9b4c6', g: '#1f4a40', /* ... */ },
};
```

描画のたびに1ピクセルずつ塗るのは重いので、**(絵の名前, パレット, 左右反転) ごとに 8×8 の canvas を作ってキャッシュ**しています。

```js
function getSprite(name, paletteName, flip = false) {
  const key = `${name}|${paletteName}|${flip}`;
  if (spriteCache[key]) return spriteCache[key];
  const cv = document.createElement('canvas');
  cv.width = 8;
  cv.height = 8;
  const c = cv.getContext('2d');
  SPRITES[name].forEach((row, y) => {
    [...row].forEach((ch, x) => {
      if (ch === '.') return;
      c.fillStyle = PALETTES[paletteName][ch];
      c.fillRect(flip ? 7 - x : x, y, 1, 1);
    });
  });
  return (spriteCache[key] = cv);
}
```

左向きのサンタは、右向きの絵を反転させて使い回しています。

## マップと当たり判定
部屋も文字列で書いています。こちらは1文字が1タイル（8×8px）です。

```js
living: {
  floor: 'wood',
  rows: [
    'XXXXXXXXXXXXXXXXXXXX',
    'X##W##SF##P##Q#W###X',
    'X..................X',
    'X..............T...X',
    'X..............t...X',
    'X..................X',
    'X.....=======......X',
    'X.....=======......D',
    // ...
  ],
},
```

`#` が壁、`.` が床、`T`/`t` がツリーの上と下、`D` がドア……という具合です。

当たり判定は**歩けるタイルの一覧**を持っておくだけにしました。

```js
const WALKABLE = new Set(['_', '.', ',', '=']); // 雪・木の床・キッチンの床・じゅうたん

function isSolid(x, y) {
  return !WALKABLE.has(tileAt(state.map, x, y));
}
```

移動はマス目単位ですが、1マスを8フレームかけて1pxずつ動かしているので、見た目はなめらかです。

## イベント・フラグ管理
「何を調べたら何が起きるか」は、**部屋 → タイルの文字 → 関数** の表にまとめています。

```js
const EVENTS = {
  living: {
    S: () => (state.twisted
      ? clue('stock', ['くつしたが……4つ。', '4つめには『サンタさん』と書いてある。'])
      : say(['くつしたが3つ。', 'パパ、ママ、それと こども。'])),
    P: () => say(state.twisted
      ? ['家族の写真。', '……全員の顔が、黒くぬりつぶされている。']
      : ['家族の写真。みんな楽しそうに笑っている。']),
    // ...
  },
};
```

同じものを調べても、暗転の前と後で文章が変わります。
暗転前に見たくつしたは3つだったのに、暗転後は4つに増えていて、4つ目には「サンタさん」……というような仕掛けです。

### テキストはコールバックでつなぐ
`say(文章の配列, 読み終わったら呼ぶ関数)` という形にしたので、「文章を読み終わったら暗転して、さらに文章を出す」といった流れを素直に書けます。

```js
say(['ツリーの下にプレゼントを置いた。', 'これで今年の仕事はおしまい。'], () => {
  fadeTo(() => {
    state.twisted = true;      // 真っ暗な間に世界を入れ替える
    Sound.playMusic(true);
    startTimer();
  }, () => say(['……。', '明かりが消えた。', 'カチャリ。']));
});
```

### ずる対策
玄関の番号錠には、家の中の手がかりから分かる3ケタの番号を入れます。
ただ、2回目に遊ぶ人や答えを知っている人は、何も調べずにいきなり番号を入れられてしまいます。

そこで、手がかりを全部調べたかをフラグで持っておき、**調べていないのに正しい番号を入れると**……

```js
if (input === CODE_ANSWER) return allClues() ? trueEnd() : cheat();
```

ドアは開かず、真後ろに「あの子」が現れて「『なんで わかったの？』」と聞いてきます。

## ホラー演出（暗転・ノイズ・音）
### 懐中電灯のような暗闇
暗転後は、サンタの周りだけがぼんやり見えるようにしています。
別の canvas を黒で塗りつぶしてから、`destination-out` で円形のグラデーションを**くり抜いて**、それをゲーム画面に重ねています。

```js
dctx.globalCompositeOperation = 'source-over';
dctx.fillStyle = 'rgba(3, 3, 10, 0.93)';
dctx.fillRect(0, 0, W, H);

dctx.globalCompositeOperation = 'destination-out'; // 描いたところが透明になる
let r = 36 + Math.sin(state.t * 0.08) * 1.5;
if (Math.random() < 0.02) r -= 10;                  // ときどき明かりがちらつく
const g = dctx.createRadialGradient(cx, cy, 4, cx, cy, r);
g.addColorStop(0, 'rgba(0,0,0,1)');
g.addColorStop(1, 'rgba(0,0,0,0)');
dctx.fillStyle = g;
dctx.fillRect(0, 0, W, H);

ctx.drawImage(darkCv, 0, 0);
```

160×144 の小さな canvas で計算してから拡大しているので、グラデーションの境目もドット絵っぽく段々になります。

### 目を離すと近づいてくる子ども
手がかりを全部調べ終えると「どこかで、ガタン、と音がした。」と出て、それ以降、廊下に子どもが現れます。

![廊下の奥の子ども](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_hall_child.png?raw=true =400x)

暗闇の中では、赤い目だけが見えます。近づくと、こんな顔をしています。

![近づいた子ども](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_child_close.png?raw=true =400x)

この子は「**サンタが自分の方を向いていない間だけ**」近づいてきます。
判定には内積を使いました。サンタの向きのベクトルと、サンタから子どもへのベクトルの内積が正なら、子どもの方を向いていることになります。

```js
const vx = c.x - p.x, vy = c.y - p.y;   // サンタ → 子ども
const [fx, fy] = DIRS[p.dir];           // サンタの向き
const watching = fx * vx + fy * vy > 0; // 子どもの方を向いている？
if (!watching) {
  // 1マス近づく
}
```

このゲームは方向キーで「向く」と「進む」が同じ操作なので、そのままだと、隣にいる子どもの方を向こうとして自分から突っ込んでしまいます。
そこで、**子どもがいるマスへは進めず、向きだけ変わる**ようにしました。にらみつけて止めて、そのすきに逃げる、という遊び方になります。

### 化ける文字と時計
暗転後は、メッセージの文字がときどき `▓` や `ヽ` に化けます。

右上の時計は 23:50 から動き、0:00 になると時間切れです。
残り3分で秒針の音が鳴り始め、残り1分になると時計の数字も化けはじめます。

### 壊れたオルゴール
BGM は WebAudio のオシレーターで鳴らしています。曲はどちらもパブリックドメインのクリスマスソングです。

- 暗転前: 明るい「ジングルベル」（鈴の音つき）
- 暗転後: 短調・低音・スローにした「きよしこの夜」

暗転後は、ときどき音が抜けたり、音程やテンポがよろけたりするようにして、壊れたオルゴールっぽくしています。

```js
// 暗転後は短調にする（ミ→ミ♭、ラ→ラ♭、シ→シ♭）
const MINOR = { 4: 3, 9: 8, 11: 10, 16: 15 };

if (!(twisted && Math.random() < 0.15)) {             // 15%で音が抜ける
  const detune = twisted ? Math.random() * 60 - 30 : 0; // 音程が揺れる
  tone(base * Math.pow(2, n / 12), len, 'sine', 0.16, detune, when);
}
next += d * beat * (twisted ? 0.9 + Math.random() * 0.25 : 1); // テンポがよろける
```

`setInterval` で1音ずつ鳴らすとテンポがぶれるので、**少し先までの音を `AudioContext` の時刻で予約しておく**方式にしています。

![BAD END](https://github.com/poe125/zenn_content/blob/main/articles/images/santa_bad_end.png?raw=true =400x)

## GitHub Pagesで公開
公開は GitHub CLI（`gh`）で済ませました。

```bash
# リポジトリを作って push
gh repo create santa-escape --public --source . --remote origin --push

# main ブランチのルートを GitHub Pages で公開
gh api -X POST repos/<ユーザー名>/santa-escape/pages \
  -f "source[branch]=main" -f "source[path]=/"
```

数十秒待つと `https://<ユーザー名>.github.io/santa-escape/` で遊べるようになります。

### ハマったところ: キャッシュ
更新を push したのに、ブラウザで遊ぶと**音楽も制限時間も古いまま**、ということがありました。

GitHub Pages はファイルに `cache-control: max-age=600` を付けて返すので、ブラウザが最大10分、古いファイルを使い続けます。
対策として、読み込むファイルにバージョン番号のクエリを付けて、更新のたびに上げるようにしました。

```html
<script src="audio.js?v=8"></script>
<script src="main.js?v=8"></script>
```

## おわりに
ライブラリも画像ファイルも使わなくても、文字列のドット絵と WebAudio だけで、雰囲気のあるゲームが作れました。
特に「パレットを切り替えるだけで、同じ部屋が別の場所みたいになる」のは、ドット絵ならではで楽しかったです。

ぜひ遊んで、無事に家から出られたか教えてください。

https://poe125.github.io/santa-escape/

メリークリスマス🎄

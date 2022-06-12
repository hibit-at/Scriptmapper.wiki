ここでは、READMEで説明しきれなかった、より発展的な内容を解説します。

# dpos コマンド及び q コマンド

これらのコマンドでは、ブックマーク内で細かいパラメータを設定することができます。

- dpos では、x,y,z 座標と FOV
- q では、x,y,z 座標及びカメラの回転角度と FOV

を指定することができます。
ブックマーク内の記述は長くなりますが、オリジナルコマンドなしで細かい位置調整が可能になります。
特に、q コマンドは[Chromapper-Cameramovement](https://github.com/rynan4818/ChroMapper-CameraMovement) との併用により、エディタ上で見てる画角をそのまま反映することができます。

ex) `dpos_0_0.5_-2_40`...x,y,z 座標がそれぞれ 0,0.5,-2、視野角 40 の画角を返します。角度はアバターの頭部を向くように自動で制御されます。

ex) `q_0_0.5_-2_-10_0_0_40`...7つのパラメータはそれぞれ、x,y,z 座標、カメラの x,y,z 角度（非ラジアン）、視野角を表します。

もちろん、q コマンドを2つつなげて連続的に移動させることも可能です。

# $ によるパラメータ直接調整

dpos や q コマンド程細かくなくても、パラメータを直接調整した場合があると思います。
そのような場合、「$」を挟むことにより個別に調整可能です。
XYZが座標、xyzが角度、Fが視野角に相当します。

ex) `center-2$X0.5` center-2 の画角において、X座標だけ 0.5 に修正したものを返します
ex) 'center-2$x10$F40` center-2 の画角において、x角度を 10 に、視野角を 40 に修正したものを返します

# next コマンドと -> コマンド

通常、画角Aから画角Bに移動させた後止める際には、「A,B」→「stop」のような形でブックマークを置く必要があります。
これは、最初のブックマークを置く時点で次の画角を指定する必要があり、キーフレームのように逐次的に位置を変化させたい場合には少し不便です。
そのような場合には、「A,next」→「B」という形でブックマークを置くことで同様の動きをさせることができます。
カメラワークの構想が決まってない場合でも、とりあえず next を置いておけば何とかなるかもしれません。

ex) `center-2,next` ... center-2 の位置から次のブックマークの start で指定した画角に連続的に移動する

また、似たような機能として「->」コマンドがあります。
これは前のブックマークで指定した位置から連続的に移動させるものです。
つまり、「center-2」→「center-2,diagb2」と「center-2」→「->diagb2」は同じ働きになります。

※内部的には、「->」はレンダリング前に「stop,」に変換されてます。

# Ease コマンド

startの画角からendの画角に行く時、通常は直線的に移動します。

（CameraScriptで言えば、EaseTransitionがFalseになっている状態です）

ScriptMapperでは、この移動に緩急をつけること（イージング）を擬似的に実現することができます。
また、CameraScriptでサポートされているイージング（Ease-in-out）だけでなく、様々なEase-inやEase-outを行うことができます。

ex) `center1,diagb3`...前方1mの位置から斜め後方3mの位置まで直線的に移動します。

ex) `center1,diagb3,OCubic`...前方1mの位置から斜め後方3mの位置まで、イーズアウト（動作の始まりは速く、動作の終わりは緩やか）になります。

## Easeコマンドの種類

Easeコマンドは以下の通りになります。

```
easetypes = ['InSine','OutSine','InOutSine','InCubic','OutCubic','InOutCubic',
             'InQuint','OutQuint','InOutQuint','InCirc','OutCirc','InOutCirc',
             'InElastic','OutElastic','InOutElastic','InQuad','OutQuad','InOutQuad',
             'InQuart','OutQuart','InOutQuart','InExpo','OutExpo','InOutExpo',
             'InBack','OutBack','InOutBack','InBounce','OutBounce','InOutBounce']
```

各関数の働きについては[このページ](https://easings.net/ja)が参考になります。

## 表記の短縮

`In`と`Out`については、それぞれ表記を短縮することができます。

`OCubic`...プログラム上では、`OutCubic`と同様に解釈されます。

`IOBounce`...プログラム上では、`InOutBounce`と同様に解釈されます。

## FAQ

Q, rotateコマンドやvibroコマンドをイージングすることは可能ですか？

A, 現状では不可能です。

# 特殊トランジション

Ver 1.07 以降は Ease コマンドの位置に「rot」「vib」を表記することにより、特殊なトランジションが可能になりました。

## rot

画角 A から画角 B まで回転しながら移動させることができます。

<html>
<body>
<!--StartFragment-->

パラメータ | 説明
-- | --
n | 回転数を指定する。真上から見て正の数は反時計周り、負の数は時計回り。0は無効。1とすると、startからendへ反時計周りに回転移動する。2とすると、startからendへ反時計周りに回転移動した後さらに1回転する(＝endを2回通過する)。
o | 公式版rotateコマンドのoパラメータと同じ。

<!--EndFragment-->

</body>
</html>

ex) `center3,side3,rot1_0`（center3の位置からside3の位置まで反時計周りに回転しながら移動）

## vib

画角 A から画角 B まで振動しながら移動させることができます。（手ブレ表現を想定）
パラメータは振動周期になります。

ex) `diagf3,center2,vib1/2`（diagf3の位置からcenter2の位置まで周期1/2でvibroしながら移動）

# rotate 拡張パラメータ

rotate のパラメータは、追加で指定し、回転の始まりや終わり、半径の変化等を表現することができます。

<html>
<body>
<!--StartFragment--><p dir="auto" style="box-sizing: border-box; margin-top: 0px; margin-bottom: 16px; color: rgb(36, 41, 47); font-family: -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Helvetica, Arial, sans-serif, &quot;Apple Color Emoji&quot;, &quot;Segoe UI Emoji&quot;; font-size: 16px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">コマンド書式:<span> </span><code style="box-sizing: border-box; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, Menlo, Consolas, &quot;Liberation Mono&quot;, monospace; font-size: 13.6px; padding: 0.2em 0.4em; margin: 0px; background-color: var(--color-neutral-muted); border-radius: 6px;">rotate[r1],[h1],[a],[o],[s1],[j],[w],[r2],[h2],[s1]</code></p>

パラメータ | 説明
-- | --
r1 | カメラが回転する半径 (m)
h1 | カメラの高さ (m)
a | カメラが向く方向の、垂直方向の位置 (m)
o | カメラの回転の中心及びカメラが向く方向の、前後方向の位置 (m)
s1 | カメラ自体の傾き
j | プレイヤーの背中側を0度とし、真上から見て反時計回りを正方向として角度を指定する。(非ラジアン)
w | jパラメータで指定した開始角度から何度分だけ回転するか指定する。負の数の場合は真上から見て時計回りになる。
r2 | 半径が回転しながらr1からr2へ変化する
h2 | 高さが回転しながらh1からh2へ変化する
s2 | カメラの傾きが回転しながらs1からs2へ変化する

<!--EndFragment-->
</body>
</html>

# 環境コマンド

FOVや身長設定といった、大元となるパラメーターを設定します。ブックマークに`#`から始まるテキストを入力した場合、それは環境コマンドと認識されます。このブックマーク自体はスクリプトには変換されませんが、以降のスクリプトは変更されたパラメーターの影響を受けます。

## 環境コマンドの種類

環境コマンドの種類は以下になります。

|コマンド名|内容|例|
|---|---|---|
|`fov`|カメラの視野角（FOV）を変更します。|`#fov60`|
|`seed`|乱数シードの値を設定します。|`#seed0`|
|`head`|カメラの頭部追従モードを切り替えます。|`#head`|
|`height`|アバターの頭部の高さを指定します。|`#height1.5`|

## fov

カメラの環境FOVを変更します。パラメーターは角度（非ラジアン）になります。デフォルトでは60になっています。`random`や`center`等の、座標を新しく返すコマンドについては、この環境FOVの値が反映されます。`zoom`や`mirror`等の、**直前の座標を変更するコマンドについては、環境FOVは反映されず、直前のFOVを引き継ぎます**。

## seed

乱数シードの値を設定します。パラメーターは整数になります。デフォルトでは0になっています。`random`コマンドの生成結果が気に入らない場合、ここの値を変えることによって、違う結果を生成することができます。

`random`コマンドは、直前の座標によって結果が変わってしまうため（直前の座標と角度が近すぎる場合、再度乱数を計算する仕様にしています）、`#seed`コマンドが実行された場合、生成結果を常に同一にするために、プログラム内部に保存されている直前の座標を一旦`center-2`にリセットします。直後に`zoom`や`mirror`等の、直前の座標を変更するコマンドが入った場合、意図しない演出結果になるので注意して下さい。原則として、`#seed`コマンドは`random`の直前に置いてください。

## head

カメラの頭部追従モードを切り替えます。デフォルトではFalseになっています。これがTrueになっている間、カメラはHMDの位置を自動的に向くようになります。この時、**コマンドで指定された角度はプリセット・オリジナル共に無効になる**ことにご注意ください。

## height

アバターの頭部の高さを指定します。パラメーターは実数（メートル単位）になります。デフォルトでは1.5になっています。`random`や`center`等の座標を新しく返すコマンドは、この身長設定の影響を受けます。また、頭部追従モードの追従先もこの設定の影響を受けます。

# オブジェクト表示／非表示

更に特殊な環境コマンドとして、カメラに映るオブジェクトの表示／非表示を切り替えることができます。対称は以下になります。

- avatar ... アバター
- ui ... 点数やコンボ数表示等のユーザーインターフェース
- wallFrame ... 壁の枠
- wall ... 壁の中身
- saber ... セイバー
- notes ... ノーツ
- debris ... ノーツを切った後の破片

これらの後に ON,OFF をつけることにより表示／非表示を切り替えます。なお、**環境コマンドで指定した次のブックマーク**から変更が反映されます。

ex) `#avatarOFF` ... 次のブックマーク（非環境コマンド）からアバターが非表示になります。

ex) `#saberON` ... 次のブックマーク（非環境コマンド）からセイバーが表示になります。

一旦非表示にすると効果が持続するため、OFF にした後、ONにしたいタイミングでまた ON のブックマークを入れて戻す、といった使い方になります。

# fillによる関数

`fill`コマンドに含まれるテキストは、`!`がイテレーション（反復回数）、`?`が乱数として解釈されます。これを利用して簡易的な関数を作ることができます。

ex) `fill1,center1+!`...1グリッドの間隔で、`center1`,`center2`,`center3`...というスクリプトが設定されます。

イテレーションは0から始まります。これは`fill`コマンドに限りませんが、パラメーターは分数や少数のみならず一般的な計算式が使えます。内部的には、Pythonのeval関数で評価された結果が返されます。これを利用して、例えば以下のようなトリッキーな実装も可能です。

ex) `fill1,center2*(-1)**!`...1グリッドの間隔で、`center2`,`center-2`,`center2`...というスクリプトが設定されます。

# ほか発展的なFAQ

Q,プリセットコマンドとオリジナルコマンドはどちらが優先しますか。

A,オリジナルコマンドが優先されます。内部的には、前方一致でオリジナルコマンドが一致した時点でオリジナルコマンドを返します。
冬青 Idle Character | Muse受け渡しパッケージ v1
================================================

このパッケージは、冬青の立ち絵を軽量な2D待機アニメーションとして表示するためのものです。
本格的なLive2D Cubismモデルではなく、透過PNGパーツをCSS/JavaScriptで動かす方式です。

まず試すファイル
----------------
- muse_embed.html : 背景透過・操作UIなしの埋め込み向け表示
- index.html      : 強さ/速度/各動作ON/OFF付きの調整用プレビュー
- assets/         : 実行に必要な透過PNGとプレビュー画像
- manifest.json   : キャンバス寸法、切り抜き座標、回転中心など

ローカルでの確認
----------------
1. ZIPを展開します。
2. index.html または muse_embed.html と assets フォルダの相対位置を変えずに置きます。
3. ブラウザで開きます。
   ※iPhone/iPadでは、ZIPを展開してフォルダ構成を保った状態でWeb公開する方法が安定します。
   ※muse_embed.html は透過背景を前提にしています。単独ブラウザ表示では背景が白/黒に見える場合があります。

Museへ持ち込む場合
------------------
Muse側がHTMLファイルまたはWebページの埋め込みに対応している場合:
- muse_embed.html と assets/ フォルダを同じ場所に置き、そのページを読み込ませてください。
- iframe埋め込みが可能なら、公開したページのURLをiframeのsrcに指定します。

例:
<iframe src="公開したmuse_embed.htmlのURL"
        style="width:220px;height:440px;border:0;background:transparent"
        allow="autoplay"></iframe>

注意:
Museのスペース/ホーム画面におけるHTML読み込み方法やiframe許可設定は、Muse側の仕様に依存します。
このパッケージは汎用HTMLとして作成しており、Muse固有APIへの直接接続は含みません。
Muse内にHTML/iframeを配置できるかは、実際の受け入れ機能で確認してください。

動き
----
- 頭部の微細な傾き
- 上半身のごく小さな呼吸
- 髪の揺れ
- チェーンと左右房飾りの揺れ
- 画像は透明PNG、外部CDNやサーバーAPIへの通信なし

ファイル構成
------------
Soyo_Muse_Handoff_Package_v1/
  index.html
  muse_embed.html
  README.txt
  manifest.json
  assets/
    body_underlay.png
    head_fixed.png
    chain.png
    tassel_left.png
    tassel_right.png
    hair.png
    preview_still.png
    preview_idle.gif

軽量化
------
透過PNGの透明余白を切り詰め、元の887x1774キャンバス座標に再配置しています。
制作元のBatch104 ZIPから、実行に必要な素材だけを取り出しています。

制限
----
- Live2D Cubism形式ではありません。
- メッシュ変形、物理演算、口パク、表情切替は未実装です。
- 胴体の呼吸は下地画像全体の微小な縦スケール変化です。
- Muse内での動作は、Muse側のHTML/iframe対応状況を確認する必要があります。

<div align="center">
  <p><strong>PYTHON DEVELOPER / AI-ASSISTED DEVELOPMENT</strong></p>
  <h1>作れることと、使いたくなることは違う。</h1>
  <p><strong>Python × デスクトップGUI × 生成AI・クラウド連携</strong></p>
  <p>使う人が迷わない道具づくりを目指し、仕様検討から実装・実機検証・改善まで取り組んでいます。</p>
  <h2><a href="https://e-ohtsuka.github.io/e-ohtsuka/">▶ 作品紹介サイトを見る — 5作品の画面と技術的な工夫</a></h2>
  <p><sub>製品カタログ形式で各作品を紹介。画像の拡大表示やソースコードへのリンクもあります。</sub></p>
  <p>
    <a href="https://github.com/e-ohtsuka/memocha"><strong>MemoCha</strong></a> ·
    <a href="https://github.com/e-ohtsuka/file-search"><strong>File-Search</strong></a> ·
    <a href="https://github.com/e-ohtsuka/store-holiday-calendar"><strong>休業日カレンダー</strong></a> ·
    <a href="https://github.com/e-ohtsuka/gui-design-studio"><strong>GUI Design Studio</strong></a> ·
    <a href="https://github.com/e-ohtsuka/golden-ratio"><strong>GoldenRatio</strong></a>
  </p>
</div>

---

### 「面倒」を、毎日使えるツールに変える。

Pythonを中心に、**業務の効率化・使いやすいデスクトップGUI・AIとの連携**に取り組んでいます。  
ファイル検索やPDF作成などの実務ツールから、ChatGPTとクラウドを組み合わせた付箋アプリまで。機能を実装するだけでなく、**実際の操作、画面の見やすさ、データの扱い、テスト、説明資料**まで含めて改善を重ねています。

ゲーム開発におけるプログラミングとプログラムチームのリーダー経験を経て、現在はPythonでのツール開発と生成AIを活用した開発手法に取り組んでいます。

---

## 注目作品：MemoCha（メモチャ）

### ChatGPTに話す。メモが残る。PCでも、スマホでも。

**[MemoCha](https://github.com/e-ohtsuka/memocha)** は、Windowsの付箋を **ChatGPTからも操作できる** ようにしたアプリです。普通のデスクトップ付箋として手入力できるだけでなく、MCP連携により、ChatGPTへの依頼から **新規作成・一覧取得・本文確認・更新** を行えます。

さらに、Cloudflareでデータを同期し、**Windowsとスマートフォンの両方でメモを確認・整理**できます。Windows PCの電源が入っていなくても、ChatGPTからクラウド側へ付箋を登録でき、PCでは次回の同期時に受信します。

<p align="center">
  <a href="https://github.com/e-ohtsuka/memocha"><img src="images/memocha_windows.png" width="500" alt="MemoCha Windows版の付箋画面（テストデータ）"></a>
  &nbsp;
  <a href="https://github.com/e-ohtsuka/memocha"><img src="images/memocha_mobile.png" width="205" alt="MemoCha スマホWeb版の画面（テストデータ）"></a>
</p>

<p align="center"><sub>左：Windows版　｜　右：スマホ版（同じUIのオフラインプレビュー）</sub></p>

**このアプリで工夫したこと**

- **AIとの接続**：MCPとGitHub OAuthを使い、ChatGPTから付箋データへアクセスできる仕組みを構築。
- **端末をまたぐ同期**：Cloudflare Workers・D1を利用し、更新の競合検出や削除・復元の同期を考慮。
- **操作性**：Windowsの独立した付箋、3段階ピン留め、スマホPWA、Windows高DPI環境での文字表示を調整。

<p align="center"><img src="images/memocha_連携構成.svg" width="960" alt="ChatGPT → MCP → Cloudflare Worker・D1 と、Windows版・スマホ版の双方向同期の概略図"></p>

**使用技術：** Python / Tkinter / TypeScript / Cloudflare Workers・D1 / GitHub OAuth / MCP / PWA

**[ソースコード・README](https://github.com/e-ohtsuka/memocha)** ｜ **[機能紹介](https://e-ohtsuka.github.io/memocha/)** ｜ **[操作ガイド](https://e-ohtsuka.github.io/memocha/%E6%93%8D%E4%BD%9C%E3%82%AC%E3%82%A4%E3%83%89.html)** ｜ **[検証記録](https://github.com/e-ohtsuka/memocha/blob/main/docs/検証結果.md)**

> **公開状況：Windows版 v0.7.14（ソースコード公開版）**  
> Windows版は単独でも利用できますが、スマホ・ChatGPT連携には利用者自身のCloudflare環境とGitHub OAuthの設定が必要です。別PCでのEXE動作と第三者環境での初期構築は未確認で、EXE・配布用ZIPは公開していません。画面には説明用のサンプルデータを使用しています。

---

## ほかの公開作品

| File-Search — 漢字で探し、連番でコピー | GUI Design Studio — GUIの見た目を設計 |
| :--- | :--- |
| <a href="https://github.com/e-ohtsuka/file-search"><img src="https://raw.githubusercontent.com/e-ohtsuka/file-search/main/docs/%E7%94%BB%E9%9D%A2%E8%A6%8B%E6%9C%AC_Windows%E5%AE%9F%E6%A9%9F.png" width="390" alt="File-Searchの実行画面"></a> | <a href="https://github.com/e-ohtsuka/gui-design-studio"><img src="https://raw.githubusercontent.com/e-ohtsuka/gui-design-studio/main/docs/%E7%94%BB%E9%9D%A2%E8%A6%8B%E6%9C%AC_Windows%E5%AE%9F%E6%A9%9F.png" width="390" alt="GUI Design Studioの実行画面"></a> |
| **[File-Search](https://github.com/e-ohtsuka/file-search)**  <br>入力しにくい氏名の漢字も、思い出せる単語から検索。ファイル名に含まれる文字の一致数で候補を並べ、指定先へのコピー・連番付与を支援します。<br><sub>Python / Tkinter・ttk / ファイル処理</sub> | **[GUI Design Studio](https://github.com/e-ohtsuka/gui-design-studio)**  <br>Tkinter・ttk向けの配色や部品の形状をプレビューしながら調整。設定をJSONとPythonコードに出力し、GUIのデザイン調整を助けます。<br><sub>Python / Tkinter・ttk / テーマ設計</sub> |

| 店舗休業日カレンダー — 印刷用PDFを作成 | GoldenRatio — 比率計算をすばやく |
| :--- | :--- |
| <a href="https://github.com/e-ohtsuka/store-holiday-calendar"><img src="https://raw.githubusercontent.com/e-ohtsuka/store-holiday-calendar/main/docs/%E7%94%BB%E9%9D%A2%E8%A6%8B%E6%9C%AC.png" width="390" alt="店舗休業日カレンダーの編集画面"></a> | <a href="https://github.com/e-ohtsuka/golden-ratio"><img src="https://raw.githubusercontent.com/e-ohtsuka/golden-ratio/main/docs/%E7%94%BB%E9%9D%A2%E8%A6%8B%E6%9C%AC_Windows%E5%AE%9F%E6%A9%9F.png" width="390" alt="GoldenRatioの実行画面"></a> |
| **[店舗休業日カレンダー](https://github.com/e-ohtsuka/store-holiday-calendar)**  <br>休業日をクリックで指定し、印刷用のカレンダーをPDF生成。A4横に6面を配置でき、店舗での掲示・配布作業を効率化します。公開版は架空の店舗情報を使用しています。<br><sub>Python / Tkinter / PyMuPDF / Pillow</sub> | **[GoldenRatio](https://github.com/e-ohtsuka/golden-ratio)**  <br>黄金比など6種類の比率を一覧で計算するデスクトップツール。結果のクリックコピーに対応し、デザイン制作時の数値確認を手早く行えます。<br><sub>Python / Tkinter・ttk / 数値計算</sub> |

---

## 技術・開発スタイル

| 領域 | 使用技術・取り組み |
| :--- | :--- |
| **Python・デスクトップGUI** | Python、Tkinter／ttk、Windowsでの操作性・高DPI表示 |
| **AI・Web・クラウド連携** | MCP、GitHub OAuth、TypeScript、Cloudflare Workers／D1、PWA（MemoCha） |
| **ファイル・帳票・データ処理** | JSON、CSV、ファイル操作、Pillow、PyMuPDF |
| **品質・公開** | `unittest`、Git／GitHub、テストデータ、README・操作説明・画面見本 |
| **生成AIの活用** | 仕様検討、実装支援、テスト・文書化。提案された変更を動作と表示で確認しながら改善 |

### 開発で大切にしていること

**「作れた」で終わらず、「迷わず使える」まで考えること。**  
入力のしやすさ、確認メッセージ、保存・復元、画面の文字の鮮明さなど、毎日の操作で感じる細部を改善しています。それぞれのリポジトリにソースコード・説明資料・検証情報を掲載しています。

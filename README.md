「水深40m・残圧30bar」は生還できるのか？ダイビングの残圧管理を考える | 伊豆でダイビングデビュー！安心の講習でライセンス取得 https://i-mc.co.jp/blog/detail/diving-gas-management/  
　稲取マリンスポーツセンターさんの Blog の記事から思いついて、以下の計算をおこなう Web アプリを作成してみました。  
　よろしければ学習教材としてご利用ください。  
　ライセンスは Apache License 2.0 とします。  

　以下のデータを与えることで水面に浮上可能か、あるいは浮上不可能ならエアが水深何メートルでなくなるのかを計算する。  
* タンク容量
* 現在ゲージ圧
* 現在水深
* 安全停止水深 (0 のときは安全停止スキップ)
* 安全停止時間 (0 のときは安全停止スキップ)
* SAC
* ストレス乗数 ≧ 1
## 計算用 Web アプリ:
https://mitsugu.github.io/ascent-gas-calculator/

## ソースファイル:
https://github.com/mitsugu/ascent-gas-calculator

## ダウンロード方法:
　緑色の "<> Code" ボタンをクリックし、Download ZIP というリンクをクリックする。すると zip ファイルがダウンロードされます。  
　あるいは [ここ](https://github.com/mitsugu/ascent-gas-calculator/archive/refs/heads/main.zip) をクリックまたはタップしてください。  
　その zip ファイルを解凍すると index.html が現れるので、それをダブルクリックするか Web ブラウザにドラッグアンドドロップすればアプリが使用可能になります。  
　index.html に html、css、JavaScript が全て入っているので、ネットワーク環境がなくても使うことができます。  
　Andoroid ではファイルマネージャでファイルをタップすれば index.html がデフォルト Web ブラウザで表示され使うことができます。  
　Safari でも動くはずだけれど iPhone を持っていないので、どうすれば index.html を Safari 開くことができるのかは不明です。

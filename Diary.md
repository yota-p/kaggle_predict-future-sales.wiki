### TODO
- CV方法決める
- 複数モデル試す

### 20201125
[Artgorのutil](https://www.kaggle.com/artgor/artgor-utils): 色々と入っていて使い勝手が良さそう. 

- nb003
  - nb002を整理. 
  - LableEncoderについて, デバッグ実行時にtrainが少ないためunseen labelが発生する可能性あり. 対応できるように機能追加した. 
  - まだ整理できていない箇所があるので追加でメンテして最終盤にする。
  - LB XXX

### 20201124
nb002の整理。
LabelEncoderは未知のlabelがあると、keyErrorを出すのでdebug modeのときはうまい回避策を考える必要がある。
時間がなかったためcommitなし。

### 20201123
リポジトリ作成。最終課題が出てから3週間近く放置して来たが今日から頑張る。
kaggle_ieee-fraud-detectionのときはリポジトリの構成にこだわりすぎて疲れてしまったので、今回はシンプルに行く。
'Fast & Dirty is always better'

ひとまず実験はkaggle notebookで行い、作ったutilや実験結果をGitHubで行ってみる。
実験と成果物には3桁の通番を与え、このコンペ内で一意となるよう管理する。
実験ごとにフォルダを分けておき、再現性を担保する。

例: nb001_baseline_rf.ipynb, sub001.csv, model001_rf.csv, ...

- nb001
  - Baselineの構築を試みる。
  - Courseraでとっかかりとしておすすめされていた, Random Forestを使ってみる。
  - 素のパラメータでNB実行すると過学習していたので, ```rf = RandomForestRegressor(max_depth=15)```にしてtrain/validateが同じくらいになるように調整してcommit。
  - train: 1.531, CV: 4.914, LB: 2.08647. sample_submission.csvより低い..
  - 何かが根本的に間違っているようだが、よくわからない。nb001は捨てる。

- nb002
  - Public kernelからスコアがいいものをFork & commit. 0.93240
  - https://www.kaggle.com/dimonrtm/first-look-on-data
  - ここをベースラインとする！

- コメントを日本語で書くようにしたら見やすくなった。今まで英語のコメントにこだわっていたが、ぱっと見で理解できる方がよい。
- 他人のコードを整理していたらだんだん構造がわかってきた。trainに対し、色々なfeatureを作ってはmergeしていくだけなのでうまく整理できそう。
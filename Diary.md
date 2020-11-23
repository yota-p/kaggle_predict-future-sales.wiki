### 20201123
リポジトリ作成。最終課題が出てから3週間近く放置して来たが今日から頑張る。
kaggle_ieee-fraud-detectionのときはリポジトリの構成にこだわりすぎて疲れてしまったので、今回はシンプルに行く。

ひとまず実験はkaggle notebookで行い、作ったutilや実験結果をGitHubで行ってみる。
実験と成果物には3桁の通番を与え、このコンペ内で一意となるよう管理する。
実験ごとにフォルダを分けておき、再現性を担保する。

例: nb001_baseline_rf.ipynb, sub001.csv, model001_rf.csv, ...

- nb001
  - Baselineの構築を試みる。
  - Courseraでとっかかりとしておすすめされていた, Ranbom Forestを使ってみる。
  - 素のパラメータでDEBUG実行すると過学習していたので、```rf = RandomForestRegressor(max_depth=15)```にしてtrain/validateが同じくらいになるように調整してcommit。

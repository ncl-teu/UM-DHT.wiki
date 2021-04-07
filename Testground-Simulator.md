# 概要
- 分散システムやピアツーピアシステムを大規模にテスト，ベンチマーク，シミュレーションするためのプラットフォーム
- 必要なときだけ，2～10kのインスタンスからスケーリングできるように設計されており，多言語に対応し，ランタイムに依存しないように設計されています．
- IPFSとlibp2pのコードベースへの変更が大規模ネットワーク（および個々のノード）のパフォーマンスと健全性にどのような影響を与えるかを，信頼性と再現性を持ってテストし，測定できるプラットフォームが見つからなかったため，Protocol Labsで開始されました．
# 動作
- ローカルAPIに対してユニットテストを書くかのように，分散テストプランを開発する．
- テストプランは，調整APIを呼び出すが，その目的は，
    - 帯域外の情報（エンドポイントアドレス，ピア ID など）を通信します．
    - シグナルやバリアなどの同期や順序付けのプリミティブを利用して，分散ステートマシンをモデル化します．
    - ネットワーク・トラフィック・シェーピング・ポリシーをプログラム的に適用し，テスト実行中に変更して様々なネットワーク条件をシミュレートすることができます．
# Installについて
- makeとgcc, golang, dockerをインストールしておく必要がある．
- [ここ](https://docs.testground.ai/getting-started)をみて，`make install`　をしたあと，
``go build``と``sudo cp testground /usr/local/bin``　をする．するとtestgroundコマンドが使える．
- libp2pのtestgroundコードをとってくる．
 ``git clone https://github.com/adlrocha/libp2p-test-plans/``
- ~/testground/libp2p-test-plansにて，dhtをimportする．
   ``  testground plan import --from dht/ --name dht ``
- そしてdaemonを起動
    ``testground daemon``
- testgroundのlibp2pを実行．~/testground/libp2p-test-plans/dht/内にて実行
  ``testground run composition -f compositions/template.toml``
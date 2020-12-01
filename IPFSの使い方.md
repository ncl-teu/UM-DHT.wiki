# IPFSの使用
## IPFSのインストール
- [ここ](https://dist.ipfs.io/go-ipfs)に，IPFSのバイナリがあるので，バージョンを選択して，以下のようにインストールする．
例えば以下のとおり．
 ~~~
$ wget https://dist.ipfs.io/go-ipfs/v0.7.0/go-ipfs_v0.7.0_linux-amd64.tar.gz
$ tar xvf go-ipfs_v0.7.0_linux-amd64.tar.gz
$ cd go-ipfs
$ sudo ./install.sh
~~~
- IPFSのコンテンツ共有
    - あらかじめ，ポート4001を開けておくこと
    - Address already in useエラーについて：
        - `netstat -anp |grep [ポート番号]`で，どのプロトコルが使っているかを確認．
        - `sudo lsof -i:ポート番号`にて，どのプロセスがポート番号を使っているか確認．
- IPFSネットワークへの接続
~~~
$ ipfs daemon   #go-ipfsをデーモンとして起動
Initializing daemon...
go-ipfs version: 0.5.0
Repo version: 9
System version: amd64/linux
Golang version: go1.13.10
Swarm listening on /ip4/127.0.0.1/tcp/4001
Swarm listening on /ip4/160.16.52.199/tcp/4001
Swarm listening on /p2p-circuit
Swarm announcing /ip4/127.0.0.1/tcp/4001
Swarm announcing /ip4/160.16.52.199/tcp/4001
API server listening on /ip4/127.0.0.1/tcp/5001
WebUI: http://127.0.0.1:5001/webui
Gateway (readonly) server listening on /ip4/127.0.0.1/tcp/8080
~~~
- 自分が接続しているピアのリスト（隣接ピア情報たち）の確認
~~~

ipfs swarm peers |head
/ip4/104.236.179.241/tcp/4001/ipfs/QmSoLPppuBtQSGwKDZT2M73ULpjvfd3aZ6ha4oFGL1KrGM
/ip4/128.199.219.111/tcp/4001/ipfs/QmSoLSafTMBsPKadTEgaXctDQVcqN88CNLHXMkTNwMKPnu
/ip4/178.62.158.247/tcp/4001/ipfs/QmSoLer265NRgSp2LA3dPaeykiS1J6DifTC88f5uVQKNAd
（中略）
/ip4/98.109.32.211/tcp/4001/ipfs/QmdcDLV5czbEBB1RoYvMxsYUt8KRp5g8GWKsg86cHb2ByD
/ip4/98.114.215.177/tcp/36383/ipfs/QmWABRCqWoYCGyGV2PZ2T3D9upV39yMgkmFCprXVsKvAZr
/ip4/98.217.220.122/tcp/16006/ipfs/QmVdY2H8ZyWKae7X4HoCkmLeGCw6P9ucqSPSAS9KfeohFf
/ip4/99.53.221.81/tcp/4001/ipfs/QmcRw8uibrQmRsbeaCRmFRkxTZG91Jy2WN8kuythaZiopz
~~~
- 他ピアとの接続数の下限および上限はそれぞれ、IPFSの設定ファイル`config`内の`Swarm.ConnMgr`セクションの`LowWater`と`HighWater`で設定
- 自分のリポジトリも共有される．
- 特定ファイルの共有状態の確認：`ipfs dht findproves CID`
~~~

$ ipfs dht findprovs QmT78zSuBmuS4z925WZfrqQ1qHaJ56DQaTfyMUF7F8ff5o
QmP5PY85F8XjH5gF67qXLCmU3BxyAW7NdFJ122Vpk8zu7s
QmNybVkF2E6j1spYuMDxxpLEUeARB3Fya1w1PLwbLsUBKi
QmNkPXCDWZ21tzLhtRqSA2pyAs3CdHkU2txT2JP3f7UrD3
（中略）
QmQSsV89WQDv4mQWGUeosYRddDSmGjhpLXPWmJcmGUegKJ
QmQ9N2TJCjdX69Z6eRyxkjichXsxHk6zTubHumpSkxPBwR
~~~
- コンテンツ取得：`ipfs cat CID`
    - これだけで，世界中のピアが持つCIDのうち，同一のものがあれば，自身と近いピアから取得するようになっている．
- 未登録コンテンツでの動作
    - ipfs dht findprovs ??CIDの結果，自分のIDが表示されるだけ．
    `https://ipfs-gateway.decentralized-web.jp/ipfs/??CID`にアクセスすると，ブラウザでコンテンツが表示される．（パブリックゲートウェイに問い合わせている）
    - 次に，再度，`ipfs dhf findprovs CID`をすると，自分＋パブリックゲートウェイピアの２つが表示される．
    - つまり，問い合わせた時点でパブリックゲートウェイにも登録される．

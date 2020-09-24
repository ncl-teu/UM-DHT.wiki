# IPFSについて
- Identities
    - 分散した Node を識別するために、NodeID を発行
    - multihash(self-decribing hash format)
    - 自己記述型の利点としては、Hash 関数が違う Node 同士でも通信ができる
- Network
    - ここは，libp2pが担当．
    - Libp2pの内容：
![https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2Fa0fe40f9-22c6-5714-4193-913eb654d95b.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=5bb004a998955f5dc8bcb673fea6a951](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2Fa0fe40f9-22c6-5714-4193-913eb654d95b.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=5bb004a998955f5dc8bcb673fea6a951)
        - Transport Layer
            - 他ピアとの接続確立（TCP/UDP/uTP/WebSocket/WebRTC)
        - Encryption Layer
            - Connection上の暗号化＋署名
        - Stream Multiplex Layer
            - Connection上に複数Stream確立
            - SPDY, HTTP, yamux, mplex
            - Connetion上でStreamを多重化（Strem Muxer)
            - プロトコルの多重化（合意なくプロトコル選択可能）
            - 
        - Application Layer
            - DHT，BitSwap
![https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2F9f3f0a45-fa10-ef6e-d046-5be6aec6d9a1.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=764ac002ccd99a15f4a3dd35b8e77177](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2F9f3f0a45-fa10-ef6e-d046-5be6aec6d9a1.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=764ac002ccd99a15f4a3dd35b8e77177)

        - Swarm
            - Transport, Connection Streamを含んで，Dial, Listenのコーディネータ．
            - Multi-Transport: 複数Transportを管理する．よって，相手が使えるTransportプロトコルを選んで接続．
            - Multi-Connectoin: 一つのConnectionを使い回す．
            - Dial Synchronization: Outbaoundが大きくならない工夫
                - DialSync: 接続要求(Dial)が複数来ても，逐次に処理する．
                - BackOff: 接続できないピアは，backoffリストに追加→一定時間後にリトライ．
![https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2F3a4cf6e3-e0ff-a7af-90e0-bfdbd7211fbd.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=3efd15748389f52424af5474068e14f5](https://qiita-user-contents.imgix.net/https%3A%2F%2Fqiita-image-store.s3.amazonaws.com%2F0%2F20198%2F3a4cf6e3-e0ff-a7af-90e0-bfdbd7211fbd.png?ixlib=rb-1.2.2&auto=format&gif-q=60&q=75&s=3efd15748389f52424af5474068e14f5)

            - MulriStream: 複数ストリームでの通信
                - 多分，いったんdialにて繋がってしまえば，複数streamでやりとりできますよ，ということ．
            - Swarmのまとめ：
                - Transport Layer
                    - Protocol 選択は、Swarm が Connection が確立時に multiaddr を見ながら判断する
                - Encryption Layer
                    - Protocol 選択は、利用側に依存
                        - ダイレクトに使っている場合は、選択は必要ない
                        - conn-security-multistream を使った場合、Transport Connection 確立時、multistream Negotiation で選択
                - Stream Multiplex Layer
                    - Protocol 選択は、利用側に依存
                        - ダイレクトに使っている場合は、選択は必要ない
                        - smux-multistream の場合は、Transport Connection 確立時、multistream Negotiation で選択
                - Application Layer
                    - Protocol 選択は、利用側に依存
                        - multistream を利用した場合、Stream 生成時、multistream Negotiation で選択
            - 各層毎に Protocol を Multiple にしておき、そこから Peer 同士で合意を取りながら Protocol を決めていく、という方向性を持っていることが分かる。
                - 
- Routing
    - Kademlia: 一千万ノードで20ホップくらい．
    - S/Kademlia: セキュアなKademlia．
    - Coral　SDHT: データをstoreするかわりに，データブロックを保持するピアのアドレスをstoreする．また，region，sizeに応じたclusterを生成する．そして，region内での通信により帯域を圧迫しない．
    - 
- Exchange
- Discovery
- Objects
- Files
- Naming


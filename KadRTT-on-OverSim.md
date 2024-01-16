1. **OverSimのインストール**
    - [インストーラー一式](https://drive.google.com/drive/u/1/folders/11AoX3N0H3GE0N1W2_97l63ngBhKWfjMx)から3つすべてダウンロードしてください．
    1. OmNetをインストール＋path設定(bin)  
    `. setenv`  
    `./configure`  
    `make`
    2. inetインストール＋path設定(inet/src)  
    `make makefiles`  
    `make`  
    3. Oversimインストール  
    `make makefiles`  
    `make`  
2. **OverSim上での開発ソースコードのビルド**
    - mingwcmdから，omnetpp-4.2.2ディレクトリにてmakeにてソースコード全部をコンパイル
    - cd して，omnetのディレクトリにいってoversim.shを叩く． ↓が，oversim.shの中身（自分で作成してください）．   
        `cd ../OverSim`  
        `cd simulations`  
        `../src/OverSim`  
    - OverSim起動後，「KadRTT_KBR」を選択して，実行．ExpressModeでやると割と早く終わります．（↓のomnetpp.iniにてバックボーンルータが10，アクセスルータが50，ピア数が1000にしてて，かなり重たいかも）
    - しばらくすると完了のポップアップがでてくる．そして，`OverSim/simulations/results/KadRTT_KBR.sca`ファイルを見ると，色々な統計情報が出力されている．
    - ちなみに実行前の設定ファイルは`OverSim/simulations/default.ini`が初期の設定（overlay, application, dht等）
    実行時に設定するパラメータは`OverSim/simulations/omnetpp.ini`となります．**default.iniの設定を，実行時にomnetpp.iniの内容で上書きして実行する**ことになっています．特に，**KadRTT_KBRの「rtt_threshold」の値を0にするとデフォルトのKademliaの挙動となり，1以上にするとKadRTT**が動きます．アプリはKBRTestApp（Key-based Routingのテストアプリ）でのLookupテストを実行するようになっています（default.iniにて設定）．
    > これは，RPCにてランダムなkeyのlookupを行うというもので，lookup開始～応答受信までのホップ数と遅延が出力されます．
    - ここで，ピア数，アクセスルータ数などを変動させて，rtt_thresholdが0とそうでない場合とで，ホップ数やルックアップ時間を評価するとよいです．現状は，rtt_thresholdは1以上だと挙動は同じです．
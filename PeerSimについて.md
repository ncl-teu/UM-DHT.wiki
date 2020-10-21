# PeerSimについて
- [ここ](http://peersim.sourceforge.net/)からダウンロードできる．Javaで実装されている．

# 各種参考
- http://peersim.sourceforge.net/#docs

# コンパイル（ビルド）について：
- 要は，djep-1.0.0.jar;jep-2.3.0.jar;peersim-1.0.5.jar;peersim-doclet.jarをclasspathに突っ込んでコンパイルすればよい．
- antのbuild.xmlが入っているようなので，antでビルドができます．でもその前に，[ant](https://ant.apache.org/)を入れる必要があります．
 > antのインストール：zipダウンロード→解凍→環境変数にANT_HOME=(antのフォルダの場所（例: c:\~\ant or /usr/bin/ant/のような感じ）→環境変数のPATHに，`%ANT_HOME%\bin` or `$ANT_HOME/bin` を追加
- そしたら，antコマンドができるようになっている．
- PeerSimのプロジェクトの場所(=~/peersim)に移動して，`ant` or `ant build`でコンパイル


# 実行について
- 例: windows 
`java -cp djep-1.0.0.jar;jep-2.3.0.jar;peersim-1.0.5.jar;peersim-doclet.jar peersim.Simulator example/config-example1.txt`
- 例: Linux
`java -cp djep-1.0.0.jar:jep-2.3.0.jar;peersim-1.0.5.jar;peersim-doclet.jar peersim.Simulator example/config-example1.txt`

# fdgw2 -- One floppy NetBSD system Version 2
　NetBSDを1枚のフロッピーディスク(1.44MB)で動かすプロジェクト"fdgw"のバージョン2です。このドキュメントは更新が早いですが、あまり安定していないのでcurrent版と受け取ってください。stable版は僕のホームページに載せるつもりですが、まだ書けていないのでありません。<br>
　オリジナルのfdgwについては以下のサイトが参考になるでしょう。<br>
fdgw -- http://www.fml.org/software/fdgw/
## 開発環境
NetBSD-6.1.5 i386上で行いました。
## イメージの作成について
### 動作環境
　NetBSD-6.1.5 i386です。ほとんどの場合ユーザが用意したNetBSDのソース一式を見ます。しかしファイルシステムを作るときにvnconfigなどで/dev/vnd0を使う都合上、特定の環境に依存してしまっています。fdgw2もNetBSD同様あらゆるUnix環境でコンパイル可能であるべきですが、まだ実現していません。中途半端にbuild.shの生成物を使っているのは、「いずれやる」という意思表示です。
### 下準備
　fdgw2はNetBSD-6.1.5のソースを使ってイメージを作成します。始めに、NetBSDのソースから配布物を作るときのように、/usr以下にobjディレクトリとtoolsディレクトリを作ります。そしてNetBSD-6.1.5のソースディレクトリ/usr/srcにて<br>
`$ build.sh -U -u -O ../obj -T ../tools tools`<br>
`$ build.sh -U -u -O ../obj -T ../tools release`<br>
`$ build.sh -U -u -O ../obj -T ../tools sets`<br>
……と実行して下さい(setsは余計かも？)。<br>
　なお、/usr直下に自由にファイルやディレクトリを置けない環境の場合は、任意のディレクトリの下にNetBSD-6.1.5のソース一式(src)と、build.shの-Oと-Tオプションに渡すディレクトリ(obj, tools)を置いてください。fdgw2は標準で/usr/srcと/usr/obj, /usr/toolsを見るようにしているため、下記のように、makeする際にBSDSRCDIRといったマクロに任意のディレクトリのパスを定義し直して下さい。<br>
srcとobjとtoolsを/usr/local/直下に置いたときの例 )<br>
`$ make BSDSRCDIR=/usr/local/src OBJ_DIR=/usr/local/obj \`
`TOOLS_DIR=/usr/local/tools build`
### fdgw2イメージの作成
　ソースは"Download ZIP"からダウンロードするか、git cloneしてください。ダウンロード後、fdgw2ディレクトリへ移動し、makeコマンドを下記のように実行します。make imageだけルート権限が必要なことに注意して下さい。<br>
`$ git clone https://github.com/user340/fdgw2.git`<br>
`$ cd fdgw2`<br>
`$ make build`<br>
`# make image`<br>
　問題がなければimage.i386ディレクトリにstandard.img.gzというgzipファイルが出来上がります。gunzipし、.imgファイルをUSBへ書き込みます。書き込む先はdmesgやdiskutil listを使って確認して下さい(現在の仕様ではUSBメモリに1.6GB以上の空きが必要です。これはUSBからブートするようにした際、build.sh live-imageの挙動をそのまま流用したためです。そのうちなんとかします)。<br>
`$ cd image.i386`<br>
`# gunzip standard.img.gz`<br>
`# dd if=standard.img of=/dev/sd0a bs=1440k`<br>

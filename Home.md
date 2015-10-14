# fdgw2 -- One floppy NetBSD system Version 2 β
　NetBSDを1枚のフロッピーディスク(1.44MB)で動かすプロジェクト"fdgw"のバージョン2(β版)です。本家の場合は、起動するとルータやファイアウォールとして働くようになっていますが、fdgw2はfdgwの機能すべてを備えている訳ではありません。現在(2015/10/09)はソースをNetBSD-6.1.5に変えてもmakeできるようになっただけです。<br>
　元のfdgwについては以下のリンクが参考になります。<br>
fdgw -- http://www.fml.org/software/fdgw/
## 開発環境
NetBSD-6.1.5 i386
## イメージの作成について
### 環境
　NetBSD-6.1.5 i386で確認済みです。なるべくbuild.shで作ったものを使うようにしていますが、完全にクロスコンパイルできるようにはなっていません。
### 準備
　fdgw2はNetBSD-6.1.5のソースを使ってイメージを作成します。始めに、NetBSDのソースから配布物を作るときのように、/usr以下にobjディレクトリとtoolsディレクトリを作ります。そしてNetBSD-6.1.5のソースディレクトリ/usr/srcにて<br>
`$ build.sh -U -u -O ../obj -T ../tools tools`<br>
`$ build.sh -U -u -O ../obj -T ../tools release`<br>
`$ build.sh -U -u -O ../obj -T ../tools sets`<br>
……と実行して下さい。なお、/usr直下に自由にファイルやディレクトリを置けない環境の場合は、任意のディレクトリの下にNetBSD-6.1.5のソース一式(src)と、build.shの-Oと-Tオプションに渡すディレクトリ(obj, tools)を置いてください。fdgw2は標準で/usr/srcと/usr/obj, /usr/toolsを見るようにしているため、makeする際にBSDSRCDIRといったマクロに任意のディレクトリのパスを定義し直して下さい。<br>
srcとobjとtoolsを/usr/local/直下に置いたときの例 )<br>
`$ make BSDSRCDIR=/usr/local/src OBJ_DIR=/usr/local/obj \`
`TOOLS_DIR=/usr/local/tools build`
### fdgw2のコンパイル
　fdgw2のディレクトリにて、<br>
`$ make build`<br>
を実行して下さい。ソフトウェアやカーネルをコンパイルします。次にルート権限で<br>
`# make image`<br>
を実行すると、gzipされた.imgファイルがfdgw2/image.i386/に出来上がります。gunzipしたイメージをUSBへ焼き、USBからブートするとfdgw2が立ち上がります。<br>
`# gunzip standard.img.gz`
`# dd if=standard.img of=hoge bs=1440k`
### コンパイルしたイメージを仮想環境で動かしたい
　VirtualBoxを使う場合、<br>
`$ VBoxManage convertfromraw standard.img standard.vdi --format VDI`<br>
と実行し、vdiファイルを作成して下さい。
## 課題
1. クロスコンパイルできるようにする。
2. NetBSD-7.0への対応。
3. Makefileなどのファイルを綺麗にする。
4. そもそも1.44MB以内に収まっていないのでなんとかする。
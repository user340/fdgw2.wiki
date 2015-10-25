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
## fdgw2のしくみ
### 下準備 -- 必要なディレクトリにリンクを張る
　src/Makefileにて、_DIR1と_DIR2に必要なディレクトリを書きます。作業ディレクトリ(obj.${ARCH}.${MODEL})にて、_DIR1と_DIR2に書かれたすべてのディレクトリに対してリンクが張られます。<br>
> # make buildの出力より<br>
> bin/sh ./src/utils/prepare_workdir.sh i386.standard`<br>
> (cd obj.i386.standard;make MODEL=standard  KERNEL_CONF=FDGW  BIOSBOOT=bootxx_ffsv1  OPSYS=NetBSD  SH=/bin/sh     GNU_DIR=gnu  PDS_DIR=pds  PKG_DIR=pkg  STATUS_DIR=pkg  UTILS_DIR=utils  TOOL_DIR=/vol/usr/tools build )`<br>
> <br>
> 0. prepations ...<br>
> <br>
> for DIR in etc bin/cat bin/chmod ...(略)... sys/dist/pf sys/compat/linux; do  test -d `pwd`/NetBSD/$DIR || mkdir -p `pwd`/NetBSD/$DIR;  lndir /vol/usr/src/$DIR `pwd`/NetBSD/$DIR;  done
　_DIR1に書かれたディレクトリへ移り、make cleandirを実行します。<br>
> make buildの出力より<br>
> for DIR in etc bin/cat bin/chmod ...(略)... usr.sbin/pf ; do (cd `pwd`/NetBSD/$DIR; echo cleaning in $DIR; make cleandir) done<br>
　confとmodelにリンクを張り、model/standard/ramdiskbin.confをsedとシェルスクリプトで編集します。<br>
> # make buildの出力より
> rm -f dot.profile mtree.conf conf model<br>
> ln ../conf/dot.profile .<br>
> ln ../conf/mtree.conf  .<br>
> ln -s ../conf/ conf<br>
> ln -s ../model/ model<br>
> rm -f ramdiskbin.conf<br>
> sed "s/__ARCH__/i386/g" model/standard/ramdiskbin.conf | sh utils/fix_ramdiskbin.conf.sh > ramdiskbin.conf.new<br>
> mv ramdiskbin.conf.new ramdiskbin.conf<br>
> rm -f list<br>
> ln -s model/standard/list list<br>
> rm -f rc.conf<br>
> ln -s model/standard/rc.conf rc.conf<br>
> if [ -x model/standard/pre_configure ]; then  model/standard/pre_configure ; fi<br>
### build stage 1. プログラムのコンパイルとcrunchgen
　ここからようやくプログラムのコンパイルに移ります。model/standard/ramdiskbin.confを読み、各プログラムのソースコードをコンパイルします。このとき、サイズをできる限り小さくするためにcrunchgenを使って各ソフトウェアをramdiskbinという1つのファイルにまとめます。<br>
> # make buildの出力より<br>
> build stage 1. make ramdiskbin for standard model<br>
> <br>
> /vol/usr/tools/bin/nbmake -f Makefile.ramdisk MOUNT_POINT=/vol/fdgw/obj.i386.standard/mnt  TOP=`pwd`/NetBSD/distrib/i386/liveimage  _SYS_DIR=/vol/usr/src/sys  _CONF_DIR=conf/ BSDSRCDIR=`pwd`/NetBSD  CURDIR=/vol/fdgw/obj.i386.standard _ETC_DIR=conf/etc  MODEL=standard ARCH=i386  INO_BYTES=40960  RAMDISK_S=ramdisk-small.fs  BIOSBOOT=bootxx_ffsv1  TOOL_DIR=/vol/usr/tools  OBJ_DIR=/vol/usr/obj build<br>
> /vol/usr/tools/bin/nbcrunchgen -D /vol/fdgw/obj.i386.standard/NetBSD/distrib/i386/liveimage/../../.. -L /vol/usr/src/lib ramdiskbin.conf<br>
>  [reading ramdiskbin.conf]<br>
>  [filling in parms for cat]<br>
>  [filling in parms for chmod]<br>
> ...(略)...<br>
>  [generating ramdiskbin.cache]<br>
>  [generating ramdiskbin.c]<br>
>  [generating ramdiskbin.mk]<br>
>  []<br>
> Run "make -f ramdiskbin.mk objs exe" to build crunched binary.<br>
> ...(各プログラムをコンパイルする)...<br>
> # compile  obj.i386.standard/ramdiskbin.o<br>
> ...(crunchgenで生成されたramdiskbin.cをコンパイルする)...<br>
> link  obj.i386.standard/ramdiskbin<br>
> gcc -static  -o ramdiskbin  ramdiskbin.o cat.cro chmod.cro ...(略)... pfctl.cro  libhack.o -lutil -lcurses -ltermcap -lcrypt -ll -lm -lkvm -lprop -lipsec -ledit -lpcap -levent -Wl,-rpath-link,/lib -L=/lib<br>
> ...(1つにまとめる)...<br>
これでobj.${ARCH}.${MODEL}(ここではobj.i386.standard)にramdiskbinという実行可能ファイルができました。
### build stage 2. カーネルのコンパイル
　カーネルの設定ファイルであるconf/kernel.i386/FDGWを見て、NetBSDカーネルのコンパイルを行います。特筆すべきことはありません。<br>
> # make buildの出力より<br>
> build stage 2. make netbsd kernel for standard model<br>
> <br>
> /vol/usr/tools/bin/nbmake -f Makefile.kernel MOUNT_POINT=/vol/fdgw/obj.i386.standard/mnt  TOP=`pwd`/NetBSD/distrib/i386/liveimage  _SYS_DIR=/vol/usr/src/sys  _CONF_DIR=conf/  BSDSRCDIR=`pwd`/NetBSD  CURDIR=/vol/fdgw/obj.i386.standard _ETC_DIR=conf/etc  MODEL=standard ARCH=i386  INO_BYTES=40960  RAMDISK_S=ramdisk-small.fs  BIOSBOOT=bootxx_ffsv1  TOOL_DIR=/vol/usr/tools  OBJ_DIR=/vol/usr/obj build<br>
> cp -p conf/kernel.i386/FDGW /vol/fdgw/obj.i386.standard/compile/FDGW/CONFIG<br>
> (cd /vol/fdgw/obj.i386.standard/compile/FDGW;  /vol/usr/tools/bin/nbconfig -s /vol/usr/src/sys ; make clean; make depend; make  )<br>
> ...(カーネルのコンパイル)...<br>
> #      link  FDGW/netbsd<br>
> ld -Map netbsd.map --cref -T /vol/usr/src/sys/arch/i386/conf/kern.ldscript -Ttext c0100000 -e start -X -o netbsd ${SYSTEM_OBJ} ${EXTRA_OBJ} vers.o<br>
> NetBSD 6.1.5 (FDGW) #0: Sat Oct 24 19:03:38 JST 2015<br>
>    text    data     bss     dec     hex filename<br>
> 1924716 4255728  234408 6414852  61e204 netbsd<br>
> <br>
> <br>
> build stage for standard model done.<br>
これでmake buildが終了しました。

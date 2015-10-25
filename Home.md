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
## make buildの詳細 
### 下準備. 必要なディレクトリにリンクを張る
　src/Makefileにて、\_DIR1と\_DIR2に必要なディレクトリを書きます。作業ディレクトリ(obj.${ARCH}.${MODEL})にて、\_DIR1と\_DIR2に書かれたすべてのディレクトリに対してリンクが張られます。<br><br><br>
・make buildの出力より<br>
bin/sh ./src/utils/prepare_workdir.sh i386.standard<br>
(cd obj.i386.standard;make MODEL=standard  KERNEL_CONF=FDGW  BIOSBOOT=bootxx_ffsv1  OPSYS=NetBSD  SH=/bin/sh     GNU_DIR=gnu  PDS_DIR=pds  PKG_DIR=pkg  STATUS_DIR=pkg  UTILS_DIR=utils  TOOL_DIR=/vol/usr/tools build )<br>
<br>
0. prepations ...<br>
<br>
for DIR in etc bin/cat bin/chmod ...(略)... sys/dist/pf sys/compat/linux; do  test -d \`pwd\`/NetBSD/$DIR || mkdir -p \`pwd\`/NetBSD/$DIR;  lndir /vol/usr/src/$DIR \`pwd\`/NetBSD/$DIR;  done<br><br>
　\_DIR1に書かれたディレクトリへ移り、make cleandirを実行します。<br><br><br>
・make buildの出力より<br>
for DIR in etc bin/cat bin/chmod ...(略)... usr.sbin/pf ; do (cd \`pwd\`/NetBSD/$DIR; echo cleaning in $DIR; make cleandir) done<br><br><br>
　confとmodelにリンクを張り、model/standard/ramdiskbin.confをsedとシェルスクリプトで編集します。<br><br><br>
・make buildの出力より<br>
rm -f dot.profile mtree.conf conf model<br>
ln ../conf/dot.profile .<br>
ln ../conf/mtree.conf  .<br>
ln -s ../conf/ conf<br>
ln -s ../model/ model<br>
rm -f ramdiskbin.conf<br>
sed "s/\_\_ARCH\_\_/i386/g" model/standard/ramdiskbin.conf | sh utils/fix_ramdiskbin.conf.sh > ramdiskbin.conf.new<br>
mv ramdiskbin.conf.new ramdiskbin.conf<br>
rm -f list<br>
ln -s model/standard/list list<br>
rm -f rc.conf<br>
ln -s model/standard/rc.conf rc.conf<br>
if [ -x model/standard/pre_configure ]; then  model/standard/pre_configure ; fi<br><br><br>
### build stage 1. プログラムのコンパイルとcrunchgen
　ここからようやくプログラムのコンパイルに移ります。model/standard/ramdiskbin.confを読み、各プログラムのソースコードをコンパイルします。このとき、サイズをできる限り小さくするためにcrunchgenを使って各ソフトウェアをramdiskbinという1つのファイルにまとめます。<br><br><br>
・make buildの出力より<br>
build stage 1. make ramdiskbin for standard model<br>
<br>
/vol/usr/tools/bin/nbmake -f Makefile.ramdisk MOUNT_POINT=/vol/fdgw/obj.i386.standard/mnt  TOP=\`pwd\`/NetBSD/distrib/i386/liveimage  _SYS_DIR=/vol/usr/src/sys  _CONF_DIR=conf/ BSDSRCDIR=\`pwd\`/NetBSD  CURDIR=/vol/fdgw/obj.i386.standard _ETC_DIR=conf/etc  MODEL=standard ARCH=i386  INO_BYTES=40960  RAMDISK_S=ramdisk-small.fs  BIOSBOOT=bootxx_ffsv1  TOOL_DIR=/vol/usr/tools  OBJ_DIR=/vol/usr/obj build<br>
/vol/usr/tools/bin/nbcrunchgen -D /vol/fdgw/obj.i386.standard/NetBSD/distrib/i386/liveimage/../../.. -L /vol/usr/src/lib ramdiskbin.conf<br>
[reading ramdiskbin.conf]<br>
[filling in parms for cat]<br>
[filling in parms for chmod]<br>
...(略)...<br>
[generating ramdiskbin.cache]<br>
[generating ramdiskbin.c]<br>
[generating ramdiskbin.mk]<br>
[]<br>
Run "make -f ramdiskbin.mk objs exe" to build crunched binary.<br>
...(各プログラムをコンパイルする)...<br>
\# compile  obj.i386.standard/ramdiskbin.o<br>
...(crunchgenで生成されたramdiskbin.cをコンパイルする)...<br>
link  obj.i386.standard/ramdiskbin<br>
gcc -static  -o ramdiskbin  ramdiskbin.o cat.cro chmod.cro ...(略)... pfctl.cro  libhack.o -lutil -lcurses -ltermcap -lcrypt -ll -lm -lkvm -lprop -lipsec -ledit -lpcap -levent -Wl,-rpath-link,/lib -L=/lib<br>
...(1つにまとめる)...<br><br><br>
これでobj.${ARCH}.${MODEL}(ここではobj.i386.standard)にramdiskbinという実行可能ファイルができました。<br>
### build stage 2. カーネルのコンパイル
　カーネルの設定ファイルであるconf/kernel.i386/FDGWを見て、NetBSDカーネルのコンパイルを行います。特筆すべきことはありません。<br><br><br>
・make buildの出力より<br>
build stage 2. make netbsd kernel for standard model<br>
<br>
/vol/usr/tools/bin/nbmake -f Makefile.kernel MOUNT_POINT=/vol/fdgw/obj.i386.standard/mnt  TOP=\`pwd\`/NetBSD/distrib/i386/liveimage  _SYS_DIR=/vol/usr/src/sys  _CONF_DIR=conf/  BSDSRCDIR=\`pwd\`/NetBSD  CURDIR=/vol/fdgw/obj.i386.standard _ETC_DIR=conf/etc  MODEL=standard ARCH=i386  INO_BYTES=40960  RAMDISK_S=ramdisk-small.fs  BIOSBOOT=bootxx_ffsv1  TOOL_DIR=/vol/usr/tools  OBJ_DIR=/vol/usr/obj build<br>
cp -p conf/kernel.i386/FDGW /vol/fdgw/obj.i386.standard/compile/FDGW/CONFIG<br>
(cd /vol/fdgw/obj.i386.standard/compile/FDGW;  /vol/usr/tools/bin/nbconfig -s /vol/usr/src/sys ; make clean; make depend; make  )<br>
...(カーネルのコンパイル)...<br>
link  FDGW/netbsd<br>
ld -Map netbsd.map --cref -T /vol/usr/src/sys/arch/i386/conf/kern.ldscript -Ttext c0100000 -e start -X -o netbsd ${SYSTEM_OBJ} ${EXTRA_OBJ} vers.o<br>
NetBSD 6.1.5 (FDGW) #0: Sat Oct 24 19:03:38 JST 2015<br>
    text    data     bss     dec     hex filename<br>
1924716 4255728  234408 6414852  61e204 netbsd<br>
<br>
<br>
build stage for standard model done.<br>
<br>
これでmake buildが終了しました。
## make imageの詳細 
### image 1. ルートファイルシステムの作成
　/dev/vnd0aにファイルシステムを作り、マウントします。これにより、ルートファイルシステムの作成を行います。<br><br><br>
・make imageの出力より
dd if=/dev/zero of=ramdisk-small.fs.tmp count=8192<br>
8192+0 records in<br>
8192+0 records out<br>
4194304 bytes transferred in 0.040 secs (104857600 bytes/sec)<br>
vnconfig -v -c /dev/vnd0d ramdisk-small.fs.tmp  512/512/1/16<br>
/dev/vnd0d: 4194304 bytes on ramdisk-small.fs.tmp using geometry 512/512/1/16<br>
disklabel /dev/vnd0d >tmplabel<br>
disklabel: boot block size 0<br>
disklabel: super block size 0<br>
*** Error code 102 (ignored)<br>
/vol/usr/tools/bin/nbdisklabel-i386 -r -R /dev/vnd0d tmplabel<br>
newfs -B le -m 0 -o space -i 1800 /dev/rvnd0a<br>
/dev/rvnd0a: 4.0MB (8192 sectors) block size 4096, fragment size 512<br>
using 4 cylinder groups of 1.00MB, 256 blks, 544 inodes.<br>
super-block backups (for fsck_ffs -b #) at:<br>
32, 2080, 4128, 6176,<br>
test -d /vol/fdgw/obj.i386.standard/mnt || mkdir -p /vol/fdgw/obj.i386.standard/mnt<br>
mount /dev/vnd0a /vol/fdgw/obj.i386.standard/mnt<br><br><br>
mtreeコマンドを実行し、ディレクトリツリーを作ります。<br><br><br>
/vol/usr/tools/bin/nbmtree -def /vol/fdgw/obj.i386.standard/mtree.conf -p /vol/fdgw/obj.i386.standard/mnt/ -U<br>
missing: ./bin (created)<br>
...(略)...<br>
missing: ./var/run (created)<br>
missing: ./var/log (created)<br><br><br>
runlist.shを実行し、listファイルに書かれてあるようにramdiskbinにリンクを張ります。こうすることにより、ramdiskbinを直接実行せずに済むようになります。<br><br><br>
TOPDIR=/vol/fdgw/obj.i386.standard/NetBSD/distrib/i386/liveimage CURDIR=/vol/fdgw/obj.i386.standard OBJDIR=/vol/fdgw/obj.i386.standard  TARGDIR=/vol/fdgw/obj.i386.standard/mnt sh /vol/fdgw/obj.i386.standard/runlist.sh /vol/fdgw/obj.i386.standard/list<br>
COPY    ${OBJDIR}/ramdiskbin            ramdiskbin<br>
LINK    ramdiskbin                      bin/cat<br>
LINK    ramdiskbin                      bin/chio<br>
...(略)...<br>
SPECIAL cp       ${BSDSRCDIR}/etc/rc.d/pf ${MOUNT_POINT}/etc/rc.d<br>
SPECIAL cp -pr   ${MOUNT_POINT}/etc ${CURDIR}/work<br><br><br>
マウントを解除し、ルートファイルシステムが完成しました。<br><br><br>
umount /vol/fdgw/obj.i386.standard/mnt<br>
vnconfig -u /dev/vnd0d<br>
mv -f ramdisk-small.fs.tmp ramdisk-small.fs<br>
### image 2. NetBSDカーネルにルートファイルシステムを埋め込む
　mdsetimageコマンドでカーネルにimage 1で作ったルートファイルシステムを埋め込み、圧縮します。<br><br><br>
cp /vol/fdgw/obj.i386.standard/compile/FDGW/netbsd netbsd.tmp<br>
/vol/usr/tools/bin/i486--netbsdelf-mdsetimage -v netbsd.tmp ramdisk-small.fs<br>
got symbols from netbsd.tmp<br>
mapped netbsd.tmp<br>
copying image ramdisk-small.fs into netbsd.tmp<br>
done copying image<br>
exiting<br>
nm netbsd.tmp > netbsd.symbols<br>
strip netbsd.tmp<br>
gzip -9 netbsd.tmp<br>
mv netbsd.tmp.gz netbsd.gz<br>
rm -f netbsd<br>
ln netbsd.gz netbsd<br>
### image 3. Live-Imageを作る
　image 2で作ったカーネルを動かすためのイメージを作ります。イメージのツリー構造をobj.${ARCH}.${MODEL}/work以下に作ります。このツリー構造にはカーネルだけでなく設定ファイルやbootも含まれます。<br><br><br>
cp -f /vol/usr/obj/destdir.i386/usr/mdec/boot /vol/fdgw/obj.i386.standard/work<br>
cp -f netbsd.gz /vol/fdgw/obj.i386.standard/work<br>
cp -pr conf/etc/[a-z]* /vol/fdgw/obj.i386.standard/work/etc<br>
cp -pr conf/etc/defaults/rc.conf /vol/fdgw/obj.i386.standard/work/etc<br>
merge up rc.conf<br>
merging cocnfig(s) from /vol/fdgw/obj.i386.standard/work/etc/<br>
/vol/usr/tools/bin/nbsed "s/@@BOOTDISK@@/sd0/" < /vol/usr/src/distrib/common/bootimage/fstab.in > work.fstab<br>
cp work.fstab /vol/fdgw/obj.i386.standard/work/etc/fstab<br><br><br>
　イメージを作る核心の部分です。obj.${ARCH}.${MODEL}/workを見てファイルシステムを作ります。<br><br><br>
/vol/usr/tools/bin/nbmakefs -M 1475346432 -m 1475346432 -B 1234 -t ffs -N work/etc -o bsize=16384,fsize=2048,density=8192 boot.fs work<br><br><br>
　あとはプライマリブートストラップの設定やマスタブートレコードの書き込みなどが続きます。fdgw2イメージの作成過程については以上となります。

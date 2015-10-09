# 【注意！】まだβ版です
　動かしてみたい場合、下記のリンクからstandard.vdiをダウンロードし、VirtualBox上で動かして下さい。VirtualBox上でのみ動作確認がとれています(== VirtualBox上でしか確認していないです)。<br>
https://drive.google.com/drive/u/1/folders/0BxGO1uVDdWrpUEpSbUh1d1lRaDA
# fdgw2 -- One floppy NetBSD system Version 2
　NetBSDを1枚のフロッピーディスク(1.44MB)で動かすプロジェクト"fdgw"のバージョン2です。本家の場合は、起動するとルータやファイアウォールとして働くようになっていますが、fdgw2はfdgwの機能すべてを備えている訳ではありません。現在(2015/10/09)はソースをNetBSD-6.1.5に変えてもmakeできるようになっただけです。<br>
　元のfdgwについては以下のリンクが参考になります。<br>
fdgw -- http://www.fml.org/software/fdgw/<br>
## 開発環境
NetBSD-6.1.5 i386
## イメージの作成について
### 環境
　NetBSD-6.1.5 i386で確認済みです。なるべくbuild.shで作ったものを使うようにしていますが、まだクロスコンパイルできるようにはなっていません。<br>
### 準備
　fdgw2はNetBSD-6.1.5のソースを使ってイメージを作成します。/usr以下にobjディレクトリとtoolsディレクトリを作り、NetBSD-6.1.5のソースディレクトリにて<br>
`$ build.sh -U -u -O ../obj -T ../tools tools`<br>
`$ build.sh -U -u -O ../obj -T ../tools release`<br>
`$ build.sh -U -u -O ../obj -T ../tools sets`<br>
……と実行して下さい。<br>
### fdgw2のコンパイル
　fdgw2のディレクトリにて、<br>
`$ make build`<br>
を実行して下さい。ソフトウェアやカーネルをコンパイルします。次にルート権限で<br>
`# make image`<br>
を実行すると、.imgファイルが出来上がります。USBへイメージを焼き、USBからブートするとfdgw2が立ち上がります。<br>
`# dd if=standard.img of=hoge bs=1440k`<br>
## 課題
1. クロスコンパイルできるようにする。
2. NetBSD-7.0への対応。
3. Makefileなどを綺麗にする。
4. そもそも1.44MB以内に収まっていない。
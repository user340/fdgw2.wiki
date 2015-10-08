# 【注意！】まだβ版です
作業環境のために、パスがおかしい箇所がありますが、気にしないで下さい。<br>
動かしてみたい場合、下記のリンクからstandard.vdiをダウンロードし、VirtualBox上で動かして下さい。<br>
現在、VirtualBox上でのみ動作確認がとれています。<br>
https://drive.google.com/drive/u/1/folders/0BxGO1uVDdWrpUEpSbUh1d1lRaDA
# fdgw2 -- One floppy NetBSD system
NetBSDを1枚のフロッピーディスク(1.44MB)で動かすプロジェクト"fdgw"のバージョン2です。<br>
fdgw -- http://www.fml.org/software/fdgw/<br>
## イメージの作成について
NetBSD-6.1.5のソースを使って作成します。<br>
あらかじめ、build.shを用いて<br>
`build.sh -U -u -O ../obj -T ../tools tools`<br>
`build.sh -U -u -O ../obj -T ../tools release`<br>
`build.sh -U -u -O ../obj -T ../tools sets`<br>
を実行して下さい。-Oと-Tに渡すパスはお好みでどうぞ(標準だと/usrの下)。<br>
## 課題
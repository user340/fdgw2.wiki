# fdgw2 -- One Floppy NetBSD Project
NetBSD i386を1.44MB以内のLive-Imageにするプロジェクト。
## ソースからビルドする方法
### NetBSD-7.0ソースセットの入手とtoolsの作成
NetBSD-7.0のソースセットをダウンロードし、/usr/srcへ展開する。/でtarballを展開すればいい。  
その後、build.shでtoolsを作る。  
`# cd /`  
`# ftp ftp://ftp.jp.netbsd.org/pub/NetBSD/NetBSD-7.0/source/sets/`  
`...`  
`ftp> mget *.tgz`  
`ftp> bye`  
`# ls | grep -E 'tgz$' | xargs tar zxf`  
`# mkdir /usr/tools /usr/obj`  
`# cd /usr/src`  
`# sh build.sh -U -u -O ../obj -T ../tools -m i386 -a i386 tools`  
###fdgw2ソースコードの入手
`$ git clone https://github.com/user340/fdgw2`
###ビルド
`$ make build`  
`$ sudo make image`
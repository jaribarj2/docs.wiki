yum install gcc zlib zlib-devel
wget http://qdbm.sourceforge.net/qdbm-1.8.77.tar.gz
tar zxvf qdbm-1.8.77.tar.gz
cd qdbm-1.8.77
./configure --enable-zlib
make
make install

wget http://fallabs.com/hyperestraier/hyperestraier-1.4.13.tar.gzcd hyperestraier-1.4.13.tar.gz
tar zxvf hyperestraier-1.4.13.tar.gz
cd hyperestraier-1.4.13
./configure
make
make check
make install

ここまでいくと
以下のファイル群が出来るからこれをどうするのかは開発に聞く感じ
/usr/local/libexec/est****.cgi
/usr/local/share/hyperestraier/estseek.*
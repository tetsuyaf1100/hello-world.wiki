```
yum install -y \
  curl \
  git \
  make \
  gcc \
  ncurses-devel

cd /usr/local/src
git clone https://github.com/vim/vim.git
cd vim

./configure \
  --disable-selinux \
  --enable-cscope \
  --enable-fontset \
  --enable-gpm \
  --enable-multibyte \
  --enable-rubyinterp \
  --enable-xim
make
make install

```
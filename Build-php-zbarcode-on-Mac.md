##Dependencies

1. Zbar

2. ImageMagick

The most effective way to install them on Mac is using [brew](http://brew.sh) which is stunning.

    $ brew install zbar
    $ brew install imagemagick

##Build

    $ phpize
    $ ./configure
    $ make test
    $ make install

Please check that whether your zbarcode.so is loaded using :

    $ php -m|grep zbarcode

##Problems may occur

If it can't find the imagemagick header, please use

    $ ./configure --without-zbarcode-imagick
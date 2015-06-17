##Dependencies

1. Zbar

2. ImageMagick

`
    $ apt-get install libmagickwand-dev libmagickcore-dev libzbar-dev
`

##Build

    $ phpize
    $ ./configure
    $ make test
    $ make install

Do not forget to add the module to your php.ini

Please check that whether your zbarcode.so is loaded using :

    $ php -m|grep zbarcode

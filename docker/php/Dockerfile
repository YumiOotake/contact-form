# これベースにしてコンテナ作る
FROM php:8.1-fpm

#php.iniを、コンテナのPHP設定としてコピーする
COPY php.ini /usr/local/etc/php/

# 必要なソフトやライブラリをまとめてインストールする(LaravelからMySQLに接続,zip拡張を有効に)
RUN apt update \
  && apt install -y default-mysql-client zlib1g-dev libzip-dev unzip \
  && docker-php-ext-install pdo_mysql zip

#Composerをインストールするよ ララベルには必須
RUN curl -sS https://getcomposer.org/installer | php \
  && mv composer.phar /usr/local/bin/composer \
  && composer self-update

#コンテナの中で作業するデフォルトの場所
WORKDIR /var/www
### GCP のアカウント取得
割愛

### GCP プロジェクトの作成
GCP に WordPress 用のプロジェクトを作成する

### DB の setup

### Composer のインストール

php -v

brew install homebrew/php/composer

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"

php -r "if (hash_file('SHA384', 'composer-setup.php') === '669656bab3166a7aff8a7506b8cb2d1c292f042046c5a994c43155c0be6190fa0355160742ab2e1c88d40d5be660b410') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

php composer-setup.php

php -r "unlink('composer-setup.php');"

gcloud auth login

gcloud config set project YOUR_PROJECT_NAME

gsutil defacl ch -u AllUsers:R gs://YOUR_PROJECT_NAME.appspot.com

git clone https://github.com/GoogleCloudPlatform/php-docs-samples.git
cd php-docs-samples/appengine/wordpress/

composer install

php bin/composer install

mv composer.phar /usr/local/bin/composer

composer install
php wordpress-helper.php setup

cd PROJECT_DIR/

vim app.yaml 
vim wordpress/wp-config.php
vendor/bin/wp server --path=wordpress

### northeast に変更
vim wordpress/wp-config.php 

### Deploy
gcloud app deploy --promote --stop-previous-version app.yaml cron.yaml




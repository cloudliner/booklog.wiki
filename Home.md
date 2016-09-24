初期設定手順

    git clone git@github.com:cloudliner/booklog.git
    cd ~/booklog

    bundle install

    createdb booklog_development
    createdb booklog_test

DB変更後に必要

    bin/rake db:migrate

ローカルでの動作確認

    bin/rails server -b 0.0.0.0

Heroku URL
* https://pure-tor-50932.herokuapp.com/

Travis CI URL
* https://travis-ci.org/cloudliner/booklog
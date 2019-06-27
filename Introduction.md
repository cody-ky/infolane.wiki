## 導入時の注意
`$ bundle install`

### Linux環境においては以下のエラーが出ることがある
(自分の環境：Ubuntu18.04)

**↓Error Message**
`An error occurred while installing mysql2 (0.5.2), and Bundler cannot continue.~`

* **`$gem list`を実行**

　`mysql2 (0.5.2)`が存在するか確認

* **無ければ`sudo gem install mysql2 `**
　
* **`$ sudo apt-get install libmysqld-dev`を実行**


これだけでは動かなかった

オプションが必要

`bundle config --local build.mysql2 "--with-ldflags=-L/usr/local/opt/openssl/lib"`

以上のようにBundlerがGemをBuildする際には、オプションが渡せる

最後にもう一度

`$sudo bundle install`
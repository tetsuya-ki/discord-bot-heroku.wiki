## 概要

- repl.itとuptime robotを使用し、無料で24時間(ダウンタイムはあるらしい...1日数分くらい)動かす方法について解説

## 使用するもの

- [repl.it](https://repl.it/)
  - サーバーを動かすところ(Herokuと違ってクレジットカードは不要)
  - ただし、無料版だと他人からもソースが見られてしまうので`.env`の取り扱いには注意
- [uptime robot](https://uptimerobot.com/)
  - サーバーが休止しないようにアクセスするbot

## 前提

- gitについて簡単に理解していること
- discord Botアカウントを作成し、アクセストークンを取得していること
- 前述のBotアカウントが自分の管理するDiscordのギルドに招待されていること
- repl.itとGitHub連携でソースをもってくること

## 手順(簡単)

### repl.itのFork機能でやる

下記リンクを開き、右の方にある「Fork」というボタンを押す。  
<https://replit.com/@tetsuyaki/discord-bot-heroku#readme.md>

My replsにコピーされる

### poetryを使えるようにする

`pip install poetry`

### 起動準備 以降はおなじ（.envの作成から）

[次の手順に移動](#起動準備起動)
＊.replitファイルの修正は不要

## 手順(自分でやる)

### repl.itで新しいreplを作成する

![new repl](https://gyazo.com/5a33166f70dfb8b1e2a7fe04fcc49bcc.png)

### shellタブにし、`git clone`でブランチを指定してクローンする

`git clone -b for-replit https://github.com/tetsuya-ki/discord-bot-heroku`


#### keep_alive.pyを作成(上記ブランチで対応済のため、不要)
- uptime robotからアクセスされるサーバーをflaskで作成
```python:keep_alive.py
# file name is keep_alive.py
from flask import Flask
from threading import Thread
app = Flask('')
@app.route('/')
def main():
    return "Your bot is alive!"
def run():
    app.run(host="0.0.0.0", port=8080)
def keep_alive():
    server = Thread(target=run)
    server.start()
```

#＃## assitantbot.pyを修正(前項で作成したflaskを起動する)(上記ブランチで対応済のため、不要)

```python:assitantbot.py
# 先頭に下記を追加
import keep_alive

# 「# AssitantBotのインスタンス化および起動処理。」というコメントの周辺、 bot〜と書かれている直前に以下の行を挿入
     # start a server
     keep_alive.keep_alive()
     bot = AssistantBot(
     # ...
```

#### botやflaskの依存関係解消(上記ブランチで対応済のため、不要)

- 依存関係については`poetry`で対応(他だと思うように動かなかったため)


### ディレクトリ階層が違う点について対処など

```shell
 ~/test-dbh$ rm main.py 
 ~/test-dbh$ cd discord-bot-heroku/
 ~/test-dbh/discord-bot-heroku$ mv * ../
 ~/test-dbh/discord-bot-heroku$ mv .* ../
 ~/test-dbh/discord-bot-heroku$ cd ..
 ~/test-dbh$ rmdir discord-bot-heroku/
```

![prepare](https://i.gyazo.com/3d288178edcd6834a6b44411f612f337.png)

### 起動準備

#### start.shの実行権限を与える

- ConsuleかShellで下記コマンドを実行する  
`chmod 755 start.sh`

### 起動

2. [.envファイル](https://docs.repl.it/repls/secret-keys)にDiscordのBotトークンを記載(必ず、直下(.replitファイルがあるのと同じところ)に配置すること！)  
＊深い階層に置いたら普通に公開されててびっくりしました...(secret modeで念の為怪しいファイルが公開されてないか確認したほうがいいと思います)

![Add file](https://i.gyazo.com/7ae6cc1018ec1c4f696b8650095420ed.png)
![file name is .env](https://i.gyazo.com/c1dc4b5324f0da993ef80665acabcb1e.png)

- 中身は、`cogs/modules/files/.env.sample`からコピーして持ってくる  少なくとも、DISCORD_TOKENは変更すること！（あなたのトークンに！）
![.env.sample](https://i.gyazo.com/648484d99a9735dc5df53a39d072a48d.png)

3. Runボタンをクリックし、Botを起動する
![repl.it](https://i.gyazo.com/4c9c96341c32403f13d57522e4ad2680.png)  
- 右上がflaskで作ったサーバ（このURLで1時間?おきにアクセスしないとサーバーが止まる。後でuptime robotで**5分おきにアクセス**する）
- 右下がbotのログ

4. 注意！ **無料版ではPublicに公開**されています！
- トークンなどは公開されないように、`.replit`と同じ階層の`.env`として保管してください
- 参考：こちらで動いてるbotが見られます  
https://repl.it/@tetsuyaki/discord-bot-heroku

### uptime robotでアクセス

1. [uptime robot](https://uptimerobot.com/)にアクセスし、アカウントを作成
2. `+Add New Monitor`をクリックし、`Monitor Type`を`HTTP(S)`にする（色々設定が出てくる）
3. 以下のように設定し、アラートが欲しい場合は、チェックの上、`Create Monitor`をクリックし、監視を作成
```text
Friendly Name*: すきな名前
URL (or IP)*: repl.itをRunした時に立ち上がったブラウザのURL (さっきの画像の場合：「https://discord-bot-heroku.tetsuyaki.repl.co」)
Monitoring Interval*: every 5 minutes
```

## 参考にしたもの(参照した順)
- Discord Pythonボットを２４時間起動します。
  - https://qiita.com/Mamiyanonoka/items/69c967cd3af9bb057a88
- Hosting discord.py bots on repl.it
  - https://repl.it/talk/learn/Hosting-discordpy-bots-with-replit/11008
- Pythonとrepl.itを使って無料でDiscord Botを運用してみた ~💩をつけまくってみる~
  - https://qiita.com/eureyuri/items/c5f041773c93a54b9f92
- 【Discord.js】repl.itとuptimerobotで24時間起動Discord Botの作り方！
  - https://disbot.info/bot-make/repl-djs-1/
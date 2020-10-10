# 前提
1. gitコマンドが使えること

# 作業手順

1. `git clone`する  
`git clone https://github.com/tetsuya-ki/discord-bot-heroku.git`  
＊ https://github.com/tetsuya-ki/discord-bot-heroku の右上の **[Fork](https://docs.github.com/ja/free-pro-team@latest/github/getting-started-with-github/fork-a-repo)ボタン** を押下し、Forkされたリポジトリをいじった方が今後自分の実装とか加えたい人にはオススメ

2. モジュールをインストール  
＊discord-bot-herokuディレクトリにいる状態で以下のコマンドを実行  
mac: `pip3 install -r requirements.txt`  
windows: `py -3 pip install -r requirements.txt`  

3. `.env`ファイルを作成  
./cogs/modules/filesにある、`.env.sample`をコピーし、`.env`ファイルを作成  
下記で太字にした部分を予め取得しておいた、トークンに書き換える  
DISCORD_TOKEN = '**discord_bot_token**'  

4. ボットを起動する  
mac: `python3 assitantbot.py`  
windows: `py -3 assitantbot.py`
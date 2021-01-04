# 前提
1. gitについて簡単に理解していること
1. discord Botアカウントを作成し、[アクセストークンを取得](https://github.com/tetsuya-ki/discord-bot-heroku/wiki/Bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E6%8B%9B%E5%BE%85%EF%BC%88%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%ABBot%E3%81%AE%E8%BF%BD%E5%8A%A0%EF%BC%89#bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90)していること
1. 前述のBotアカウントが[自分の管理するDiscordのギルドに招待](https://github.com/tetsuya-ki/discord-bot-heroku/wiki/Bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E6%8B%9B%E5%BE%85%EF%BC%88%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%ABBot%E3%81%AE%E8%BF%BD%E5%8A%A0%EF%BC%89#bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%8B%9B%E5%BE%85)されていること

# 作業手順

1. `git clone`する  
`git clone https://github.com/tetsuya-ki/discord-bot-heroku.git`  
＊ https://github.com/tetsuya-ki/discord-bot-heroku の右上の **[Fork](https://docs.github.com/ja/free-pro-team@latest/github/getting-started-with-github/fork-a-repo)ボタン** を押下し、Forkされたリポジトリをいじった方が今後自分の実装とか加えたい人にはオススメ

2. モジュールをインストール  
＊discord-bot-herokuディレクトリにいる状態で、以下のコマンドを実行  
mac: `pip3 install -r requirements.txt`  
windows: `py -3 pip install -r requirements.txt`  

3. `.env`ファイルを作成  
./cogs/modules/filesにある、`.env.sample`をコピーし、`.env`ファイルを作成  
下記で太字にした部分を予め取得しておいた、トークンに書き換える  
DISCORD_TOKEN = '**discord_bot_token**'  
＊[環境変数の説明](https://github.com/tetsuya-ki/discord-bot-heroku#%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0%E3%81%AE%E8%AA%AC%E6%98%8E)を参考に書き換えること

4. Botを起動する  
mac: `python3 assitantbot.py`  
windows: `py -3 assitantbot.py`
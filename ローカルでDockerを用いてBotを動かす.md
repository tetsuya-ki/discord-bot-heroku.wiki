# 前提
1. Dockerがインストールされていること
2. Docker Hubからをpullできること
3. discordのbotを作成し、トークンを取得しておくこと → [手順](https://github.com/tetsuya-ki/discord-bot-heroku/wiki/Bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E6%8B%9B%E5%BE%85%EF%BC%88%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%ABBot%E3%81%AE%E8%BF%BD%E5%8A%A0%EF%BC%89#%E5%89%8D%E6%8F%90)

# 作業手順
1. Docker imageをDocker Hubからpullする  
取得先： https://hub.docker.com/r/tk2812/discord-bot-heroku  
下記コマンドで取得可能  
`docker pull tk2812/discord-bot-heroku`

2. `.env-docker`ファイルを作成  
./cogs/modules/filesにある、`.env-docker.sample`をコピーし、`.env-docker`ファイルを作成(Botを起動する際に、環境変数として渡す)  
DISCORD_TOKEN=**discord_bot_token**  
→ 前準備で取得したBotのトークンに書き換える（トークンは厳重に扱うこと！）  
AUDIT_LOG_SEND_CHANNEL=**99999999.99999999;99999999.99999999**  
→ BOTを動かす対象のギルドのID、管理ログを書き込みたいチャンネルのIDを「.」区切りで入力する(Botを動かしたいサーバーが複数ある場合、「;」で更に区切る)。

3. Botを起動する  
`docker run --env-file ./cogs/modules/files/.env-docker docker.io/tk2812/discord-bot-heroku:latest`  
＊普通に環境変数を渡すスタイルでも実行可能

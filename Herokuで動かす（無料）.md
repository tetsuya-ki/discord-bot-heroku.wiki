# 前提

1. gitについて簡単に理解していること
2. discord Botアカウントを作成し、[アクセストークンを取得](/tetsuya-ki/discord-bot-heroku/wiki/Bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E6%8B%9B%E5%BE%85%EF%BC%88%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%ABBot%E3%81%AE%E8%BF%BD%E5%8A%A0%EF%BC%89#bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90)していること
3. 前述のBotアカウントが[自分の管理するDiscordのギルドに招待](/tetsuya-ki/discord-bot-heroku/wiki/Bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E4%BD%9C%E6%88%90%E3%83%BB%E6%8B%9B%E5%BE%85%EF%BC%88%E3%82%B5%E3%83%BC%E3%83%90%E3%83%BC%E3%81%ABBot%E3%81%AE%E8%BF%BD%E5%8A%A0%EF%BC%89#bot%E3%82%A2%E3%82%AB%E3%82%A6%E3%83%B3%E3%83%88%E3%81%AE%E6%8B%9B%E5%BE%85)されていること
4. 24時間稼働させる場合は、クレジットカードが必要（課金はされないようです。クレジットカードを登録しないと月に550時間(ほぼ23日)しか動きません。。。）
5. [Herokuを利用して無料でアプリを開発](https://jp.heroku.com/free)にありますが、2022/10/28で無料でアプリを動かすことはできなくなります。

# herokuについて

https://jp.heroku.com/free
> クレジットカード番号を入力して Heroku アカウントを認証すると、**無料の dyno 時間が 1000 時間**となります（認証を行っていない場合、無料の dyno 時間は 550 時間分となります）

**2022/10/28に無料で動かすことができなくなります。**

# 作業手順

1. Herokuでアカウントを作成する  
https://signup.heroku.com/

2. Herokuでアプリを作成する  
https://dashboard.heroku.com/new-app

3. 作成したアプリにアクセス  
https://dashboard.heroku.com/apps/

4. [.env.sample](/tetsuya-ki/discord-bot-heroku/blob/master/cogs/modules/files/.env.sample)にある環境変数をConfig Varsに追加  
(Settingsタブで「Config Vars」をクリックすると追加可能)  
＊かならず、DISCORD_TOKENのところは、予め取得しておいたトークンに書き換えてください！  
それぞれの環境変数の意味については[Readme.mdを参照](/tetsuya-ki/discord-bot-heroku#%E7%92%B0%E5%A2%83%E5%A4%89%E6%95%B0%E3%81%AE%E8%AA%AC%E6%98%8E)してください

5. Account SettingsでGitHubと連携する  
https://dashboard.heroku.com/account/applications

6. アプリのDeployタブで設定する

- Deployment method: GitHub
- App connected to GitHubでリポジトリを選択
- その後、Manual deployでHerokuにDeployする  
(初期設定ではAutomatic deploysがONになっているので、Master(またはMain)にPushされるたびに自動で更新される)

7. アプリのリソースタブでDynosをONにする
- 右にある鉛筆マークをクリック（鉛筆マークを押さないと編集できる状態にならない）
- 白色(OFF)になっているスライドバーをクリックするとON(青色)になる
- 最後に、Confirmをクリック（ここでようやくDynosがONになる）

# 参考資料

[Qiita:Discord Bot 最速チュートリアル【Python&Heroku&GitHub】](https://qiita.com/1ntegrale9/items/aa4b373e8895273875a8)  
[Qiita: Pythonで実用Discord Bot(discordpy解説) #Botを24時間365日稼働させる](https://qiita.com/1ntegrale9/items/9d570ef8175cf178468f#bot%E3%82%9224%E6%99%82%E9%96%93365%E6%97%A5%E7%A8%BC%E5%83%8D%E3%81%95%E3%81%9B%E3%82%8B)
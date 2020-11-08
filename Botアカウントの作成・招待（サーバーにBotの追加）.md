# 前提
- discordのアカウントを持っていること
- Botを招待するサーバーの**管理者**であること

# 作業手順

## Botアカウントの作成

1. [Web版のdiscord](https://discord.com/)にログインし、[applications](https://discord.com/developers/applications)を開く
2. **NewApplication**ボタンを押し、BOTの名前を決めてCreateする
3. **Bot**タブへ移動し、**Add Bot**ボタンを押下し、Botユーザーを作成
4. **Bot**タブのTOKENの項にある、**Copy**ボタンを押下し、トークンを取得する（.envにこれを貼り付ける！/流出させないように気をつけてください！！）
5. **Bot**タブのPrivileged Gateway Intentsの項にある、**SERVER MEMBERS INTENT**をONにする！(これをしないと、メンバーの状況が取得できません。[FAQ](https://discordpy.readthedocs.io/ja/latest/intents.html#where-d-my-members-go))...2020/10/20あたりにDiscord API側に変更があったらしいです
6. Save Changesを押下

## BOTアカウントの招待

0. 作成から実施している前提で説明
1. **OAuth2**タブへ移動し、**scopes**下にある**bot**チェックボックスを選択(次項で説明する、**BOT PERMISSIONS**のチェックボックスが表示される)
2. **BOT PERMISSIONS**で以下をチェックし、URLを作成する（permissions=のところを、ivの数字に置き換えれば問題なし）
    1. **GENERAL PERMISSIONS**
    `View Audit Log`, `Manage Roles`, `Manage Channels`, `View Channels`
    2. **TEXT PERMISSIONS**
    `Manage Messages`, `Embed Links`, `Attach Files`, `Read Message History`, `Use External Emojis`, `Add Reactions`
    3. **VOICE PERMISSIONS**
    `Move Members`
    4. URLのpermissions=の数字が「285598928」であること
3. 生成されたURLをコピーしてブラウザに貼り付け、Botを招待したいサーバーを選択した後、**認証**ボタンを押下しサーバーに追加できる

# 参考
https://discordpy.readthedocs.io/ja/latest/discord.html

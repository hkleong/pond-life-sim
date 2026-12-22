# 摸鱼塘 chillkoi

偷闲养鱼：安静养鱼的单机小游戏，只用虚拟币，不能提现、兑换或转移。

标题字形基于 Ma Shan Zheng（SIL Open Font License 1.1）。

网址：https://chillkoi.web.app 。推到 main 就会自动发布（见 `.github/workflows/deploy.yml`）。

登录是可选的，用来把存档放到云端，规则在 `firestore.rules`，只有本人能读写自己的那一份。存档由玩家的浏览器写，玩家自己改得动，所以没有服务器核对之前，不要在它上面做排行榜或真人对战。`cloud.js` 是打包好的登录和云存档代码。

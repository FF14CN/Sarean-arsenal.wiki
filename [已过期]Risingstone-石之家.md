# 支持范围
本项目石之家组件当前已封装以下石之家功能：
- [X] 扫码登录
- [X] 绑定角色
- [X] 发表评论
- [X] 点赞
- [X] 签到
- [X] 获取用户信息
- [X] 检查房屋状态
- [X] 获取签到奖励

特殊活动与页面支持：
- [X] [已过期] ~~2023石之家迎新活动[盖章、领奖] [活动页面](https://ff14risingstones.web.sdo.com/project/ffstoneonline/pc/index.html#/index)~~

# 使用教程

**release 2.1.1 石之家已经并入叨鱼 config中已经移除相关参数 以下教程仅供鉴赏，无需填入。**

阅读本教程前，已默认您有基本的Python编程能力和基本的信息检索能力。
使用本组件前，请在`config.ini`的`[RisingStones]`章节配置好信息。

```ini
rs_cookies =   
;扫码登录后将自动填入，手动填入石之家cookie也可
rs_cookies_expires =    
;同上
rs_character = pipirapira   
;角色名，必填，否则无法完成ID绑定
rs_area = 猫小胖     
;大区名，必填
```



## 扫码登录&绑定角色
```python
from Utility.risingStones import rs_login
rs_cookies = rs_login.login()
```
石之家的Cookies将以`str`格式赋值给`rs_cookies`，此cookies已经关联至您的配置角色。

## 发表评论
```python
from Utility.risingStones import comment as rs_comment
commentraw = '<p><span class="at-emo">[emo29]</span>&nbsp;</p>'
rs_comment.rs_comment("9365", commentraw, "0", "0", "",cookies)
```

## 点赞
```python
from Utility.risingStones import like as rs_like
rs_like.rs_like(9365, 2, cookies)
```

## 签到
```python
from Utility.risingStones import signIn as rs_signin
rs_signin.rs_signin(cookies))
```

## 获取用户信息
```python
from Utility.risingStones import getUUIDUserInfo as rs_userinfo
rs_userinfo.get_rs_userinfo(cookies,uuid)
# or
from Utility.risingStones import getUserInfo as rs_userinfo
rs_userinfo.get_rs_userinfo(cookies)
```

## 检查房屋状态
```python
from Utility.risingStones import houseStatusChecker as hsc
hsc.house_status_checker(user_info)
```

## 获取签到奖励
```python
from Utility.risingStones import getSignReward as getSignReward
getSignReward.getReward(cookies)
```

## [已过期] ~~2023石之家迎新活动[盖章、领奖]~~
```python
from Utility.risingStones import risingStonesLaunchActivity as rsla
rsla.run()
```
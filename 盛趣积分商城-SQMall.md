# 盛趣积分商城 SQMall
本项目[盛趣积分商城](https://qu.sdo.com/personal-center?merchantId=1#pointsindex-1)组件当前已封装以下功能:
- [x] 登录积分商城
- [x] 积分商城签到
- [x] 积分商城余额查询

## 重要说明
**本项目基于手机叨鱼运行，可能在使用过程中会涉及一些敏感参数 极小概率引发你已登录设备掉线**    
**默认每日签到时间为每日21点，建议按照下面的教程配置消息推送**

## 使用教程
1. 下载 [Releases](https://github.com/KuLiPoi/FF14AutoSign/releases) 中已打包好的最新版文件
2. 进入项目根目录
3. 安装依赖库 ```pip -r requirements.txt```
4. 打开抓包软件 抓取必须的重要参数
    1. IOS端  
       1. 从Appstore下载Stream软件，免费的
       2. 打开叨鱼退出登录，退出叨鱼，打开Stream，启动抓包，打开叨鱼
    2. 安卓端  
       由于安卓阵营错综复杂每个品牌的情况各不相同，还劳烦各位自行搜索自己手机的抓包方案，  
       据我所知ROOT/非ROOT下均可抓包，可能后面会出个详细教程，看我心情。
    3. 找到```https://daoyu.sdo.com/api/userCommon/validateSmsCodeLogin```  
       ```
       *参数附带的值均为举例，你要找到你自己的*
       *我的安卓环境是MuMu模拟器，可能你的手机参数和我差别很大 无需惊恐*
       *苹果环境下应该和我的参数是差不多的，你的和我的差很多就是找错了*
       *show_username 本身就是默认隐藏中间四位的按照原样复制即可*
       *USERSESSID 对应Config.ini中的DaoyuKey*
       在IOS下 Device_id: 8UYD77F-C2F3-98U7-098N-9I8J9876287Y
       在IOS下 device_manuid: iPhone10,5 
       在Android下 Device_id: -0b9dcd11634aa634 
       在Android下 device_manuid: 2206122SC
       通用：
       show_username: 138****1234 
       USERSESSID: DY_123U823R45FGH52123FR123F312312123VVE1234VOP098
       ```
5. 将上述参数保存到```config.ini```中，上述没提到的参数**无需改动**。
6. 如需启用消息推送，请参考[如何开启消息推送](https://github.com/KuLiPoi/FF14AutoSign/tree/main/Utility/Notifications)进行设置。
7. 运行本项目 ```python .\main.py```

## License

[With AFL - 3.0](https://github.com/AmarokIce/PineappleDelight/blob/master/LICENSE)  
[Pineapple LICENSE](https://github.com/AmarokIce/PineappleDelight/blob/master/LICENSE.txt) 

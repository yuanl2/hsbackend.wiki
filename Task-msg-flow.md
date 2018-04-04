## Device register to server 
### TCP link create
`2018-04-04 13:47:34.191  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  :accept /223.104.5.224:15323` 

### receive the ap 00 msg with simcard info
`2018-04-04 13:48:30.870  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = null msg Msg = msgHeader:msgTitle= TRVAP msgType=00 deviceType=null msgHead:TRVAP,00,058, msgBody:001,00,100,001,0000,255,898602D5111754071306,00,4171,004,#`

`2018-04-04 13:48:30.872  INFO 4508 --- [pool-4-thread-4] c.hansun.server.commu.msg4g.AbstractMsg  : msg status = 001
`

### device add to linkmanager
`2018-04-04 13:48:30.872  INFO 4508 --- [pool-4-thread-4] com.hansun.server.commu.LinkManger       : LinkManger add deviceSimCard = 898602D5111754071306`

`2018-04-04 13:48:34.376  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,00,022,001,00,100,49713,102,# on /223.104.5.224:15323 byte number 35`


***

## heartBeat msg
`2018-04-04 13:49:30.276  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:002,00,100,001,0000,255,898602D5111754071306,013,#`
`2018-04-04 13:49:33.281  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,002,00,100,119,# on /223.104.5.224:15323 byte number 29`
`2018-04-04 13:50:29.941  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:003,00,100,001,0000,255,898602D5111754071306,012,#`
`2018-04-04 13:50:32.946  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,003,00,100,118,# on /223.104.5.224:15323 byte number 29`
`2018-04-04 13:51:29.941  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:004,00,100,001,0000,255,898602D5111754071306,011,#`
`2018-04-04 13:51:33.449  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,004,00,100,113,# on /223.104.5.224:15323 byte number 29`
`2018-04-04 13:52:29.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:005,00,100,001,0000,255,898602D5111754071306,010,#`
`2018-04-04 13:52:33.428  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,005,00,100,112,# on /223.104.5.224:15323 byte number 29`
`2018-04-04 13:53:29.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:006,00,100,001,0000,255,898602D5111754071306,009,#`
`2018-04-04 13:53:32.924  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,006,00,100,115,# on /223.104.5.224:15323 byte number 29`
***

## wechat pay
### get wechat openid
`2018-04-04 13:54:07.979  INFO 4508 --- [http-nio-80-exec-1] c.h.server.controller.DemoController     : request from Mozilla/5.0 (iPhone; CPU iPhone OS 11_2_6 like Mac OS X) AppleWebKit/604.5.6 (KHTML, like Gecko) Mobile/15D100 MicroMessenger/6.6.3 NetType/WIFI Language/zh_CN`
`2018-04-04 13:54:07.981  INFO 4508 --- [http-nio-80-exec-1] c.h.server.controller.DemoController     : dispatch wx url = https://open.weixin.qq.com/connect/oauth2/authorize?appid=wx4b72ad15df4fe82d&redirect_uri=http://www.knocknock.vip/hsservice/callback&response_type=code&scope=snsapi_base&state=201704090038:WXZF&connect_redirect=1#wechat_redirect`
`2018-04-04 13:54:08.821  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : /hsservice`
`2018-04-04 13:54:08.822  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : null`
`2018-04-04 13:54:08.822  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : /hsservice/callback`
`2018-04-04 13:54:08.823  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : alicode====null`
`2018-04-04 13:54:08.823  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : state====201704090038:WXZF`
`2018-04-04 13:54:08.823  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : code====021ytAVd2ACiAE0AGKWd2pqyVd2ytAV7`
`2018-04-04 13:54:08.824  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : requestParams.toString()org.apache.catalina.util.ParameterMap@7b1eea7b`
`2018-04-04 13:54:09.319  INFO 4508 --- [http-nio-80-exec-2] c.h.server.controller.DemoController     : WXZF callback openid = o3vyV0rvN2mxge9-QJ0QB80sovno`
`2018-04-04 13:54:09.817  INFO 4508 --- [http-nio-80-exec-4] c.h.server.controller.DemoController     : openid o3vyV0rvN2mxge9-QJ0QB80sovnodevice_id 201704090038`
`2018-04-04 13:54:12.600  INFO 4508 --- [http-nio-80-exec-5] c.h.server.controller.DeviceController   : device_id = 201704090038 device status = 1`
`2018-04-04 13:54:12.727  INFO 4508 --- [http-nio-80-exec-6] c.h.server.controller.DemoController     : product_id 6device_id 201704090038`
`2018-04-04 13:54:14.911  INFO 4508 --- [http-nio-80-exec-6] c.h.server.controller.DeviceController   : device_id = 201704090038 device status = 1`
`2018-04-04 13:54:15.112  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : nonce_str = XxH6UDd3A115WoiN `
`2018-04-04 13:54:15.115  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : out_trade_no = 1354156892 `
`2018-04-04 13:54:15.117  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : openid = o3vyV0rvN2mxge9-QJ0QB80sovno `
`2018-04-04 13:54:15.119  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : appid = wx4b72ad15df4fe82d `
`2018-04-04 13:54:15.121  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : total_fee = 1 `
`2018-04-04 13:54:15.123  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : sign = C45FC35ABB94B40C36AE6D6FE85CBFDD `
`2018-04-04 13:54:15.126  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : trade_type = JSAPI `
`2018-04-04 13:54:15.128  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : attach = Ӣ˔֧ضproduct_id=6 `
`2018-04-04 13:54:15.132  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : body = ֧ضʨѸID201704090038 `
`2018-04-04 13:54:15.136  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : mch_id = 1466854102 `
`2018-04-04 13:54:15.139  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : notify_url = http://www.xxx.co/wxpay/pay/appPay_notify.shtml `
`2018-04-04 13:54:15.141  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : spbill_create_ip = 64.104.124.42 `
`2018-04-04 13:54:15.624  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : xmlStr = <xml><return_code><![CDATA[SUCCESS]]></return_code>`
`<return_msg><![CDATA[OK]]></return_msg>`
`<appid><![CDATA[wx4b72ad15df4fe82d]]></appid>`
`<mch_id><![CDATA[1466854102]]></mch_id>`
`<nonce_str><![CDATA[D0BeSEbLcJ6zB6HT]]></nonce_str>`
`<sign><![CDATA[57DF1EEF52313FB301B59F3C3C1314D1]]></sign>`
`<result_code><![CDATA[SUCCESS]]></result_code>`
`<prepay_id><![CDATA[wx041354156031397a45805e9d1772528896]]></prepay_id>`
`<trade_type><![CDATA[JSAPI]]></trade_type>`
`</xml> `
`2018-04-04 13:54:15.646  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : nonce_str = D0BeSEbLcJ6zB6HT `
`2018-04-04 13:54:15.648  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : appid = wx4b72ad15df4fe82d `
`2018-04-04 13:54:15.650  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : sign = 57DF1EEF52313FB301B59F3C3C1314D1 `
`2018-04-04 13:54:15.653  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : trade_type = JSAPI `
`2018-04-04 13:54:15.655  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : return_msg = OK `
`2018-04-04 13:54:15.658  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : result_code = SUCCESS `
`2018-04-04 13:54:15.660  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : mch_id = 1466854102 `
`2018-04-04 13:54:15.663  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : return_code = SUCCESS `
`2018-04-04 13:54:15.665  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : prepay_id = wx041354156031397a45805e9d1772528896 `
`2018-04-04 13:54:15.668  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : prepay_id = wx041354156031397a45805e9d1772528896 `
`2018-04-04 13:54:15.680  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : packge sign value:F1B92F5609A307ED3FDC26FD40A6A894`
`2018-04-04 13:54:15.682  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : timeStamp = 1522821255 `
`2018-04-04 13:54:15.684  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : package = prepay_id=wx041354156031397a45805e9d1772528896 `
`2018-04-04 13:54:15.686  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : device_id = 201704090038 `
`2018-04-04 13:54:15.689  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : orderId = wx041354156031397a45805e9d1772528896 `
`2018-04-04 13:54:15.691  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : paySign = F1B92F5609A307ED3FDC26FD40A6A894 `
`2018-04-04 13:54:15.694  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : appId = wx4b72ad15df4fe82d `
`2018-04-04 13:54:15.697  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : product_id = 6 `
`2018-04-04 13:54:15.704  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : signType = MD5 `
`2018-04-04 13:54:15.706  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : userId = o3vyV0rvN2mxge9-QJ0QB80sovno `
`2018-04-04 13:54:15.708  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : nonceStr = v88NgZj7K6lZnzOk `

### create order 
`2018-04-04 13:54:15.711  INFO 4508 --- [http-nio-80-exec-8] c.h.server.controller.WXPayController    : status = 0 `
`2018-04-04 13:54:25.137  INFO 4508 --- [http-nio-80-exec-3] c.h.server.controller.DemoController     : paysuccess  userId = o3vyV0rvN2mxge9-QJ0QB80sovno orderId = wx041354156031397a45805e9d1772528896 device_id = 201704090038`
`2018-04-04 13:54:25.153  INFO 4508 --- [http-nio-80-exec-3] c.h.server.controller.DemoController     : create order order{id=180404015425792800, deviceID=201704090038, deviceName=null, consumeType=6`
`, startTime=2018-04-04T05:54:25.141Z, endTime=null, duration=5`
`, price=0.01, payAccount=o3vyV0rvN2mxge9-QJ0QB80sovno, accountType=0, createTime=2018-04-04T05:54:25.141Z, orderStatus=2}`


2018-04-04 13:54:25.159  INFO 4508 --- [http-nio-80-exec-3] c.h.server.controller.DemoController     :  device 201704090038 is running count = 14

### update order status service
_2018-04-04 13:54:25.164  INFO 4508 --- [http-nio-80-exec-3] com.hansun.server.db.OrderStore          : update order = order{id=180404015425792800, deviceID=201704090038, deviceName=null, consumeType=6_
_, startTime=2018-04-04T05:54:25.141Z, endTime=null, duration=5_
_, price=0.01, payAccount=o3vyV0rvN2mxge9-QJ0QB80sovno, accountType=0, createTime=2018-04-04T05:54:25.141Z, orderStatus=3}_

2018-04-04 13:54:25.169  INFO 4508 --- [http-nio-80-exec-3] c.h.server.controller.DemoController     :  device 201704090038 now forward testrunning
2018-04-04 13:54:25.483  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,02,021,001,00,100,1,05,071,#  on /223.104.5.224:15323 byte number 35
2018-04-04 13:54:25.666  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=02 deviceType=null msgHead:TRVAP,02,050, msgBody:001,00,100,101,0500,001,898602D5111754071306,010,#

2018-04-04 13:55:24.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:007,00,100,101,0501,001,898602D5111754071306,014,#
2018-04-04 13:55:25.105  INFO 4508 --- [http-nio-80-exec-1] c.h.server.controller.DemoController     : paysuccess  userId = o3vyV0rvN2mxge9-QJ0QB80sovno orderId = wx041354156031397a45805e9d1772528896 device_id = 201704090038
2018-04-04 13:55:27.931  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,007,00,100,114,# on /223.104.5.224:15323 byte number 29
2018-04-04 13:56:24.926  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:008,00,100,101,0502,001,898602D5111754071306,002,#
2018-04-04 13:56:27.935  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,008,00,100,125,# on /223.104.5.224:15323 byte number 29
2018-04-04 13:57:24.915  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:009,00,100,101,0503,001,898602D5111754071306,002,#
2018-04-04 13:57:27.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,009,00,100,124,# on /223.104.5.224:15323 byte number 29
2018-04-04 13:58:24.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:010,00,100,101,0504,001,898602D5111754071306,013,#
2018-04-04 13:58:27.926  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,010,00,100,116,# on /223.104.5.224:15323 byte number 29
2018-04-04 13:59:24.921  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=01 deviceType=null msgHead:TRVAP,01,050, msgBody:011,00,100,101,0505,001,898602D5111754071306,013,#
2018-04-04 13:59:25.842  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : device /223.104.5.224:15323 deviceBoxName = 898602D5111754071306 msg Msg = msgHeader:msgTitle= TRVAP msgType=03 deviceType=null msgHead:TRVAP,03,050, msgBody:012,00,100,001,0000,001,898602D5111754071306,013,#


2018-04-04 13:59:25.844  INFO 4508 --- [pool-4-thread-16] com.hansun.server.db.DataStore           : 898602D5111754071306 device_id =201704090038 update old status = 3 new status = 1
2018-04-04 13:59:25.848  INFO 4508 --- [pool-4-thread-16] com.hansun.server.commu.LinkManger       : 180404015425792800 update order status from service to 4
2018-04-04 13:59:25.851  INFO 4508 --- [pool-4-thread-16] c.h.s.metrics.HSServiceMetricsService    : Metric order.finish sent

### update ordet status finish
_2018-04-04 13:59:25.854  INFO 4508 --- [pool-4-thread-16] com.hansun.server.db.OrderStore          : update order = order{id=180404015425792800, deviceID=201704090038, deviceName=null, consumeType=6_
_, startTime=2018-04-04T05:54:25.141Z, endTime=2018-04-04T05:59:25.851Z, duration=5_
_, price=0.01, payAccount=o3vyV0rvN2mxge9-QJ0QB80sovno, accountType=0, createTime=2018-04-04T05:54:25.141Z, orderStatus=4}_
_2018-04-04 13:59:25.854  INFO 4508 --- [pool-4-thread-16] com.hansun.server.service.OrderService   : order delete = order{id=180404015425792800, deviceID=201704090038, deviceName=null, consumeType=6_
_, startTime=2018-04-04T05:54:25.141Z, endTime=2018-04-04T05:59:25.851Z, duration=5_
_, price=0.01, payAccount=o3vyV0rvN2mxge9-QJ0QB80sovno, accountType=0, createTime=2018-04-04T05:54:25.141Z, orderStatus=4}_

2018-04-04 13:59:26.343  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,03,016,012,00,100,116,# on /223.104.5.224:15323 byte number 29
2018-04-04 13:59:27.963  INFO 4508 --- [http-nio-80-exec-5] c.h.server.controller.DemoController     : device_id 201704090038
2018-04-04 13:59:28.344  INFO 4508 --- [pool-6-thread-1] com.hansun.server.commu.SocketHandler4G  : send msg context = TRVBP,01,016,011,00,100,117,# on /223.104.5.224:15323 byte number 29
# 交易所开放API说明文档
## 一、接口概述
### 1.1 有关接口签名说明
除k线图接口以外所有接口都必须签名，签名规则完全参考火币网，api 签名规范详情如：
[https://github.com/huobiapi/API_Docs/wiki/REST_authentication](https://github.com/huobiapi/API_Docs/wiki/REST_authentication)
### 1.2 签名参数说明
* 方法请求地址 即访问服务器地址：api.park.one后面跟上方法名，比如api.park.one/v1/trade/get。
* API 访问密钥（AccessKeyId） 您申请的 APIKEY 中的AccessKey。
* 签名方法（SignatureMethod） 用户计算签名的基于哈希的协议，此处使用 HmacSHA256。
* 签名版本（SignatureVersion） 签名协议的版本，此处使用1。
* 时间戳（Timestamp） 您发出请求的时间 (UTC 时区) (UTC 时区) (UTC 时区) 。在查询请求中包含此值有助于防止第三方截取您的请求。如：2017-05-11T16:22:06。再次强调是 (UTC 时区) 。
* 必选和可选参数 每个方法都有一组用于定义 API 调用的必需参数和可选参数。可以在每个方法的说明中查看这些参数及其含义。 请一定注意：对于GET请求，每个方法自带的参数都需要进行签名运算； 对于POST请求，每个方法自带的参数不进行签名认证，即POST请求中需要进行签名运算的只有AccessKeyId、SignatureMethod、SignatureVersion、Timestamp四个参数，其它参数放在body中。
* 签名 签名计算得出的值，用于确保签名有效和未被篡改。
### 1.3 签名示例
调用 http://api.park.one/v1/trade/get?consignationNo=1291092968308080640接口为示例：
* AccessKeyId：5746a0ad-xxxx-xxxx-xxxx-xxxxxxxxxxxx
* AccessKeySecret：e9Bpb5Qexxxxxxxxxxxxxxxxxxxxxxxx

用于计算签名的字符串为：
* GET                                                                                                                       
* api.park.one/v1/trade
get?AccessKeyId=5746a0ad-xxxx-xxxx-xxxx-xxxxxxxxxxxx&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-06-13T05%3A17%3A49&consignationNo=1291092968308080640

* 得出签名：
* Signatrue：Q%2BlMPI5dLS%2Fu66vAGH2KPRMO5x%2BktlIdKqzpglLnBoQ%3D
## 二、接口格式规范
### 2.1查询币种列表 
### 2.1.1 请求格式
* URL	https://api.park.one/v1/coin/list
* 支持格式	JOSN
* HTTP请求方式	GET
* 是否签名验证	否
* 请求数限制	10秒内最多请求100次

### 2.1.2参数说明
不需要传参										
### 2.1.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码(见附录-文档底部）
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象	
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`

### 2.1.4错误返回列表
* 详见：通用错误返回列表

### 2.2查询交易对列表
### 2.2.1 请求格式
* URL	https://api.park.one/v1/symbols/list
* 支持格式	JOSN
* HTTP请求方式	GET
* 是否签名验证	否
* 请求数限制	10秒内最多请求100次

### 2.2.2参数说明
不需要传参			
### 2.2.3正常返回结果
* status：状态(ok成功,error失败)
* errCode:错误代码见附录)
* errMsg:错误信息	
* ts：时间戳	
* data：数据对象	
`{`
  `"status": "ok",`
  `"errCode": null,`
  `"errMsg": null,`
  `"ts": "1528896847829",`
  `"data": [`
    `{`
      `"id": "1",//交易对ID`
      `"commodityCoin": "3",//标的货币ID`
      `"moneyCoin": "1",//基础货币ID`
      `"commodityCoinName": "ETH",//标的货币名称`
      `"moneyCoinName": "BTC",//基础货币名称`
     `"amountPrecision": "8", //数量精度`
     `"pricePrecision": "8",//价格精度`
      `"fee": "0.00100000"//交易手续费比例`
    `}`
  `]`
`}`

### 2.2.4错误返回列表
详见：通用错误返回列表

### 2.3查询委托单（分页）
### 2.3.1 请求格式
* URL	https://api.park.one/v1/trade/list
* 支持格式	JOSN
* HTTP请求方式	GET
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.3.2参数说明
* pageNo：页码（必填且类型为整型）
* pageSize：每页的条数（必填且类型为整型）
* consignationStatus：委托单状态(值为空查询全部 1-委托中 2-未成交 3-部分成交 4-全部成交 5-已撤单)
* bizType：交易对，例如ETH_BTC

### 2.3.3正常返回结果
* status：状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:(错误信息)	
* ts:时间戳	
* data:数据对象	
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`

### 2.3.4错误返回列表
详见：通用错误返回列表

### 2.4查询委托单详细
### 2.4.1 请求格式
* URL	https://api.park.one/v1/trade/get
* 支持格式	JOSN
* HTTP请求方式	GET
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.4.2参数说明
consignationNo:委托单ID(必填)
			
			
			
			

### 2.4.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象	
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`

### 2.4.4错误返回列表
详见：通用错误返回列表

### 2.5限价买入委托单
### 2.5.1 请求格式
* URL	https://api.park.one/v1/trade/limitPriceBuy
* 支持格式	JSON
* HTTP请求方式	POST
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.5.2参数说明
* bizType:交易对，格式例如ETH_BTC(必填)
* consignationPrice：委托价(必填)
* consignationCount：委托量（必填）
			
			

### 2.5.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象	
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`


### 2.5.4错误返回列表
详见：通用错误返回列表

### 2.6限价卖出委托单
### 2.6.1 请求格式
* URL	https://api.park.one/v1/trade/limitPriceSell
* 支持格式	JSON
* HTTP请求方式	POST
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.6.2参数说明
* bizType:交易对，格式例如ETH_BTC(必填)
* consignationPrice：委托价(必填)
* consignationCount：委托量(必填)
			
			

### 2.6.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`


### 2.6.4错误返回列表
详见：通用错误返回列表
### 2.7市价买入委托单
### 2.7.1 请求格式
* URL	https://api.park.one/v1/trade/marketPriceBuy
* 支持格式	JSON
* HTTP请求方式	POST
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.7.2参数说明
* bizType：交易对，格式例如ETH_BTC(必填)
* consignationCount:委托价(必填)
			
			
			

### 2.7.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`


### 2.7.4错误返回列表
详见：通用错误返回列表
### 2.8市价卖出委托单
### 2.8.1 请求格式
* URL	https://api.park.one/v1/trade/marketPriceSell
* 支持格式	JSON
* HTTP请求方式	POST
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.8.2参数说明
* bizType：交易对，格式例如ETH_BTC(必填)
* consignationCount：委托量(必填)
			
			
			

### 2.8.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
` {`
     `"status": "ok",`
     `"errCode": null,`
     `"errMsg": null,`
     `"ts": "1528550397943",`
     `"data": null`
 `}`


### 2.8.4错误返回列表
详见：通用错误返回列表
### 2.9撤单
### 2.9.1 请求格式
* URL	https://api.park.one/v1/trade/revoke
* 支持格式	JSON
* HTTP请求方式	POST
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.9.2参数说明
consignationNo：委托单ID(必填)
			
			
			
			

### 2.9.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528550397943",`
    `"data": null`
`}`


### 2.9.4错误返回列表
详见：通用错误返回列表
### 2.10获取用户资产列表
### 2.10.1 请求格式
* URL	https://api.park.one/v1/account/asset/list
* 支持格式	JSON
* HTTP请求方式	GET
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.10.2参数说明
不需要传参
			
			
			
			
			

2.10.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528545625663",`
    `"data": [`
        `{`
            `"currencyType": "3",//币种类型`
            `"currencyName": "ETH",//币种名称`
            `"currencyFullName": "Ethereum",//币种全名`
            `"totalAmount": "95.997",//总额度`
            `"availableAmount": "95.997",//可用额度`
            `"freezingAmount": "0.0",//冻结额度`
            `"chargeStatus": "1",//充值状态`
            `"withdrawStatus": "1"//提现状态`
        `}`
    `]`
`}`

### 2.10.4错误返回列表
详见：通用错误返回列表
### 2.11获取用户总资产
### 2.11.1 请求格式
* URL	https://api.park.one/v1/account/asset/total
* 支持格式	JSON
* HTTP请求方式	GET
* 是否签名验证	是
* 请求数限制	10秒内最多请求100次

### 2.11.2参数说明
不需要传参
			
			
			
			
			

### 2.11.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528549788417",`
    `"data": {`
        `"totalBTC": "295.986",// BTC总额`
        `"totalUSD": "2256241.192842",// USD总额`
        `"availableBTC": "295.986",//BTC可用金额`
        `"availableUSD": "2256241.192842",//USD可用金额`
        `"freezingBTC": "0.0",//BTC冻结金额`
        `"freezingUSD": "0.0"//USD冻结金额`
    `}`
`}`

### 2.11.4错误返回列表
详见：通用错误返回列表
### 2.12获取市场K线数据
### 2.12.1 请求格式
* URL	https://api.park.one/v1/market/kline/{type}/{dataType}/{commodityCurrency}/{moneyCurrency}
* 支持格式	JSON
* HTTP请求方式	GET
* 是否签名验证	否
* 请求数限制	10秒内最多请求100次

### 2.12.2参数说明
* {type}   1分钟：1m 5分钟：5m 15分钟：15m 30分钟：30m 60分钟：60m 日线：1d 周线：1w 月线：1mo
* {dataType} 历史：before(返回最近200条K线数据)
* 当前：now (返回最近一条K线数据)
* {commodityCurrency}：交易对的商品币名称，例如BTC、ETH
* {moneyCurrency}：交易对的金钱币名称，例如BTC、ETH
			

### 2.12.3正常返回结果
* status:状态(ok成功,error失败)
* errCode:错误代码	(见附录)
* errMsg:错误信息	
* ts:时间戳	
* data:数据对象	
`{`
    `"status": "ok",`
    `"errCode": null,`
    `"errMsg": null,`
    `"ts": "1528549788417",`
    `"data": [{`
	   `highest: 95,//最高价`
	   `volum: 0,//交易量`
	   `currency: "ETH/BTC",//交易对`
	   `time: 1529392380002,//时间`
	   `lowest: 95,//最低价`
	   `close: 95,//闭盘价`
	   `open: 95//开盘价`
   `}]`
`}`

### 2.12.4错误返回列表
详见：通用错误返回列表

## 三、附录
### 3.1 通用错误返回列表
* 错误编号	错误名称	说明
* 9002	服务器繁忙	
* 9005	请求无效	
* 9006	请求次数太多	
* 9100	无效的ACCESS_KEY_ID	
* 9101	时间戳格式不对	
* 9102	时间戳失效	有效时间在服务器时间的前后15分钟之内(UTC 时区)
* 9103	SIGNATURE_METHOD不支持	
* 9104	SIGNATURE_VERSION不支持	
* 9105	IP_ADDRESS不在白名单内	
* 9106	签名不匹配	

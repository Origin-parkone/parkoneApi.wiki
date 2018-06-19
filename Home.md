交易所开放API说明文档
版 本 历 史
版本/状态	作者	参与者	起止日期	备注
V1.0/草稿	李洪轩		2018/06/09	
V1.1/草稿	唐维		2018/06/13	
				
				

目录

一、接口概述	1
1.1 有关接口签名说明	1
1.2 签名参数说明	1
1.3 签名示例	1
二、接口格式规范	2
2.1查询币种列表	2
2.1.1 请求格式	2
2.1.2参数说明	2
2.1.3正常返回结果	2
2.2查询交易对列表	3
2.2.1 请求格式	3
2.2.2参数说明	3
2.2.3正常返回结果	3
2.3查询委托单（分页）	4
2.3.1 请求格式	4
2.3.2参数说明	4
2.3.3正常返回结果	4
2.4查询委托单详细	5
2.4.1 请求格式	5
2.4.2参数说明	5
2.4.3正常返回结果	5
2.5限价买入委托单	6
2.5.1 请求格式	6
2.5.2参数说明	6
2.5.3正常返回结果	6
2.6限价卖出委托单	7
2.6.1 请求格式	7
2.6.2参数说明	7
2.6.3正常返回结果	7
2.7市价买入委托单	8
2.7.1 请求格式	8
2.7.2参数说明	8
2.7.3正常返回结果	8
2.8市价卖出委托单	9
2.8.1 请求格式	9
2.8.2参数说明	9
2.8.3正常返回结果	9
2.9撤单	10
2.9.1 请求格式	10
2.9.2参数说明	10
2.9.3正常返回结果	10
2.10获取用户资产列表	11
2.10.1 请求格式	11
2.10.2参数说明	11
2.10.3正常返回结果	11
2.11获取用户总资产	12
2.11.1 请求格式	12
2.11.2参数说明	12
2.11.3正常返回结果	12
三、附录	13
3.1 通用错误返回列表	13
3.2 交易对返回列表	13


一、接口概述
1.1 有关接口签名说明
除k线图接口以外所有接口都必须签名，签名规则完全参考火币网，api 签名规范详情如：
https://github.com/huobiapi/API_Docs/wiki/REST_authentication
1.2 签名参数说明
参数名	必选	类型及范围	说明
AccessKeyId	true	String	
SignatureMethod	true	String	固定值为：HmacSHA256
SignatureVersion	true	String	固定值为：1
Timestamp	true	String	UTC时间
Signatrue	true	String	
1.3 签名示例
调用
http:// api.park.one
/v1/trade/get?consignationNo=1291092968308080640接口为示例：

AccessKeyId：5746a0ad-xxxx-xxxx-xxxx-xxxxxxxxxxxx
AccessKeySecret：e9Bpb5Qexxxxxxxxxxxxxxxxxxxxxxxx

用于计算签名的字符串为：

GET
api.park.one
/v1/trade/get
AccessKeyId=5746a0ad-xxxx-xxxx-xxxx-xxxxxxxxxxxx&SignatureMethod=HmacSHA256&SignatureVersion=1&Timestamp=2018-06-13T05%3A17%3A49&consignationNo=1291092968308080640

得出签名：
Signatrue：Q%2BlMPI5dLS%2Fu66vAGH2KPRMO5x%2BktlIdKqzpglLnBoQ%3D
二、接口格式规范
2.1查询币种列表 
2.1.1 请求格式
URL	https://api.park.one/v1/coin/list
支持格式	JOSN
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.1.2参数说明
参数名	必选	类型及范围	说明
			
			
			
			
			

2.1.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}

2.1.4错误返回列表
详见：通用错误返回列表

2.2查询交易对列表
2.2.1 请求格式
URL	https://api.park.one/v1/symbols/list
支持格式	JOSN
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.2.2参数说明
参数名	必选	类型及范围	说明
			
			
			
			
			

2.2.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
  "status": "ok",
  "errCode": null,
  "errMsg": null,
  "ts": "1528896847829",
  "data": [
    {
      "id": "1",//交易对ID
      "commodityCoin": "3",//标的货币ID
      "moneyCoin": "1",//基础货币ID
      "commodityCoinName": "ETH",//标的货币名称
      "moneyCoinName": "BTC",//基础货币名称
      "dataStatus": "0",//状态
      "createTime": null,//创建时间
      "updateTime": null,//更新时间
      "remark": null//备注, 
      "amountScale": "8", //数量精度
      "priceScale": "8"//价格精度
    }
  ]
}
2.2.4错误返回列表
详见：通用错误返回列表

2.3查询委托单（分页）
2.3.1 请求格式
URL	https://api.park.one/v1/trade/list
支持格式	JOSN
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.3.2参数说明
参数名	必选	类型及范围	说明
pageNo	true	Integer	页码
pageSize	true	Integer	每页的条数
consignationStatus	true	Integer	委托单状态(默认全部 1-委托中 2-未成交 3-部分成交 4-全部成交 5-已撤单)
bizType	true	Integer	交易对，例如ETH/BTC

2.3.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}

2.3.4错误返回列表
详见：通用错误返回列表

2.4查询委托单详细
2.4.1 请求格式
URL	https://api.park.one/v1/trade/get
支持格式	JOSN
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.4.2参数说明
参数名	必选	类型及范围	说明
consignationNo	true	String	委托单ID
			
			
			
			

2.4.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}

2.4.4错误返回列表
详见：通用错误返回列表

2.5限价买入委托单
2.5.1 请求格式
URL	https://api.park.one/v1/trade/limitPriceBuy
支持格式	JSON
HTTP请求方式	POST
是否签名验证	是
请求数限制	10秒内最多请求100次

2.5.2参数说明
参数名	必选	类型及范围	说明
bizType	true	String	交易对，例如ETH/BTC
consignationPrice	true	BigDecimal	委托价
consignationCount	true	BigDecimal	委托量
			
			

2.5.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}


2.5.4错误返回列表
详见：通用错误返回列表

2.6限价卖出委托单
2.6.1 请求格式
URL	https://api.park.one/v1/trade/limitPriceSell
支持格式	JSON
HTTP请求方式	POST
是否签名验证	是
请求数限制	10秒内最多请求100次

2.6.2参数说明
参数名	必选	类型及范围	说明
bizType	true	String	交易对，例如ETH/BTC
consignationPrice	true	BigDecimal	委托价
consignationCount	true	BigDecimal	委托量
			
			

2.6.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}


2.6.4错误返回列表
详见：通用错误返回列表
2.7市价买入委托单
2.7.1 请求格式
URL	https://api.park.one/v1/trade/marketPriceBuy
支持格式	JSON
HTTP请求方式	POST
是否签名验证	是
请求数限制	10秒内最多请求100次

2.7.2参数说明
参数名	必选	类型及范围	说明
bizType	true	String	交易对，例如ETH/BTC
consignationCount	true	BigDecimal	委托价
			
			
			

2.7.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}


2.7.4错误返回列表
详见：通用错误返回列表
2.8市价卖出委托单
2.8.1 请求格式
URL	https://api.park.one/v1/trade/marketPriceSell
支持格式	JSON
HTTP请求方式	POST
是否签名验证	是
请求数限制	10秒内最多请求100次

2.8.2参数说明
参数名	必选	类型及范围	说明
bizType	true	String	交易对，例如ETH/BTC
consignationCount	true	BigDecimal	委托量
			
			
			

2.8.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}


2.8.4错误返回列表
详见：通用错误返回列表
2.9撤单
2.9.1 请求格式
URL	https://api.park.one/v1/trade/revoke
支持格式	JSON
HTTP请求方式	POST
是否签名验证	是
请求数限制	10秒内最多请求100次

2.9.2参数说明
参数名	必选	类型及范围	说明
consignationNo	true	String	委托单ID
			
			
			
			

2.9.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528550397943",
    "data": null
}


2.9.4错误返回列表
详见：通用错误返回列表
2.10获取用户资产列表
2.10.1 请求格式
URL	https://api.park.one/v1/account/asset/list
支持格式	JSON
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.10.2参数说明
参数名	必选	类型及范围	说明
			
			
			
			
			

2.10.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528545625663",
    "data": [
        {
            "currencyType": "3",//币种类型
            "currencyName": "ETH",//币种名称
            "currencyFullName": "Ethereum",//币种全名
            "totalAmount": "95.997",//总额度
            "availableAmount": "95.997",//可用额度
            "freezingAmount": "0.0",//冻结额度
            "chargeStatus": "1",//充值状态
            "withdrawStatus": "1"//提现状态
        }
    ]
}

2.10.4错误返回列表
详见：通用错误返回列表
2.11获取用户总资产
2.11.1 请求格式
URL	https://api.park.one/v1/account/asset/total
支持格式	JSON
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.11.2参数说明
参数名	必选	类型及范围	说明
			
			
			
			
			

2.11.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528549788417",
    "data": {
        "totalBTC": "295.986",// BTC总额
        "totalUSD": "2256241.192842",// USD总额
        "availableBTC": "295.986",//BTC可用金额
        "availableUSD": "2256241.192842",//USD可用金额
        "freezingBTC": "0.0",//BTC冻结金额
        "freezingUSD": "0.0"//USD冻结金额
    }
}

2.11.4错误返回列表
详见：通用错误返回列表
2.12获取市场K线数据
2.12.1 请求格式
URL	https://api.park.one/v1/market/kline/{type}/{dataType}/{commodityCurrency}/{moneyCurrency}
支持格式	JSON
HTTP请求方式	GET
是否签名验证	是
请求数限制	10秒内最多请求100次

2.12.2参数说明
参数名	必选	类型及范围	说明
{type}	true	String	1分钟：1m 5分钟：5m 15分钟：15m 30分钟：30m 60分钟：60m 日线：1d 周线：1w 月线：1mo
{dataType}	true	String	历史：before(返回最近200条K线数据)
当前：now (返回最近一条K线数据)
{commodityCurrency}	true	String	交易对的商品币名称，例如BTC、ETH
{moneyCurrency}	true	String	交易对的金钱币名称，例如BTC、ETH
			

2.12.3正常返回结果
返回键	类型	返回值	说明
status	String	状态	ok成功,error失败
errCode	String	错误代码	见附录
errMsg	int	错误信息	
ts	long	时间戳	
data	Object	数据对象	
{
    "status": "ok",
    "errCode": null,
    "errMsg": null,
    "ts": "1528549788417",
    "data": {
        "totalBTC": "295.986",// BTC总额
        "totalUSD": "2256241.192842",// USD总额
        "availableBTC": "295.986",//BTC可用金额
        "availableUSD": "2256241.192842",//USD可用金额
        "freezingBTC": "0.0",//BTC冻结金额
        "freezingUSD": "0.0"//USD冻结金额
    }
}

2.12.4错误返回列表
详见：通用错误返回列表

三、附录
3.1 通用错误返回列表
错误编号	错误名称	说明
9002	服务器繁忙	
9005	请求无效	
9006	请求次数太多	
9100	无效的ACCESS_KEY_ID	
9101	时间戳格式不对	
9102	时间戳失效	有效时间在服务器时间的前后15分钟之内(UTC 时区)
9103	SIGNATURE_METHOD
不支持	
9104	SIGNATURE_VERSION不支持	
9105	IP_ADDRESS
不在白名单内	
9106	签名不匹配	

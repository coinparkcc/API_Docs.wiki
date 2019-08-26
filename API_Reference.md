
**目录**

  - [市场行情(不需要apikey)](#%E5%B8%82%E5%9C%BA%E8%A1%8C%E6%83%85%E4%B8%8D%E9%9C%80%E8%A6%81apikey)
    - [网络测试](#%E7%BD%91%E7%BB%9C%E6%B5%8B%E8%AF%95)
    - [查询交易对](#%E6%9F%A5%E8%AF%A2%E4%BA%A4%E6%98%93%E5%AF%B9)
    - [查询k线](#%E6%9F%A5%E8%AF%A2k%E7%BA%BF)
    - [查询全币种市场行情](#%E6%9F%A5%E8%AF%A2%E5%85%A8%E5%B8%81%E7%A7%8D%E5%B8%82%E5%9C%BA%E8%A1%8C%E6%83%85)
    - [查询单币种市场行情](#%E6%9F%A5%E8%AF%A2%E5%8D%95%E5%B8%81%E7%A7%8D%E5%B8%82%E5%9C%BA%E8%A1%8C%E6%83%85)
    - [查询市场深度](#%E6%9F%A5%E8%AF%A2%E5%B8%82%E5%9C%BA%E6%B7%B1%E5%BA%A6)
    - [查询成交记录](#%E6%9F%A5%E8%AF%A2%E6%88%90%E4%BA%A4%E8%AE%B0%E5%BD%95)
    - [查询市场ticker](#%E6%9F%A5%E8%AF%A2%E5%B8%82%E5%9C%BAticker)
    - [下单限制信息](#%E4%B8%8B%E5%8D%95%E9%99%90%E5%88%B6%E4%BF%A1%E6%81%AF)
  - [用户资产信息(需要apikey)](#%E7%94%A8%E6%88%B7%E8%B5%84%E4%BA%A7%E4%BF%A1%E6%81%AF%E9%9C%80%E8%A6%81apikey)
    - [币币账户资产](#%E5%B8%81%E5%B8%81%E8%B4%A6%E6%88%B7%E8%B5%84%E4%BA%A7)
    - [充值](#%E5%85%85%E5%80%BC)
    - [查询充值记录](#%E6%9F%A5%E8%AF%A2%E5%85%85%E5%80%BC%E8%AE%B0%E5%BD%95)
    - [提现信息](#%E6%8F%90%E7%8E%B0%E4%BF%A1%E6%81%AF)
  - [交易(需要apikey)](#%E4%BA%A4%E6%98%93%E9%9C%80%E8%A6%81apikey)
    - [下单](#%E4%B8%8B%E5%8D%95)
    - [撤单](#%E6%92%A4%E5%8D%95)
    - [当前委托](#%E5%BD%93%E5%89%8D%E5%A7%94%E6%89%98)
    - [历史委托](#%E5%8E%86%E5%8F%B2%E5%A7%94%E6%89%98)
    - [成交记录](#%E6%88%90%E4%BA%A4%E8%AE%B0%E5%BD%95)
    - [委托单详情](#%E5%A7%94%E6%89%98%E5%8D%95%E8%AF%A6%E6%83%85)
    - [成交明细](#%E6%88%90%E4%BA%A4%E6%98%8E%E7%BB%86)
- [信用交易](#%E4%BF%A1%E7%94%A8%E4%BA%A4%E6%98%93)
  - [放款(需要apikey)](#%E6%94%BE%E6%AC%BE%E9%9C%80%E8%A6%81apikey)
    - [发布预定放贷信息](#%E5%8F%91%E5%B8%83%E9%A2%84%E5%AE%9A%E6%94%BE%E8%B4%B7%E4%BF%A1%E6%81%AF)
    - [撤销预定放贷信息](#%E6%92%A4%E9%94%80%E9%A2%84%E5%AE%9A%E6%94%BE%E8%B4%B7%E4%BF%A1%E6%81%AF)
    - [获取自己的预定放贷信息](#%E8%8E%B7%E5%8F%96%E8%87%AA%E5%B7%B1%E7%9A%84%E9%A2%84%E5%AE%9A%E6%94%BE%E8%B4%B7%E4%BF%A1%E6%81%AF)
    - [获取自己的放贷信息](#%E8%8E%B7%E5%8F%96%E8%87%AA%E5%B7%B1%E7%9A%84%E6%94%BE%E8%B4%B7%E4%BF%A1%E6%81%AF)
    - [获取自己的放贷资产信息](#%E8%8E%B7%E5%8F%96%E8%87%AA%E5%B7%B1%E7%9A%84%E6%94%BE%E8%B4%B7%E8%B5%84%E4%BA%A7%E4%BF%A1%E6%81%AF)
  - [借款(需要apikey)](#%E5%80%9F%E6%AC%BE%E9%9C%80%E8%A6%81apikey)
    - [发起借贷](#%E5%8F%91%E8%B5%B7%E5%80%9F%E8%B4%B7)
    - [取消借贷](#%E5%8F%96%E6%B6%88%E5%80%9F%E8%B4%B7)
    - [还款](#%E8%BF%98%E6%AC%BE)
    - [获取自己的借贷信息](#%E8%8E%B7%E5%8F%96%E8%87%AA%E5%B7%B1%E7%9A%84%E5%80%9F%E8%B4%B7%E4%BF%A1%E6%81%AF)
    - [获取信用交易深度](#%E8%8E%B7%E5%8F%96%E4%BF%A1%E7%94%A8%E4%BA%A4%E6%98%93%E6%B7%B1%E5%BA%A6)
    - [获取信用账户资产](#%E8%8E%B7%E5%8F%96%E4%BF%A1%E7%94%A8%E8%B4%A6%E6%88%B7%E8%B5%84%E4%BA%A7)
  - [交易(需要apikey)](#%E4%BA%A4%E6%98%93%E9%9C%80%E8%A6%81apikey-1)
    - [下单](#%E4%B8%8B%E5%8D%95-1)
    - [撤单](#%E6%92%A4%E5%8D%95-1)
    - [当前委托](#%E5%BD%93%E5%89%8D%E5%A7%94%E6%89%98-1)
    - [历史委托](#%E5%8E%86%E5%8F%B2%E5%A7%94%E6%89%98-1)
    - [委托单详情](#%E5%A7%94%E6%89%98%E5%8D%95%E8%AF%A6%E6%83%85-1)
    - [成交明细](#%E6%88%90%E4%BA%A4%E6%98%8E%E7%BB%86-1)
- [资金划转](#%E8%B5%84%E9%87%91%E5%88%92%E8%BD%AC)
  - [资产查询(需要apikey)](#%E8%B5%84%E4%BA%A7%E6%9F%A5%E8%AF%A2%E9%9C%80%E8%A6%81apikey)
    - [钱包账户](#%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7)
    - [信用账户资产](#%E4%BF%A1%E7%94%A8%E8%B4%A6%E6%88%B7%E8%B5%84%E4%BA%A7)
  - [钱包账户与币币账户互转(需要apikey)](#%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7%E4%B8%8E%E5%B8%81%E5%B8%81%E8%B4%A6%E6%88%B7%E4%BA%92%E8%BD%AC%E9%9C%80%E8%A6%81apikey)
    - [钱包账户划转到币币账户](#%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7%E5%88%92%E8%BD%AC%E5%88%B0%E5%B8%81%E5%B8%81%E8%B4%A6%E6%88%B7)
  - [钱包账户与信用账户互转(需要apikey)](#%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7%E4%B8%8E%E4%BF%A1%E7%94%A8%E8%B4%A6%E6%88%B7%E4%BA%92%E8%BD%AC%E9%9C%80%E8%A6%81apikey)
    - [钱包账户划转到信用账户](#%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7%E5%88%92%E8%BD%AC%E5%88%B0%E4%BF%A1%E7%94%A8%E8%B4%A6%E6%88%B7)
    - [信用户划转到钱包账户](#%E4%BF%A1%E7%94%A8%E6%88%B7%E5%88%92%E8%BD%AC%E5%88%B0%E9%92%B1%E5%8C%85%E8%B4%A6%E6%88%B7)

## 市场行情(不需要apikey)
### 网络测试
* GET https://api.coinpark.cc/v1/public?cmd=ping
```
返回结果：
{
    "result": {},
    "cmd":"ping"
}
```
示例
```
// Request
{
    "cmd": "ping"
    "body": {}
}

// Response
{
    "result": {},
    "cmd":"ping"
}
```


### 查询交易对
* GET https://api.coinpark.cc/v1/mdata?cmd=pairList
* POST https://api.coinpark.cc/v1/mdata
```
请求参数：
cmd: "api/pairList"
body: {
}

返回结果：
{
    "result":[
        {"id":1,"pair":"BIX_BTC"},
        {"id":2,"pair":"CP_BTC"},
        ...
    ],
    "cmd":"api/pairList"
}
```
### 查询k线
* GET https://api.coinpark.cc/v1/mdata?cmd=kline&pair=BIX_BTC&period=1min&size=10
* POST https://api.coinpark.cc/v1/mdata

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string | 交易对    |       | BIX_BTC, ETH_BTC, ... |
| period     | true  | string | k线周期    |       | '1min', '3min', '5min', '15min', '30min', '1hour', '2hour', '4hour', '6hour', '12hour', 'day', 'week' |
| size     | false  | integer | 数量   |   1000    | 1-1000 |

POST请求方法：api/kline

返回结果说明
```
{
    "result":[
        {
            "time":1512660420000, // 时间戳
            "open":"0.00586568",  // 开盘价
            "high":"0.00586568",  // 最高价
            "low":"0.00586568",   // 最低价
            "close":"0.00586568", // 收盘价
            "vol":"0"             // 成交量
        },
        {
            "time":1512660480000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"10"
        }
    ],
    "cmd":"api/kline"
}
```
示例
```
// Request
{
    "cmd": "api/kline"
    "body": {
        "pair": "BIX_BTC",
        "period": "1min",
        "size": 10
    }
}

// Response
{
    "result":[
        {
            "time":1512660420000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"0"
        },
        {
            "time":1512660480000,
            "open":"0.00586568",
            "high":"0.00586568",
            "low":"0.00586568",
            "close":"0.00586568",
            "vol":"10"
        }
    ],
    "cmd":"api/kline"
}
```
### 查询全币种市场行情
* GET https://api.coinpark.cc/v1/mdata?cmd=marketAll
* POST https://api.coinpark.cc/v1/mdata

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |

POST请求方法：api/marketAll

返回结果说明
```
{
    "result":{
        "id":4,
        "coin_symbol":"BIX",            //交易币种
        "currency_symbol":"BTC",        //定价币种
        "last":"0.00002704",            //24h最新价
        "high":"0.00003480",            //24h最高价
        "low":"0.00001951",             //24h最低价
        "change":"+0.00000715",         //24h涨跌
        "percent":"+35.95%",            //24h涨跌幅
        "vol24H":"641954",              //24h成交量
        "amount":"16.55",               //24h成交额
        "last_cny":"1.84",              //最新价折算cny
        "high_cny":"2.37",
        "low_cny":"1.33",
        "last_usd":"0.27",              //最新价折算usd
        "high_usd":"0.35",
        "low_usd":"0.19"
    },
    "cmd":"api/marketAll"
}
```
示例
```
// Request
{
    "cmd": "api/marketAll"
    "body": {}
}

// Response
{
    "result":[
        {
            "id":4,
            "coin_symbol":"BIX",
            "currency_symbol":"BTC",
            "last":"0.00002704",
            "high":"0.00003480",
            "low":"0.00001951",
            "change":"+0.00000715",
            "percent":"+35.95%",
            "vol24H":"641954",
            "amount":"16.55",
            "last_cny":"1.84",
            "high_cny":"2.37",
            "low_cny":"1.33",
            "last_usd":"0.27",
            "high_usd":"0.35",
            "low_usd":"0.19"
        },
        {
            "id":5,
            "coin_symbol":"ETH",
            "currency_symbol":"BTC",
            "last":"0.04341296",
            "high":"0.04884176",
            "low":"0.04321405",
            "change":"-0.00047878",
            "percent":"-1.09%",
            "vol24H":"86",
            "amount":"3.77",
            "last_cny":"2950.87",
            "high_cny":"3319.88",
            "low_cny":"2937.35",
            "last_usd":"432.60",
            "high_usd":"486.70",
            "low_usd":"430.62"
        }
    ],
    "cmd":"api/marketAll"
}
```

### 查询单币种市场行情
* GET https://api.coinpark.cc/v1/mdata?cmd=market&pair=BIX_BTC
* POST https://api.coinpark.cc/v1/mdata
请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string | 交易对    |       | BIX_BTC, ETH_BTC, ... |


POST请求方法：api/market

返回结果说明
```
{
    "result":{
        "id":4,
        "coin_symbol":"BIX",            //交易币种
        "currency_symbol":"BTC",        //定价币种
        "last":"0.00002704",            //24h最新价
        "high":"0.00003480",            //24h最高价
        "low":"0.00001951",             //24h最低价
        "change":"+0.00000715",         //24h涨跌
        "percent":"+35.95%",            //24h涨跌幅
        "vol24H":"641954",              //24h成交量
        "amount":"16.55",               //24h成交额
        "last_cny":"1.84",              //最新价折算cny
        "high_cny":"2.37",
        "low_cny":"1.33",
        "last_usd":"0.27",              //最新价折算usd
        "high_usd":"0.35",
        "low_usd":"0.19"
    },
    "cmd":"api/market"
}
```
示例
```
// Request
{
    "cmd": "api/market"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":[
        {
            "id":4,
            "coin_symbol":"BIX",
            "currency_symbol":"BTC",
            "last":"0.00002704",
            "high":"0.00003480",
            "low":"0.00001951",
            "change":"+0.00000715",
            "percent":"+35.95%",
            "vol24H":"641954",
            "amount":"16.55",
            "last_cny":"1.84",
            "high_cny":"2.37",
            "low_cny":"1.33",
            "last_usd":"0.27",
            "high_usd":"0.35",
            "low_usd":"0.19"
        }
    ],
    "cmd":"api/market"
}
```
### 查询市场深度
* GET https://api.coinpark.cc/v1/mdata?cmd=depth&pair=BIX_BTC&size=10
* POST https://api.coinpark.cc/v1/mdata

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string | 交易对    |       | BIX_BTC, ETH_BTC, ... |
| size     | false  | integer | 数量   |   200    | 1-200 |


POST请求方法：api/depth

返回结果说明
```
{
    "result":{
        "pair":"BIX_BTC",
        "update_time":1510983122681,
        "asks":[                            //卖方深度
            {
                "price":"0.008654",         //挂单价格
                "volume":"200.9123"         //挂单数量
            }
        ],
        "bids":[                            //买方深度
            {
                "price":"0.008596",         //挂单价格
                "volume":"18.54306495"      //挂单数量
            },
            {
                "price":"0.00859289",
                "volume":"40.13567123"
            }
        ]
    },
    "cmd":"api/depth"
}
```
示例
```
// Request
{
    "cmd": "api/depth"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":{
        "pair":"BIX_BTC",
        "update_time":1510983122681,
        "asks":[                            //卖方深度
            {
                "price":"0.008654",         //挂单价格
                "volume":"200.9123"         //挂单数量
            }
        ],
        "bids":[                            //买方深度
            {
                "price":"0.008596",         //挂单价格
                "volume":"18.54306495"      //挂单数量
            },
            {
                "price":"0.00859289",
                "volume":"40.13567123"
            }
        ]
    },
    "cmd":"api/depth"
}
```
### 查询成交记录
* GET https://api.coinpark.cc/v1/mdata?cmd=deals&pair=BIX_BTC&size=10
* POST https://api.coinpark.cc/v1/mdata
请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string | 交易对    |       | BIX_BTC, ETH_BTC, ... |
| size     | false  | integer | 数量   |   200    | 1-200 |


POST请求方法：api/deals

返回结果说明
```
{
    "result":[
        {
            "pair":"LTC_BTC",
            "price":"0.008601",                 //成交价格
            "amount":"24.12584739",             //成交数量
            "time":"1512721748000",             //成交时间
            "side":2                            //taker成交方向，1-买，2-卖
        },
        {
            "pair":"LTC_BTC",
            "price":"0.008611",                 //成交价格
            "amount":"24.23584739",             //成交数量
            "time":"1512721748000",             //成交时间
            "side":2                            //taker成交方向，1-买，2-卖
        }
    ],
    "cmd":"api/deals"
}
```
示例
```
// Request
{
    "cmd": "api/deals"
    "body": {
        "pair": "LTC_BTC"
    }
}

// Response
{
    "result":[
        {
            "pair":"LTC_BTC",
            "price":"0.008601",                 //成交价格
            "amount":"24.12584739",             //成交数量
            "time":"1512721748000",             //成交时间
            "side":2                            //taker成交方向，1-买，2-卖
        },
        {
            "pair":"LTC_BTC",
            "price":"0.008611",                 //成交价格
            "amount":"24.23584739",             //成交数量
            "time":"1512721748000",             //成交时间
            "side":2                            //taker成交方向，1-买，2-卖
        }
    ],
    "cmd":"api/deals"
}
```
### 查询市场ticker
* GET https://api.coinpark.cc/v1/mdata?cmd=ticker&pair=BIX_BTC
* POST https://api.coinpark.cc/v1/mdata

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string | 交易对    |       | BIX_BTC, ETH_BTC, ... |

POST请求方法：api/ticker

返回结果说明
```
{
    "result":{
        "pair":"BIX_BTC",           //交易对
        "buy":"0.00582132",         //最新买一价
        "buy_amount":"1",           //买一量
        "high":"0.00778847",        //24h最高价
        "last":"0.00582156",        //最新成交价
        "low":"0.00540611",         //24h最低价
        "sell":"0.00582152",        //最新卖一价
        "sell_amount":"1",           //卖一量
        "timestamp":1510983122665,  //时间戳
        "vol":"70.50811953"         //24h成交量
        "percent":"+10.02%"         //24h涨跌幅
        "last_cny":"621.53",        //最新成交价，cny计价
        "last_usd":"93.93"          //最新成交价，usd计价
    },
    "cmd":"api/ticker"
}
```
示例
```
// Request
{
    "cmd": "api/ticker"
    "body": {
        "pair": "BIX_BTC"
    }
}

// Response
{
    "result":{
        "pair":"BIX_BTC",           //交易对
        "buy":"0.00582132",         //最新买一价
        "buy_amount":"1",           //买一量
        "high":"0.00778847",        //24h最高价
        "last":"0.00582156",        //最新成交价
        "low":"0.00540611",         //24h最低价
        "sell":"0.00582152",        //最新卖一价
        "sell_amount":"1",           //卖一量
        "timestamp":1510983122665,  //时间戳
        "vol":"70.50811953"         //24h成交量
        "percent":"+10.02%"         //24h涨跌幅
        "last_cny":"621.53",        //最新成交价，cny计价
        "last_usd":"93.93"          //最新成交价，usd计价
    },
    "cmd":"api/ticker"
}
```
### 下单限制信息
* GET https://api.coinpark.cc/v1/orderpending?cmd=tradeLimit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |


返回结果说明
```
{
    "result":{
        "min_trade_price":{             //最小下单价格
            "default":"0.00000001",     //普通交易对最小下单价格限制0.00000001
            "USDT":"0.0001",            //USDT交易区最下下单价格限制0.0001，超过0.0001的小数部分会自动舍弃，适用于所有以USDT计价的交易对
            "DAI":"0.0001"              //DAI交易区最小下单价格限制0.0001，超过0.0001的小数部分会自动舍弃，适用于所有以DAI计价的交易对
        },
        "min_trade_amount":{            //最小下单数量
            "default":"0.0001"          //最小下单数量限制0.0001，超过0.0001的小数部分会自动舍弃，适用于所有交易对
        },
        "min_trade_money":{             //最小下单金额 (money = price * amount)
            "USDT":"1",                 //USDT交易区最小下单金额限制为1
            "DAI":"1",                  //DAI交易区最小下单金额限制为1，以此类推
            "GUSD":"1",
            "BIX":"3",
            "BTC":"0.0002",
            "ETH":"0.005"
        }
    },
    "cmd":"tradeLimit"
}
```

## 用户资产信息(需要apikey)
### 币币账户资产
POST https://api.coinpark.cc/v1/transfer

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| select     | false  | integer |  是否查询资产明细   |       | 不传-各币种总资产合计，1-请求所有币种资产明细 |

POST请求方法 transfer/assets


返回结果说明
```
{
    "result":{
        "total_btc":"107.71371658",             //各币种资产总和，btc计价
        "total_cny":"5587362.53",               //各币种资产总和，cny计价
        "total_usd":"4000.30",                  //各币种资产总和，usd计价
        "assets_list":[                         //币种资产明细，没有返回 []
            {
                "coin_symbol":"BTC",
                "balance":"102.31666784",       //可用
                "freeze":"0.01800000",          //冻结
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"ETH",
                "balance":"100.00000000",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"LTC",
                "balance":"125.34853787",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"BIX",
                "balance":"712.79411732",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            }
        ]
    },
    "cmd":"transfer/assets"
}
```
示例
```
// Request
{
    "cmd": "transfer/assets"
    "body": {
        "select": 1
    }
}

// Response
{
    "result":{
        "total_btc":"107.71371658",             //各币种资产总和，btc计价
        "total_cny":"5587362.53",               //各币种资产总和，cny计价
        "total_usd":"4000.30",                  //各币种资产总和，usd计价
        "assets_list":[                         //币种资产明细，没有返回 []
            {
                "coin_symbol":"BTC",
                "balance":"102.31666784",       //可用
                "freeze":"0.01800000",          //冻结
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"ETH",
                "balance":"100.00000000",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"LTC",
                "balance":"125.34853787",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            },
            {
                "coin_symbol":"BIX",
                "balance":"712.79411732",
                "freeze":"0.00000000",
                "BTCValue":"1100.35043000",     //btc估值
                "CNYValue":"59448654.69",       //cny估值
                "USDValue":"8945419.86",        //usd估值
            }
        ]
    },
    "cmd":"transfer/assets"
}
```

### 充值
POST https://api.coinpark.cc/v1/transfer


请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  充值币种   |       |  BIX, BTC, ...        |


POST请求方法：transfer/transferIn

返回结果说明
```
{
    "result":"xxxxxxxxxxxxxxxxx", //充值地址
    "cmd":"transfer/transferIn"
}
```
示例
```
// Request
{
    "cmd": "transfer/transferIn"
    "body":{
        "coin_symbol":"BIX"
    }
}

// Response
{
    "result":"xxxxxxxxxxxxxxxxx", //充值地址
    "cmd":"transfer/transferIn"
}
```

### 查询充值记录
POST https://api.coinpark.cc/v1/transfer


请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| filter_type     | false  | integer |  充值记录筛选   |    0   |   0-全部，1-充值进行中，2-充值到账，3-充值失败       |
| coin_symbol     | false  | string |  充值币种   |       |  BIX, ETH, ...        |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |

POST请求方法：transfer/transferInList

返回结果说明
```
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",                        // 充值币种
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // 充值地址
                "amount":"1.00000000",                      // 充值数量
                "confirmCount":"15",                        // 充值确认数
                "createdAt":1540641511000,
                "status":2                                 // 充值状态,  1-充值进行中，2-充值到账，3-充值失败
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "confirmCount":"15",
                "createdAt":1540622460000,
                "status":2
            }
        ]
    },
    "cmd":"transfer/transferInList"
}
```
示例
```
// Request
{
    "cmd": "transfer/transferInList"
    "body": {
        "filter_type": 0,
        "page": 1,
        "size": 10,
    }
}

// Response
{
    "result":{
        "count":2,
        "page":1,
        "items":[
            {
                "coin_symbol":"ETH",                        // 充值币种
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // 充值地址
                "amount":"1.00000000",                      // 充值数量
                "confirmCount":"15",                        // 充值确认数
                "createdAt":1540641511000,
                "status":2                                 // 充值状态,  1-充值进行中，2-充值到账，3-充值失败
            },
            {
                "coin_symbol":"BIX",
                "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",
                "amount":"1.00000000",
                "confirmCount":"15",
                "createdAt":1540622460000,
                "status":2
            }
        ]
    },
    "cmd":"transfer/transferInList"
}
```

### 提现信息
POST https://api.coinpark.cc/v1/transfer

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| id     | true  | integer |  提现id   |       |   |

POST请求方法：transfer/withdrawInfo

返回结果说明
```
{
    "result":{
      	"id":228,
        "createdAt": 1512756997000,
        "coin_symbol":"LTC",                        // 币种
        "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // 提现地址
        "status":3,                                 // 状态,  -2：审核不通过；-1: 用户撤销；0:待审核; 1:审核通过（待发币）;  2: 发币中； 3：发币完成'
        "amount":"1.00000000",                      // 数量
        "fee":0.1                                   // 手续费
    },
    "cmd":"transfer/withdrawInfo"
}
```
示例
```
// Request
{
    "cmd": "transfer/withdrawInfo"
    "body": {
        "id": 228
    }
}

// Response
{
    "result":{
      	"id":228,
        "createdAt": 1512756997000,
        "coin_symbol":"LTC",                        // 币种
        "to_address":"xxxxxxxxxxxxxxxxxxxxxxxxxx",  // 提现地址
        "status":3,                                 // 状态,  -2：审核不通过；-1: 用户撤销；0:待审核; 1:审核通过（待发币）;  2: 发币中； 3：发币完成'
        "amount":"1.00000000",                      // 数量
        "fee":0.1                                   // 手续费
    },
    "cmd":"transfer/withdrawInfo"
}
```


## 交易(需要apikey)
### 下单
POST https://api.coinpark.cc/v2/orderpending


请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |
| order_type     | true  | integer |  交易类型   |       |  2-限价单        |
| order_side     | true  | integer |  交易方向   |       |  1-买，2-卖        |
| price     | true  | double |  委托价格   |       | 最小值 0.00000001         |
| amount     | true  | double |  委托数量   |       | 最小值 0.0001         |


POST请求方法：orderpending/trade

返回结果说明
```
{
    "result": 34,     //返回委托单id
    "index": 12345,   //用户自定义随机数
    "cmd":"orderpending/trade"
}
```
示例
```
// Request
{
    "cmd": "orderpending/trade",
    "index": 12345,                  //随机数，批量时唯一标识某个cmd
    "body": {
        "pair": "BIX_BTC",           //交易对, BIX_BTC, BIX_ETH, ...
        "account_type": 0,           //账户类型，0-币币账户
        "order_type": 2,             //交易类型，2-限价单
        "order_side": 1,             //交易方向，1-买，2-卖
        "price": 0.00032,            //委托价格
        "amount": 1000               //委托数量
    }
}

// Response
{
    "result": "100055558128036",     //返回委托单id
    "index": 12345,   //用户自定义随机数
    "cmd":"orderpending/trade"
}
```

### 撤单
POST https://api.coinpark.cc/v2/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| orders_id     | true  | string |  委托单id   |       |   |

POST请求方法：orderpending/cancelTrade

返回结果说明
```
{
    "result":"OK", //注意：该结果只表示服务器接收到撤单请求，撤销结果可查询订单记录
    "index": 12345,   //用户自定义随机数
    "cmd":"orderpending/cancelTrade"
}
```
示例
```
// Request
{
    "cmd": "orderpending/cancelTrade",
    "index": 12345,                  //随机数，批量时唯一标识某个cmd
    "body": {
        "orders_id": "8588285380268971"               //委托单id
    }
}

// Response
{
    "result":"OK",
    "index": 12345,   //用户自定义随机数
    "cmd":"orderpending/cancelTrade"
}
```

### 当前委托
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       |  BTC, USDT, ...        |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/orderPendingList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //账户类型 0-币币账户
                "coin_symbol":"LTC",                    //交易币种
                "currency_symbol":"BTC",                //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_amount":"0.00000000",             //已成交数量
                "deal_percent":"0.00%",                 //成交百分比
                "unexecuted":"0.00000000",              //未成交数量
                "status":1                              //状态，-1 失败 0或1-待成交，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/orderPendingList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //账户类型 0-币币账户
                "coin_symbol":"LTC",                    //交易币种
                "currency_symbol":"BTC",                //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_amount":"0.00000000",             //已成交数量
                "deal_percent":"0.00%",                 //成交百分比
                "unexecuted":"0.00000000",              //未成交数量
                "status":1                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```

### 历史委托
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       |  BTC, USDT, ...        |
| hide_cancel     | false  | integer |  隐藏已撤销订单   |       |  0-不隐藏，1-隐藏    |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/pendingHistoryList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //账户类型 0-币币账户
                "coin_symbol":"LTC",                    //交易币种
                "currency_symbol":"BTC",                //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_price":"0.00900000",              //成交均价
                "deal_amount":"1.00000000",             //已成交数量
                "deal_money":"0.00900000",              //已成交金额
                "deal_percent":"100%",                  //成交百分比
                "status":3                              //状态，-1 失败 0或1-待成交,，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/pendingHistoryList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":159,
                "createdAt": 1512756997000,
                "account_type":0,                       //账户类型 0-币币账户
                "coin_symbol":"LTC",                    //交易币种
                "currency_symbol":"BTC",                //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_price":"0.00900000",              //成交均价
                "deal_amount":"1.00000000",             //已成交数量
                "deal_money":"0.00900000",              //已成交金额
                "deal_percent":"100%",                  //成交百分比
                "status":3                              //状态，-1 失败 0或1-待成交,2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```

### 成交记录
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| id     | true  | string |  委托单id   |       |      |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |


POST请求方法：orderpending/orderDetail

返回结果说明
```
{
    "result":{
        "sum":"0.00588746",                 // 成交总额
        "orderList":[
            {
                "id":"2251799813844119243",   // 成交记录ID
                "createdAt":1561007144000,    // 成交时间
                "account_type":0,             // 币币账户
                "coin_symbol":"KAT",          // 交易币种
                "currency_symbol":"ETH",      // 定价币种
                "order_side":2,               //交易方向，1-买，2-卖
                "order_type":2,               //订单类型，1-市价单，2-限价单 
                "price":"0.00001183",         //成交价格
                "amount":"497.6722",          //成交数量
                "money":"0.00588746",         //成交额
                "fee":"0.00000000",           //手续费
                "pay_bix":0,                  //bix抵扣 0 未开启 1 开启
                "fee_symbol":"ETH",           //手续费币种
                "relay_id":"11221615825364891" //关联订单id
            }
        ]
    },
    "cmd":"orderpending/orderDetail"
}
```
示例
```
// Request
{
    "cmd": "orderpending/orderDetail",
    "body": {
        "id": "11221615825364891"
    }
}

// Response
{
    "result":{
        "sum":"0.00588746",                 // 成交总额
        "orderList":[
            {
                "id":"2251799813844119243",   // 成交记录ID
                "createdAt":1561007144000,    // 成交时间
                "account_type":0,             // 币币账户
                "coin_symbol":"KAT",          // 交易币种
                "currency_symbol":"ETH",      // 定价币种
                "order_side":2,               //交易方向，1-买，2-卖
                "order_type":2,               //订单类型，1-市价单，2-限价单 
                "price":"0.00001183",         //成交价格
                "amount":"497.6722",          //成交数量
                "money":"0.00588746",         //成交额
                "fee":"0.00000000",           //手续费
                "pay_bix":0,                  //bix抵扣 0 未开启 1 开启
                "fee_symbol":"ETH",           //手续费币种
                "relay_id":"11221615825364891", //关联订单id
            }
        ]
    },
    "cmd":"orderpending/orderDetail"
}
```

### 委托单详情
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| id     | true  | string |  委托单id   |       |      |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |


POST请求方法：orderpending/order

返回结果说明
```
{
    "result":{
        "id":"100055558128036",
         "createdAt": 1512756997000,
         "account_type":0,                       //账户类型 0-币币账户
         "pair":"LTC_BTC",                       //交易对
         "coin_symbol":"LTC",                    //交易币种
         "currency_symbol":"BTC",                //定价币种
         "order_side":2,                         //交易方向，1-买，2-卖
         "order_type":2,                         //订单类型，2-限价单
         "price":"0.00900000",                   //委托价格，市价单是0
         "amount":"1.00000000",                  //委托数量，市价买单是0
         "money":"0.00900000",                   //委托金额，市价卖单是0
         "deal_amount":"0.00000000",             //已成交数量
         "deal_percent":"0.00%",                 //成交百分比
         "unexecuted":"0.00000000",              //未成交数量
         "status":1                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
    },
    "cmd":"orderpending/order"
}
```
示例
```
// Request
{
    "cmd": "orderpending/order",
    "body": {
        "id": "100055558128036"
    }
}

// Response
{
    "result":{
        "id":"100055558128036",
         "createdAt": 1512756997000,
         "account_type":0,                       //账户类型 0-币币账户
         "pair":"LTC_BTC",                       //交易对
         "coin_symbol":"LTC",                    //交易币种
         "currency_symbol":"BTC",                //定价币种
         "order_side":2,                         //交易方向，1-买，2-卖
         "order_type":2,                         //订单类型，2-限价单
         "price":"0.00900000",                   //委托价格，市价单是0
         "amount":"1.00000000",                  //委托数量，市价买单是0
         "money":"0.00900000",                   //委托金额，市价卖单是0
         "deal_amount":"0.00000000",             //已成交数量
         "deal_percent":"0.00%",                 //成交百分比
         "unexecuted":"0.00000000",              //未成交数量
         "status":1                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
    },
    "cmd":"orderpending/order"
}
```

### 成交明细
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  0-币币账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       |  BTC, USDT, ...        |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/orderHistoryList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,               //当前第几页
        "items":[               //记录明细
            {
                "id":"100055558128033",
                "createdAt": 1512756997000,
                "account_type":0,                           //账户类型 0-币币账户
                "coin_symbol":"LTC",                        //交易币种
                "currency_symbol":"BTC",                    //定价币种
                "order_side":2,                             //交易方向，1-买，2-卖
                "order_type":2,                             //订单类型，2-限价单
                "price":"0.00886500",                       //成交价格
                "amount":"1.00000000",                      //成交量
                "money":"0.00886500",                       //成交额，单位是定价币种
                "fee":0                                     //手续费
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/orderHistoryList",
    "body": {
        "account_type": 0,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "LTC",
        "currency_symbol": "BTC"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,               //当前第几页
        "items":[               //记录明细
            {
                "id":"100055558128033",
                "createdAt": 1512756997000,
                "account_type":0,                           //账户类型 0-币币账户
                "coin_symbol":"LTC",                        //交易币种
                "currency_symbol":"BTC",                    //定价币种
                "order_side":2,                             //交易方向，1-买，2-卖
                "order_type":2,                             //订单类型，2-限价单
                "price":"0.00886500",                       //成交价格
                "amount":"1.00000000",                      //成交量
                "money":"0.00886500",                       //成交额，单位是定价币种
                "fee":0                                     //手续费
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```

# 信用交易
## 放款(需要apikey)

### 发布预定放贷信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |
| amount     | true  | double |  放款数量   |       |          |
| interest_rate     | true  | double |  放款利率   |       |      |
| is_insurance     | true  | integer |  是否开启保险   |       |  0或1    |
| force     | true  | integer |     |       |   1   |


POST请求方法：lendOrderbook/publish

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"lendOrderbook/publish",
    "body":{
        "coin_symbol":"EOS",
        "amount":"5",
        "interest_rate":0.001,
        "is_insurance":1,
        "force":1
    }
}

// Response
{
    "result":"操作成功",
    "cmd":"lendOrderbook/publish"
}

```

### 撤销预定放贷信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| orderbook_id     | true  | integer |  订单id   |       |      |


POST请求方法：lendOrderbook/cancel

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"lendOrderbook/cancel",
    "body":{
        "orderbook_id":9064
    }
}

// Response
{
    "result":"操作成功",
    "cmd":"lendOrderbook/cancel"
}

```
### 获取自己的预定放贷信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |
| status     | true  | integer或integerArray |  订单状态   |       |  0未成交, 1部分成交, 2已完成    |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：lendOrderbook/get

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"lendOrderbook/get",
    "body":{
        "page":1,
        "status":[
            0,
            1
        ],
        "coin_symbol":"EOS",
        "size":50
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":1,
                "user_id":10000000,
                "coin_id":61,
                "coin_symbol":"EOS",
                "amount":5, // 待成交数量
                "amount_finish":0, // 已成交数量
                "interest_rate":0.001, // 利率
                "period":7,
                "expireAt":"2018-12-29T10:59:18.000Z", 
                "status":0,
                "createdAt":"2018-12-22T10:59:18.000Z" 
            }
        ],
        "validSymbols":[
            "EOS"
        ]
    },
    "cmd":"lendOrderbook/get"
}

```
### 获取自己的放贷信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_id     | true  | integer |  交易币种id   |       |  USDT, EOS, ...        |
| status     | true  | integer或integerArray |  订单状态   |       |  0待收款, 1部分收款, 2已全部收款    |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：lendOrder/get

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"lendOrder/get",
    "body":{
        "page":1,
        "status":[
            0,
            1
        ],
        "coin_symbol":"EOS",
        "size":1
    }
}

// Response

```

### 获取自己的放贷资产信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |

POST请求方法：transferAssets/lendAssets

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"transferAssets/lendAssets",
    "body":{
        "coin_symbol":"EOS"
    }
}

// Response
{
    "result":{
        "balance":"1.52319980", // 可用余额
        "lend":"0.00000000", // 待收贷款数量
        "lend_book":"0.00000000", // 预订贷款数量
        "interest":"0.00000000", // 待收利息
        "lend_receipt":"1.44000000", // 已收贷款数量
        "interest_receipt":"0.16115200" // 已收利息
    },
    "cmd":"transferAssets/lendAssets"
}

```

## 借款(需要apikey)
### 发起借贷
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |
| pair     | true  | string |  交易对   |       |  BTC_USDT, ETH_USDT, ...        |
| amount     | false  | double |  借款数量   |       |          |
| interest_rate     | true  | double |  借款利率   |       |      |


POST请求方法：borrowOrder/book

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"borrowOrder/book",
    "body":{
        "interest_rate":0.0001,
        "amount":"5",
        "coin_symbol":"EOS",
        "pair":"EOS_USDT"
    }
}

// Response
{
    "result":"操作成功",
    "cmd":"borrowOrder/book"
}

```

### 取消借贷
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| order_id     | true  | integer |  订单id   |       |      |


POST请求方法：borrowOrder/cancel

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"borrowOrder/cancel",
    "body":{
        "order_id":2809
    }
}

// Response
{
    "result":"操作成功",
    "cmd":"borrowOrder/cancel"
}

```

### 还款
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| order_id     | true  | integer |  借款单id   |       |          |
| amount     | true  | double |  还款数量   |       |      |

POST请求方法：borrowOrder/refund

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"borrowOrder/refund",
    "body":{
        "order_id":1,
        "amount":"5.0036"
    }
}

// Response
{
    "result":"操作成功",
    "cmd":"borrowOrder/refund"
}

```

### 获取自己的借贷信息
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |
| pair     | true  | string |  交易对   |       |  BTC_USDT, ETH_USDT, ...        |
| status     | true  | integer或integerArray |  订单状态   |       |  0未成交, 1借款成功, 2部分还款, 3-6已完成    |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：borrowOrder/get

返回结果说明
```
 0未成交, 1借款成功, 2部分还款, 3-6已完成
```
示例
```
// Request
{
    "cmd":"borrowOrder/get",
    "body":{
        "page":1,
        "status":[
            1,
            2
        ],
        "size":1,
        "pair":"EOS_USDT"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":1,
                "user_id":1000,
                "coin_id":61,
                "coin_symbol":"EOS",
                "pair":"EOS_USDT",
                "amount":"5", //待还款数量
                "amount_refund":0, //已还款数量
                "interest_rate":0.0001,
                "interest":0, //待还手续费
                "interest_refund":0, //已还手续费
                "period":7,
                "expireAt":"2018-12-22T11:09:22.000Z", // 到期还款时间
                "status":0,
                "createdAt":"2018-12-22T11:09:22.000Z"
            }
        ],
        "validSymbols":[
            {
                "coin_symbol":"EOS",
                "pair":"EOS_USDT"
            }
        ]
    },
    "cmd":"borrowOrder/get"
}

```

### 获取信用交易深度
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  USDT, EOS, ...        |
| pair     | true  | string |  交易对   |       |  BTC_USDT, ETH_USDT, ...        |

POST请求方法：borrowDepth/get

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"borrowDepth/get",
    "body":{
        "coin_symbol":"EOS",
        "pair":"EOS_USDT"
    }
}

// Response
{
    "result":{
        "lend":[ // 放款深度
            {
                "interest_rate":"0.07", //放款利率
                "total":"5.20000000", // 放款数量
                "number":1
            },
            {
                "interest_rate":"0.08",
                "total":"21657.73800000",
                "number":19
            }
        ],
        "borrow":[// 借款深度
            {
                "interest_rate":"0.01", // 借款利率
                "total":"5.00000000", // 借款数量
                "number":1
            }
        ],
        "history":[// 成交历史
            {
                "interest_rate":0.0008, 
                "amount":"26.480", 
                "createdAt":"2018-12-19T22:05:21.000Z"
            },
            {
                "interest_rate":0.0008,
                "amount":"6000.000",
                "createdAt":"2018-12-19T10:24:27.000Z"
            }
        ]
    },
    "cmd":"borrowDepth/get"
}

```

### 获取信用账户资产
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol     | true  | string |  交易币种   |       |  BTC, EOS, ...        |
| currency_symbol     | true  | string |  定价币种   |       |  USDT        |

POST请求方法：transferAssets/borrowAssets

返回结果说明
```

```
示例
```
// Request
{
    "cmd":"transferAssets/borrowAssets",
    "body":{
        "coin_symbol":"EOS",
        "currency_symbol":"USDT"
    }
}

// Response
{
    "result":{
        "pair":"EOS_USDT",
        "currency_deposit":"13.02329860", 
        "currency_borrow":"0.00000000",
        "currency_can_borrow":"13.0232986",
        "currency_borrow_book":"13.0232986",
        "margin_radio":"-1", // 保证金率 -1代表无限大
        "leverage_ratio":3,
        "force_price":"0",
        "bust_price":"0",
        "items":[
            {
                "coin_symbol":"EOS",
                "coin_id":61,
                "balance":"5", // 可用余额
                "freeze":"0", // 余额冻结
                "borrow":"0", // 借款数量
                "can_transfer_credit":"0",
                "can_transfer_main":"1.52319980",
                "can_borrow":"5", // 可借数量
                "borrow_book":"5.00000000", // 预订借款数量
                "force_price":"0", // 强平价格
                "bust_price":"0", 
                "price":"2.60465972",
                "interest":"0.00000000", // 待还利息
                "total":"5.00000000" // 总额
            },
            {
                "coin_symbol":"USDT",
                "coin_id":60,
                "balance":"0",
                "freeze":"0",
                "borrow":"0",
                "can_transfer_credit":"0",
                "can_transfer_main":"0.00974689",
                "can_borrow":"13.0232986",
                "borrow_book":"0",
                "force_price":"0",
                "bust_price":"0",
                "price":"1",
                "interest":"0",
                "total":"0.00000000"
            }
        ]
    },
    "cmd":"transferAssets/borrowAssets"
}

```


## 交易(需要apikey)
### 下单
POST https://api.coinpark.cc/v1/credit


请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | true  | string |  交易对   |       |   BTC_USDT, ETH_USDT,       |
| account_type     | true  | integer |  账户类型   |       |  1-信用账户        |
| order_type     | true  | integer |  交易类型   |       |  2-限价单        |
| order_side     | true  | integer |  交易方向   |       |  1-买，2-卖        |
| price     | true  | double |  委托价格   |       | 最小值 0.00000001         |
| amount     | true  | double |  委托数量   |       | 最小值 0.0001         |

POST请求方法：trade/trade

返回结果说明
```
{
    "id":"4631142976192513",                // 订单ID
    "createdAt": 1512756997000,
    "account_type":0,                       //账户类型 1-信用账户
    "coin_symbol":"LTC",                    //交易币种
    "currency_symbol":"BTC",                //定价币种
    "order_side":2,                         //交易方向，1-买，2-卖
    "order_type":2,                         //订单类型，2-限价单
    "price":"0.00900000",                   //委托价格，市价单是0
    "amount":"1.00000000",                  //委托数量，市价买单是0
    "money":"0.00900000",                   //委托金额，市价卖单是0
    "deal_amount":"0.00000000",             //已成交数量
    "deal_percent":"0.00%",                 //成交百分比
    "unexecuted":"0.00000000",              //未成交数量
    "status":1                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
}
```
示例
```
// Request
[
    {
        "cmd":"trade/trade",
        "body":{
            "account_type":1,           //账户类型, 1-信用账户
            "pair":"EOS_USDT",          //交易对, EOS_USDT,BTC_USDT,..
            "order_type":2,             //交易类型, 2-限价单
            "order_side":1,             //交易方向，1-买，2卖
            "price":"4.8099",           //委托价格
            "amount":"1.0395",          //委托数量
        }
    }
]

// Response
{
    
    "id":"4631142976192513",         //订单号
    "account_type":1,                //账户类型, 1-信用账户
    "pair":"EOS_USDT",               //交易对, EOS_USDT,BTC_USDT,..
    "order_side":1,                  //交易方向，1-买，2卖
    "order_type":2,                  //交易类型, 2-限价单
    "price":4.8099,                  //委托价格
    "amount":1.0395,                 //委托数量
    "money":4.99989105,              //委托金额
    "status":1,                      // 0,1- 待成交，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
    "updatedAt":1558601946687,
    "createdAt":1558601946687
}
```



### 撤单
POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| orders_id     | true  | string |  委托单id   |       |   |

POST请求方法：trade/cancel

返回结果说明
```
{
    "result":"撤销中",
    "index": 12345,   //用户自定义随机数
    "cmd":"trade/cancel"
}
```
示例
```
// Request
{
    "cmd": "trade/cancel",
    "body": {
        "orders_id": "4631142976192513"               //委托单id
    }
}

// Response
{
    "result":"ok",
    "cmd":"trade/cancel"
}
```


### 当前委托
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  1-信用账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  BIX, EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       |  BTC, USDT, ...        |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/orderPendingList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                       //账户类型 1-信用账户
                "coin_symbol":"EOS",                    //交易币种
                "currency_symbol":"USDT",               //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_amount":"0.00000000",             //已成交数量
                "deal_percent":"0.00%",                 //成交百分比
                "unexecuted":"0.00000000",              //未成交数量
                "status":1                              //状态，1-待成交，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/orderPendingList",
    "body": {
        "account_type": 1,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "EOS",
        "currency_symbol": "USDT"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                       //账户类型 1-信用账户
                "coin_symbol":"EOS",                    //交易币种
                "currency_symbol":"USDT",               //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_amount":"0.00000000",             //已成交数量
                "deal_percent":"0.00%",                 //成交百分比
                "unexecuted":"0.00000000",              //未成交数量
                "status":1                              //状态，1-待成交，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/orderPendingList"
}
```

### 历史委托
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   BIX_BTC, ETH_BTC, ...       |
| account_type     | true  | integer |  账户类型   |       |  1-信用账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       | USDT, ...        |
| hide_cancel     | false  | integer |  隐藏已撤销订单   |       |  0-不隐藏，1-隐藏    |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/pendingHistoryList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                       //账户类型 1-信用账户
                "coin_symbol":"EOS",                    //交易币种
                "currency_symbol":"USDT",               //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_price":"0.00900000",              //成交均价
                "deal_amount":"1.00000000",             //已成交数量
                "deal_money":"0.00900000",              //已成交金额
                "deal_percent":"100%",                  //成交百分比
                "status":3                              //状态，1-待成交，2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/pendingHistoryList",
    "body": {
        "account_type": 1,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "EOS",
        "currency_symbol": "USDT"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,
        "items":[
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                       //账户类型 1-信用账户
                "coin_symbol":"EOS",                    //交易币种
                "currency_symbol":"USDT",               //定价币种
                "order_side":2,                         //交易方向，1-买，2-卖
                "order_type":2,                         //订单类型，2-限价单
                "price":"0.00900000",                   //委托价格，市价单是0
                "amount":"1.00000000",                  //委托数量，市价买单是0
                "money":"0.00900000",                   //委托金额，市价卖单是0
                "deal_price":"0.00900000",              //成交均价
                "deal_amount":"1.00000000",             //已成交数量
                "deal_money":"0.00900000",              //已成交金额
                "deal_percent":"100%",                  //成交百分比
                "status":3                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
            }
        ]
    },
    "cmd":"orderpending/pendingHistoryList"
}
```


### 委托单详情
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| id     | true  | string |  委托单id   |       |      |
| account_type     | true  | integer |  账户类型   |       |  1-信用账户        |


POST请求方法：orderpending/order

返回结果说明
```
{
    "result":{
        "id":"4631142976192513",
         "createdAt": 1512756997000,
         "account_type":1,                       //账户类型 1-信用账户
         "pair":"EOS_USDT",                      //交易对
         "coin_symbol":"EOS",                    //交易币种
         "currency_symbol":"USDT",               //定价币种
         "order_side":2,                         //交易方向，1-买，2-卖
         "order_type":2,                         //订单类型，2-限价单
         "price":"0.00900000",                   //委托价格，市价单是0
         "amount":"1.00000000",                  //委托数量，市价买单是0
         "money":"0.00900000",                   //委托金额，市价卖单是0
         "deal_amount":"0.00000000",             //已成交数量
         "deal_percent":"0.00%",                 //成交百分比
         "unexecuted":"0.00000000",              //未成交数量
         "status":1                              //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
    },
    "cmd":"orderpending/order"
}
```
示例
```
// Request
{
    "cmd": "orderpending/order",
    "body": {
        "id": "4631142976192513"
    }
}

// Response
{
    "result":{
        "id":"4631142976192513",
         "createdAt": 1512756997000,
         "account_type":1,                        //账户类型 1-信用账户
         "pair":"EOS_USDT",                       //交易对
         "coin_symbol":"EOS",                     //交易币种
         "currency_symbol":"USDT",                //定价币种
         "order_side":2,                          //交易方向，1-买，2-卖
         "order_type":2,                          //订单类型，2-限价单
         "price":"4",                             //委托价格，市价单是0
         "amount":"1",                            //委托数量，市价买单是0
         "money":"4",                             //委托金额，市价卖单是0
         "deal_amount":"0.00000000",              //已成交数量
         "unexecuted":"0.00000000",               //未成交数量
         "status":1                               //状态，-1 失败 0或1-待成交, 2-部分成交，3-完全成交，4-部分撤销，5-完全撤销，6-待撤销
    },
    "cmd":"orderpending/order"
}
```

### 成交明细
POST https://api.coinpark.cc/v1/orderpending

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| pair     | false  | string |  交易对   |       |   EOS_USDT, BTC_USDT, ...       |
| account_type     | true  | integer |  账户类型   |       |  1-信用账户        |
| order_side     | false  | integer |  交易方向   |       |  1-买，2-卖        |
| coin_symbol     | false  | string |  交易币种   |       |  EOS, ...        |
| currency_symbol     | false  | string |  定价币种   |       |  USDT        |
| page     | true  | integer |  第几页   |       |  从1开始    |
| size     | true  | integer |  每页数量   |       |  1-50    |


POST请求方法：orderpending/orderHistoryList

返回结果说明
```
{
    "result":{
        "count":1,
        "page":1,               //当前第几页
        "items":[               //记录明细
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                           //账户类型 1-信用账户
                "coin_symbol":"EOS",                        //交易币种
                "currency_symbol":"USDT",                   //定价币种
                "order_side":2,                             //交易方向，1-买，2-卖
                "order_type":2,                             //订单类型，2-限价单
                "price":"4",                                //成交价格
                "amount":"1.00000000",                      //成交量
                "money": "4",                               //成交额，单位是定价币种
                "fee":0                                     //手续费
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```
示例
```
// Request
{
    "cmd": "orderpending/orderHistoryList",
    "body": {
        "account_type": 1,
        "order_side": 2,
        "page": 1,
        "size": 10,
        "coin_symbol": "EOS",
        "currency_symbol": "USDT"
    }
}

// Response
{
    "result":{
        "count":1,
        "page":1,               //当前第几页
        "items":[               //记录明细
            {
                "id":"4631142976192513",
                "createdAt": 1512756997000,
                "account_type":1,                   //账户类型 1-信用账户
                "coin_symbol":"EOS",                //交易币种
                "currency_symbol":"USDT",           //定价币种
                "order_side":2,                     //交易方向，1-买，2-卖
                "order_type":2,                     //订单类型，2-限价单
                "price":"4",                        //成交价格
                "amount":"1",                       //成交量
                "money":"4",                        //成交额，单位是定价币种
                "fee":0                             //手续费
            }
        ]
    },
    "cmd":"orderpending/orderHistoryList"
}
```


# 资金划转
## 资产查询(需要apikey)
### 钱包账户
* POST https://api.coinpark.cc/v1/transfer

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| select     | false  | integer |  是否查询资产明细   |       | 不传-各币种总资产合计，1-请求所有币种资产明细 |

POST请求方法：transfer/mainAssets

返回结果说明
```
{
    "result":[
        {
            "result":{
                "total_btc":"0.00034073",                    //总资产折合当前BTC价值
                "total_cny":"18.44",                         //总资产折合当前RMB价值
                "total_usd":"2.66",                          //总资产折合当前USD价值
                "assets_list":[                              //资产明细列表
                    {
                        "coin_symbol":"BIX",                 //币种
                        "BTCValue":"0.00000000",             //折合BTC价值
                        "CNYValue":"0.00",                   //折合CNY价值
                        "USDValue":"0.00",                   //折合USD价值
                        "balance":"0.00005540",              //可用金额
                        "freeze":"0.00000000"                //冻结金额
                    },
                    ...
                ]
            },
            "cmd":"transfer/mainAssets"
        }
    ]
}
```

示例
```
// Request
{
    "cmd":"transfer/mainAssets",
    "body":{
        "select":1                  // 不传-各币种总资产合计，1-请求所有币种资产明细 |
    }
}
// Response 成功
{
    "result":[
        {
            "result":{
                "total_btc":"0.00034073",                    //总资产折合当前BTC价值
                "total_cny":"18.44",                         //总资产折合当前RMB价值
                "total_usd":"2.66",                          //总资产折合当前USD价值
                "assets_list":[                              //资产明细列表
                    {
                        "coin_symbol":"BIX",                 //币种
                        "BTCValue":"0.00000000",             //折合BTC价值
                        "CNYValue":"0.00",                   //折合CNY价值
                        "USDValue":"0.00",                   //折合USD价值
                        "balance":"0.00005540",              //可用金额
                        "freeze":"0.00000000"                //冻结金额
                    },
                    ...
                ]
            },
            "cmd":"transfer/mainAssets"
        }
    ]
}
```

### 信用账户资产
* POST https://api.coinpark.cc/v1/transfer

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| select     | false  | integer |  是否查询资产明细   |       | 不传-各币种总资产合计，1-请求所有币种资产明细 |

POST请求方法：transfer/creditAssets

返回结果说明
```
{
    "result":[
        {
            "result":{
                "total_btc":"0.00063800",          //总资产折合当前BTC价值
                "total_cny":"34.55",               //总资产折合当前RMB价值
                "total_usd":"5.00",                //总资产折合当前USD价值
                "assets_list":[
                    {
                        "balance":"0.00000000",    //可用余额
                        "freeze":"0.00000000",     //冻结资产
                        "BTCValue":"0.00000000",   //BTC估值
                        "CNYValue":"0.00",         //RMB估值
                        "USDValue":"0.00",         //USD估值
                        "pair":"EOS_USDT",         //交易对
                        "coin_symbol":"EOS"        //币种
                    },
                    {
                        "coin_symbol":"USDT",
                        "pair":"EOS_USDT",
                        "BTCValue":"0.00063800",
                        "CNYValue":"34.55",
                        "USDValue":"5.00",
                        "balance":"5.00000000",
                        "freeze":"0.00000000"
                    }
                ]
            },
            "cmd":"transfer/creditAssets"
        }
    ]
}
```
示例
```
// Request
{
    "cmd":"transfer/creditAssets",
    "body":{

    }
}
// Response 成功
{
    "result":[
        {
            "result":{
                "total_btc":"0.00063800",          //总资产折合当前BTC价值
                "total_cny":"34.55",               //总资产折合当前RMB价值
                "total_usd":"5.00",                //总资产折合当前USD价值
                "assets_list":[
                    {
                        "balance":"0.00000000",    //可用余额
                        "freeze":"0.00000000",     //冻结资产
                        "BTCValue":"0.00000000",   //BTC估值
                        "CNYValue":"0.00",         //RMB估值
                        "USDValue":"0.00",         //USD估值
                        "pair":"EOS_USDT",         //交易对
                        "coin_symbol":"EOS"        //币种
                    },
                    {
                        "coin_symbol":"USDT",
                        "pair":"EOS_USDT",
                        "BTCValue":"0.00063800",
                        "CNYValue":"34.55",
                        "USDValue":"5.00",
                        "balance":"5.00000000",
                        "freeze":"0.00000000"
                    },
                    ...
                ]
            },
            "cmd":"transfer/creditAssets"
        }
    ]
}
```

## 钱包账户与币币账户互转(需要apikey)
### 钱包账户划转到币币账户
* POST https://api.coinpark.cc/v2/assets/transfer/spot

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| symbol | true | string | 交易对 | ---- | EOS,BTC... |
| amount | true | double | 转账金额 | ---- | > 0 |
| type | true | integer | 转账类型 | ---- | 0钱包转币币; 1币币转钱包 |

返回结果说明
```
{
    "result":{
        "id":"39030177501581312",
        "state":0                       // 成功
    }
}
```

示例
```
// Request
param: {
    "symbol":"EOS",
    "amount":0.12912342,
    "type":0               // 0钱包转币币; 1币币转钱包
}
{
    body: JSON.stringify(param),
    apikey: yourApiKey,
    sign:  'param签名'
}

// Response 成功
{
    "result":{
        "id":"39030177501581312",
        "state":0                       // 成功  0 成功, 其他失败
    }
}
// Response 失败
{
    "error":{
        "code":"2027",
        "msg":"可用余额不足"
    }
}
```


## 钱包账户与信用账户互转(需要apikey)

### 钱包账户划转到信用账户
* POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol | true | string | 币种 | ---- | EOS,BTC... |
| amount | true | double | 转账金额 | ---- | > 0 |
| pair | true | string | 交易对 | ---- | EOS_USDT,BTC_USDT... |


POST请求方法: transferAssets/base2credit
返回结果说明
```
{
    "result":[
        {
            "result":"操作成功",
            "cmd":"transferAssets/base2credit"
        }
    ]
}
```

示例
```
// Request
{
    "cmd":"transferAssets/base2credit",
    "body":{
        "coin_symbol":"USDT",
        "amount":5,
        "pair":"EOS_USDT"
    }
}

// Response 成功
{
    "result":[
        {
            "result":"操作成功",
            "cmd":"transferAssets/base2credit"
        }
    ]
}
```

### 信用户划转到钱包账户
* POST https://api.coinpark.cc/v1/credit

请求参数

| 参数名称        | 是否必须 | 类型   | 描述 | 默认值  | 取值范围 |
| ----------- | ---- | ---- | ------------ | ---- | ---- |
| coin_symbol | true | string | 币种 | ---- | EOS,BTC... |
| amount | true | double | 转账金额 | ---- | > 0 |
| pair | true | string | 交易对 | ---- | EOS_USDT,BTC_USDT...信用交易对 |

POST请求方法: transferAssets/credit2base
返回结果说明
```
{
    "result":[
        {
            "result":"操作成功",
            "cmd":"transferAssets/credit2base"
        }
    ]
}
```

示例
```
// Request
{
    "cmd":"transferAssets/credit2base",
    "body":{
        "coin_symbol":"USDT",
        "amount":5,
        "pair":"EOS_USDT"
    }
}

// Response 成功
{
    "result":[
        {
            "result":"操作成功",
            "cmd":"transferAssets/credit2base"
        }
    ]
}
```

# fetchMarkets

## 功能

* 取得交易所 `Market` 数据

## 输入参数

* 无

## 返回格式

```JavaScript
{
    'BTC/USD':{
        'id':     'btcusd',   // string literal for referencing within an exchange
        'symbol': 'BTC/USD',  // uppercase string literal of a pair of currencies
        'base':   'BTC',      // uppercase string, base currency, 3 or more letters
        'quote':  'USD',      // uppercase string, quote currency, 3 or more letters
        'active': true,       // boolean, market status
        'precision': {        // number of decimal digits "after the dot"
            'price': 8,       // integer
            'amount': 8,      // integer
            'cost': 8,        // integer
        },
        'limits': {           // value limits when placing orders on this market
            'amount': {
                'min': 0.01,  // order amount should be > min
                'max': 1000,  // order amount should be < max
            },
            'price': { ... }, // same min/max limits for the price of the order
            'cost':  { ... }, // same limits for order cost = price * amount
        },
        'info':      { ... }, // the original unparsed market info from the exchange
    },
    .....
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
markets = exchange.fetchMarkets()
```

```

# loadMarkets
## 功能

* 从缓存取得交易所 `Market` 数据，若没有则调用 `fetchMarkets` 方法 发送请求取得数据并存进缓存

## 输入参数

* reload (Boolean)
```
   如果交易所实例第一次调用该方法:
   reload 不管为 True or False，该方法都会调用一次 `fetchMarket` 方法，并将返回值存进 `.markets` Cache.

   如果交易所实例不是第一次调用该方法:
   reload 值为 True 时才会调用 `fetchMarket` 方法向API发送请求取得新的数据，否则只从`.markets` Cache 里取数据
```

## 返回格式

```JavaScript
{
    'BTC/USD':{
        'id':     'btcusd',   // string literal for referencing within an exchange
        'symbol': 'BTC/USD',  // uppercase string literal of a pair of currencies
        'base':   'BTC',      // uppercase string, base currency, 3 or more letters
        'quote':  'USD',      // uppercase string, quote currency, 3 or more letters
        'active': true,       // boolean, market status
        'precision': {        // number of decimal digits "after the dot"
            'price': 8,       // integer
            'amount': 8,      // integer
            'cost': 8,        // integer
        },
        'limits': {           // value limits when placing orders on this market
            'amount': {
                'min': 0.01,  // order amount should be > min
                'max': 1000,  // order amount should be < max
            },
            'price': { ... }, // same min/max limits for the price of the order
            'cost':  { ... }, // same limits for order cost = price * amount
        },
        'info':      { ... }, // the original unparsed market info from the exchange
    },
    .....
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.loadMarkets()
print(exchange.markets)
```

# fetchOrderBook
## 功能

* 获得交易所相应货币对 `Depth` 数据

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* limit(Integer)
```
   返回深度信息长度
```

## 返回格式

```JavaScript
{
    'bids': [
        [ price, amount ], // [ float, float ]
        [ price, amount ],
        ...
    ],
    'asks': [
        [ price, amount ],
        [ price, amount ],
        ...
    ],
    'timestamp': 1499280391811, // Unix Timestamp in milliseconds (seconds * 1000)
    'datetime': '2017-07-05T18:47:14.692Z', // ISO8601 datetime string with milliseconds
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
depth = exchange.fetchOrderBook('ETH/BTC',10)
```

# fetchL2OrderBook
## 功能

* 先调用 `fetchOrderBook` 获得交易所相应货币对 `Depth` 数据,再对结果中 `price` 进行聚合

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* limit(Integer)
```
   返回深度信息长度
```

## 返回格式

```JavaScript
{
    'bids': [
        [ price, amount ], // [ float, float ]
        [ price, amount ],
        ...
    ],
    'asks': [
        [ price, amount ],
        [ price, amount ],
        ...
    ],
    'timestamp': 1499280391811, // Unix Timestamp in milliseconds (seconds * 1000)
    'datetime': '2017-07-05T18:47:14.692Z', // ISO8601 datetime string with milliseconds
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
depth = exchange.fetchL2OrderBook('ETH/BTC',10)
```

# fetchTicker
## 功能

* 获得交易所相应货币对 `Ticker` 数据

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

## 返回格式

```JavaScript
{
    'symbol':        string symbol of the market ('BTC/USD', 'ETH/BTC', ...)
    'info':        { the original non-modified unparsed reply from exchange API },
    'timestamp':     int (64-bit Unix Timestamp in milliseconds since Epoch 1 Jan 1970)
    'datetime':      ISO8601 datetime string with milliseconds
    'high':          float, // highest price
    'low':           float, // lowest price
    'bid':           float, // current best bid (buy) price
    'bidVolume':     float, // current best bid (buy) amount (may be missing or undefined)
    'ask':           float, // current best ask (sell) price
    'askVolume':     float, // current best ask (sell) amount (may be missing or undefined)
    'vwap':          float, // volume weighed average price
    'open':          float, // opening price
    'close':         float, // price of last trade (closing price for current period)
    'last':          float, // same as `close`, duplicated for convenience
    'previousClose': float, // closing price for the previous period
    'change':        float, // absolute change, `last - open`
    'percentage':    float, // relative change, `(change/open) * 100`
    'average':       float, // average price, `(last + open) / 2`
    'baseVolume':    float, // volume of base currency traded for last 24 hours
    'quoteVolume':   float, // volume of quote currency traded for last 24 hours
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
ticker = exchange.fetchTicker('ETH/BTC')
```

# fetchOrder
## 功能

* 获得交易所中 orderId 对应的委托订单信息

## 输入参数

* order_id
```
   交易所委托订单id
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_id = xxxx
order_info = exchange.fetchOrder(order_id)
```

# fetchOrders
## 功能

* 获得交易所中 满足特定筛选条件的 委托订单信息

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
   返回该货币对交易的所有订单
```

* since(13 Timestamp)
```
   返回大于该时间戳的所有订单，默认为None
```

* limit(Integer)
```
   返回的订单数限制
```
## 返回格式

```JavaScript
[{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
},...]
```

## 例子
```
import ccxt
import time

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
orders = exchange.fetch_orders("ETH/BTC", int(time.time()*1000)-5000 , 10)
```

# fetchOpenOrders
## 功能

* 先调用 `fetchOrders`，再在返回的结果内筛选出订单状态为 open 的委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
   返回该货币对交易的所有订单
```

* since(13 Timestamp)
```
   返回大于该时间戳的所有订单，默认为None
```

* limit(Integer)
```
   返回的订单数限制
```
## 返回格式

```JavaScript
[{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
},...]
```

## 例子
```
import ccxt
import time

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
orders = exchange.fetchOpenOrders("ETH/BTC", int(time.time()*1000)-5000 , 10)
```

# fetchClosedOrders
## 功能

* 先调用 `fetchOrders`，再在返回的结果内筛选出订单状态为 closed 的委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
   返回该货币对交易的所有订单
```

* since(13 Timestamp)
```
   返回大于该时间戳的所有订单，默认为None
```

* limit(Integer)
```
   返回的订单数限制
```
## 返回格式

```JavaScript
[{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
},...]
```

## 例子
```
import ccxt
import time

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
orders = exchange.fetchClosedOrders("ETH/BTC", int(time.time()*1000)-5000 , 10)
```

# createOrder
## 功能

* 创建一个委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* type(String)
```
   limit(限价订单) or market(市价订单)
```

* side(String)
```
   buy or sell
```

* price(float)
```
   交易单价
```

* amount(float)
```
   交易数量
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_info = exchange.createOrder("ETH/USDT", "limit", "sell" ,0.01, 450)
```

# createLimitBuyOrder
## 功能

* 创建一个限价购买委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* price(float)
```
   交易单价
```

* amount(float)
```
   交易数量
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_info = exchange.createLimitBuyOrder("ETH/USDT", 0.01, 450)
```

# createLimitSellOrder
## 功能

* 创建一个限价出售委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* price(float)
```
   交易单价
```

* amount(float)
```
   交易数量
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_info = exchange.createLimitSellOrder("ETH/USDT", 0.01, 450)
```

# createMarketBuyOrder
## 功能

* 创建一个市价购买委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* amount(float)
```
   交易数量
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_info = exchange.createMarketBuyOrder("ETH/USDT", 0.01)
```

# createMarketSellOrder
## 功能

* 创建一个市价出售委托订单

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* amount(float)
```
   交易数量
```

## 返回格式

```JavaScript
{
    'id':                '12345-67890:09876/54321', // string
    'datetime':          '2017-08-17 12:42:48.000', // ISO8601 datetime of 'timestamp' with milliseconds
    'timestamp':          1502962946216, // order placing/opening Unix timestamp in milliseconds
    'lastTradeTimestamp': 1502962956216, // Unix timestamp of the most recent trade on this order
    'status':     'open',         // 'open', 'closed', 'canceled'
    'symbol':     'ETH/BTC',      // symbol
    'type':       'limit',        // 'market', 'limit'
    'side':       'buy',          // 'buy', 'sell'
    'price':       0.06917684,    // float price in quote currency
    'amount':      1.5,           // ordered amount of base currency
    'filled':      1.1,           // filled amount of base currency
    'remaining':   0.4,           // remaining amount to fill
    'cost':        0.076094524,   // 'filled' * 'price'
    'trades':    [ ... ],         // a list of order trades/executions
    'fee': {                      // fee info, if available
        'currency': 'BTC',        // which currency the fee is (usually quote)
        'cost': 0.0009,           // the fee amount in that currency
        'rate': 0.002,            // the fee rate (if available)
    },
    'info': { ... },              // the original unparsed order structure as is
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_info = exchange.createMarketSellOrder("ETH/USDT", 0.01)
```

# cancelOrder
## 功能

* 取消一个委托订单

## 输入参数

* order_id
```
   委托订单id
```

## 返回格式

```JavaScript
   不固定，即 Custom Exchange API原始返回
```

## 例子
```
import ccxt


exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
order_id = xxx
order_info = exchange.cancelOrder(order_id )
```

# fetchBalance
## 功能

* 获得账户余额信息

## 输入参数

* 无

## 返回格式

```JavaScript
{
    'info':  { ... },    // the original untouched non-parsed reply with details

    //-------------------------------------------------------------------------
    // indexed by availability of funds first, then by currency

    'free':  {           // money, available for trading, by currency
        'BTC': 321.00,   // floats...
        'USD': 123.00,
        ...
    },

    'used':  { ... },    // money on hold, locked, frozen, or pending, by currency

    'total': { ... },    // total (free + used), by currency

    //-------------------------------------------------------------------------
    // indexed by currency first, then by availability of funds

    'BTC':   {           // string, three-letter currency code, uppercase
        'free': 321.00   // float, money available for trading
        'used': 234.00,  // float, money on hold, locked, frozen or pending
        'total': 555.00, // float, total balance (free + used)
    },

    'USD':   {           // ...
        'free': 123.00   // ...
        'used': 456.00,
        'total': 579.00,
    },

    ...
}
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
balance_info = exchange.fetchBalance()
```

# fetchTrades
## 功能

* 获得交易所某个货币对市场 满足一定筛选条件的 Trade信息(非个人)

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* since(13 Timestamp)
```
   返回大于该时间戳的所有订单，默认为None
```

* limit(Integer)
```
   返回的订单数限制
```

## 返回格式

```JavaScript
[{
    'info':         { ... },                    // the original decoded JSON as is
    'id':           '12345-67890:09876/54321',  // string trade id
    'timestamp':    1502962946216,              // Unix timestamp in milliseconds
    'datetime':     '2017-08-17 12:42:48.000',  // ISO8601 datetime with milliseconds
    'symbol':       'ETH/BTC',                  // symbol
    'order':        '12345-67890:09876/54321',  // string order id or undefined/None/null
    'type':         'limit',                    // order type, 'market', 'limit' or undefined/None/null
    'side':         'buy',                      // direction of the trade, 'buy' or 'sell'
    'takerOrMaker': 'taker'                     // string, 'taker' or 'maker'
    'price':        0.06917684,                 // float price in quote currency
    'amount':       1.5,                        // amount of base currency
    'cost':         0.10376526,                 // total cost (including fees), `price * amount`
    'fee':          {                           // provided by exchange or calculated by ccxt
        'cost':  0.0015,                        // float
        'currency': "ETH",                      // usually base currency for buys, quote currency for sells
        'rate': 0.002,                          // the fee rate (if available)
    },
},...]
```

## 例子
```
import ccxt

exchange = ccxt.binance()
trades = exchange.fetchTrades('ETH/BTC')
```

# fetchMyTrades
## 功能

* 获得交易所某个货币对市场 满足一定筛选条件的 Trade信息(个人)

## 输入参数

* symbol(String)
```
   货币对名字，规定为 BASE(大写)/QUOTE(大写)
```

* since(13 Timestamp)
```
   返回大于该时间戳的所有订单，默认为None
```

* limit(Integer)
```
   返回的订单数限制
```

## 返回格式

```JavaScript
[{
    'info':         { ... },                    // the original decoded JSON as is
    'id':           '12345-67890:09876/54321',  // string trade id
    'timestamp':    1502962946216,              // Unix timestamp in milliseconds
    'datetime':     '2017-08-17 12:42:48.000',  // ISO8601 datetime with milliseconds
    'symbol':       'ETH/BTC',                  // symbol
    'order':        '12345-67890:09876/54321',  // string order id or undefined/None/null
    'type':         'limit',                    // order type, 'market', 'limit' or undefined/None/null
    'side':         'buy',                      // direction of the trade, 'buy' or 'sell'
    'takerOrMaker': 'taker'                     // string, 'taker' or 'maker'
    'price':        0.06917684,                 // float price in quote currency
    'amount':       1.5,                        // amount of base currency
    'cost':         0.10376526,                 // total cost (including fees), `price * amount`
    'fee':          {                           // provided by exchange or calculated by ccxt
        'cost':  0.0015,                        // float
        'currency': "ETH",                      // usually base currency for buys, quote currency for sells
        'rate': 0.002,                          // the fee rate (if available)
    },
},...]
```

## 例子
```
import ccxt

exchange = ccxt.binance()
exchange.apiKey = xxxx
exchange.secret = xxxx
trades = exchange.fetchMyTrades('ETH/BTC')
```
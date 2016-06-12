Welcome to the SOA_Final wiki!

1.获得某银行所有理财数量

url:/bank/check_bank/<int:bank_id>/(ps:这个接口地址修改了）

参数 bank_id:银行编号

方法：GET

编号 {1: '中国工商银行', 2: '中国农业银行', 3: '中国建设银行', 4: '交通银行'}

返回值：{"count":理财数量(int)}

示例：

http://127.0.0.1:5000/bank/check_bank/1/
```json
{"count": 42} 
```

2.获得某银行理财列表

url:/bank/get_records/<int:bank_id>/<int:page_num>/<int:page_size>/

参数 bank_id:同1 page_num:页码号(以每页14条数据为基准) page_size:这次请求给多少条数据

方法：GET

返回值 [{"ID": 理财产品ID(string), "product_name":理财产品名(string), "rate":利率(string)}，...]

示例：

http://127.0.0.1:5000/bank/get_records/1/2/14/
```json
[
    {
        "ID":"BBWL63",
        "product_name":"保本稳利63天",
        "rate":"2.9%"
    },
    {
        "ID":"ZL240D01",
        "product_name":"个人尊利240天",
        "rate":"4.0%"
    },
    {
        "ID":"ZL360D01",
        "product_name":"个人尊利360天",
        "rate":"4.05%"
    },
    {
        "ID":"ZQXT1608",
        "product_name":"个人高净值客户专属挂钩沪深300指数人民币理财产品(2016年第1期)",
        "rate":"2.0%"
    },
    {
        "ID":"ZL40D01",
        "product_name":"个人尊利40天",
        "rate":"3.5%"
    },
    {
        "ID":"ZL60D01",
        "product_name":"个人尊利60天",
        "rate":"3.8%"
    },
    {
        "ID":"ZL90D01",
        "product_name":"个人尊利90天",
        "rate":"3.85%"
    },
    {
        "ID":"ZL120D01",
        "product_name":"个人尊利120天",
        "rate":"3.85%"
    },
    {
        "ID":"ZL150D01",
        "product_name":"个人尊利150天",
        "rate":"3.9%"
    },
    {
        "ID":"ZL180D02",
        "product_name":"个人尊利180天",
        "rate":"3.95%"
    },
    {
        "ID":"ZL180D01",
        "product_name":"个人增利180天",
        "rate":"3.75%"
    },
    {
        "ID":"ZL240D02",
        "product_name":"个人增利240天",
        "rate":"3.8%"
    },
    {
        "ID":"ZL360D02",
        "product_name":"个人增利360天",
        "rate":"3.8%"
    },
    {
        "ID":"ZL40D02",
        "product_name":"个人增利40天",
        "rate":"3.5%"
    }
```
3.返回某理财产品详细信息

url:/bank/get_detail/<string:ID>/

参数 ID：理财产品ID

方法：GET

返回值：{"currenices": 货币种类(string), "product_name": 理财产品名(string), "interest_rate": 收益率(string), "start_amount": 起投金额(string), "duration": 理财周期(string), "type":是否保本(string), "url": 购买链接(string)}

如果ID对应的理财产品不存在，返回{'Error': '404'}

示例：

http://127.0.0.1:5000/bank/get_detail/BBWL63/
```json
{
    "currenices":"人民币",
    "product_name":"保本稳利63天",
    "interest_rate":"2.9%",
    "start_amount":"5.0万元",
    "duration":"至少6天",
    "type":"非保本",
    "url":"http://www.icbc.com.cn/icbc/%E7%BD%91%E4%B8%8A%E7%90%86%E8%B4%A2/%E7%90%86%E8%B4%A2%E4%BA%A7%E5%93%81/%E4%BA%A7%E5%93%81%E9%A2%84%E8%A7%88.htm?productId=BBWL63"
}
```
4.请求更新某银行的数据

url:/bank/check_bank/<int:bank_id>/

参数 bank_id:银行编号

方法：PUT

编号 {1: '中国工商银行', 2: '中国农业银行', 3: '中国建设银行', 4: '交通银行'}

返回值：{'update_count':新增条数(int)}

示例：
```json
http://127.0.0.1:5000/bank/check_bank/1/

{
    'update':9
}

```
5.制定理财计划

url:/bank/get_plan/<string:bank_id>/<float:money>/<int:day>/<string:curr>/

参数 bank_id:可选银行的数组，参考下面示例 money:期望理财金额 day:理财周期 curr:币种

方法：GET

编号 {1: '中国工商银行', 2: '中国农业银行', 3: '中国建设银行', 4: '交通银行'}

返回值：

```json
{
    "plan_details":[
        {
            "bank_name":银行名称(string),
            "ID":理财产品ID(string),
            "day":持有周期（天）(int),
			"url":url,
            "product_name":理财名称(string)
        },
        {
            "bank_name":银行名称(string),
            "ID":理财产品ID(string),
            "day":持有周期（天）(int),
			"url":url,
            "product_name":理财名称(string)
        },...
    ],
    "income":收益(float)
}
```

示例：

http://127.0.0.1:5000/bank/get_plan/[1,2,3]/50000/100/人民币/
```json
{
    "plan_details":[
        {
            "bank_name":"中国农业银行",
            "ID":"ABC123",
            "day":"50",
			"url":"http://xxxx",
            "product_name":"xxxx"
        },
        {
            "bank_name":"中国建设银行",
            "ID":"CCB123",
            "day":"50",
			"url":"http://xxxx",
            "product_name":"xxxx"
        }
    ],
    "income":5000.0
}
```
# 查单与售后演示数据

以下为测试用的虚构订单和售后案例。

## 订单接口

订单查询使用 `GET /orders/{order_id}`。Beeceptor 规则的测试设定如下。

| 订单号 | HTTP 状态 | 预期行为 |
| --- | --- | --- |
| `DEMO-1001` | 200 | 物流状态为 `shipped`，回复已发货。 |
| `DEMO-1002` | 200 | 物流状态为 `processing`，回复订单仍在处理。 |
| `DEMO-9999` | 404 | 提醒顾客核对订单号。 |
| `DEMO-9999`（模拟接口故障） | 503 | 提醒稍后再试。此状态仅用于故障测试。 |

## 已提供订单号的破损售后

顾客消息

> My jar from order DEMO-1001 arrived cracked. Can I get a replacement?

客服补问清晰的破损照片，说明人工审核后决定是否补发或退款。内部节点输出的交接摘要如下。

```json
{
  "issue": "The jar from order DEMO-1001 arrived cracked. The customer requests a replacement.",
  "known_information": "Order number: DEMO-1001; Item: Jar; Condition: Arrived cracked; Customer request: Replacement",
  "missing_information": "Clear photo of the damaged item"
}
```

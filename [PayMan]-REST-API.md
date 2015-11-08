# [PayMan] REST API

### Payment
**Create new Payment:** POST payman/paymant HTTP/1.1

```json
{
  "name":"New cool shoes",
  "price":145.5,
  "currency":"usd"
}
```
Server response: 
```json
{
  "id":324237864334,
}
```

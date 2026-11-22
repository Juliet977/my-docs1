# API 参考

这是一个简单示例接口，用来演示网站里放代码片段。

## 请求示例
```python
import requests

url = "https://example.com/api/demo"
res = requests.get(url)
print(res.json())

### Requests  
```
URL /:원본URL 
Method POST 
HOST localhost:3000
출력포멧 json
```
### Responses  

|Name|Type|Description|
|------|---|---|
|originalUrl|string|converted 전 원본url|
|convertedUrl|string|converted 된 url|
|createdAt|string|만들어진 시간|
|updateAt|string|업데이트된 시간|

### Sample
`http://localhost:3000/a`
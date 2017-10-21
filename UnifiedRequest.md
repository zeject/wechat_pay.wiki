### 网页生成二维码下单
```
 UnifiedRequest request = new UnifiedRequest();

 UnifiedReqData unifiedReqData = new UnifiedReqData("body", "abcdefghijklmnopqrstuvwxyz012345",
                1, "188.66.88.123", "aaa").appendNative("1").build();
 UnifiedResData unifiedResData = request.run(unifiedReqData);
 System.out.println(JSON.toJSONString(unifiedResData));
```

其他下单方法
`appendApp()`
`appendNative(String product_id)`
`appendJsApi(String openid)`
`appendMWeb(BaseSceneInfo sceneInfo)`


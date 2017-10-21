```
 UnifiedRequest request = new UnifiedRequest();

 UnifiedReqData unifiedReqData = new UnifiedReqData("body", "abcdefghijklmnopqrstuvwxyz012345",
                1, "188.66.88.123", "aaa").appendNative("1").build();
 UnifiedResData unifiedResData = request.run(unifiedReqData);
 System.out.println(JSON.toJSONString(unifiedResData));
```
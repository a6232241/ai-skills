# Bug Fix Example

## Scenario
A timeout error in the user API was fixed by adding a retry mechanism.

## Diff Context (Staged)
```diff
--- a/src/api/user.js
+++ b/src/api/user.js
@@ -5,5 +5,7 @@ export const fetchUser = async (id) => {
-  return await axios.get(`/users/${id}`);
+  return await axios.get(`/users/${id}`, { 
+    retry: 3, 
+    retryDelay: (retryCount) => retryCount * 1000 
+  });
 };
```

## Generated Message
```
fix(api): 修復使用者資訊獲取的超時問題

為 user API 的請求添加了自動重試機制與延遲策略，以解決在不穩定網路環境下可能導致的請求超時錯誤。
```

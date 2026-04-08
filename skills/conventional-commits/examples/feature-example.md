# Feature Example

## Scenario
A new style variant was added to the Button component.

## Diff Context (Staged)
```diff
--- a/src/components/Button.tsx
+++ b/src/components/Button.tsx
@@ -10,6 +10,7 @@ export const Button = ({ variant, children }) => {
   const styles = {
     primary: 'bg-blue-500',
     secondary: 'bg-gray-500',
+    outline: 'border-2 border-blue-500',
   };
```

## Generated Message
```
feat(components): 新增按鈕組件的外框 (outline) 樣式支援

根據新的設計規範，在 Button 組件中添加了 outline 變體樣式，使其能支援透明背景與藍色外框的視覺效果。
```

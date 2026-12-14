# 馬達設計工作站

馬達開發用的計算與模擬工具入口頁，需輸入密碼才能檢視。

單一 HTML 檔：工具清單以 AES-GCM 加密（金鑰由密碼經 PBKDF2 推導），在瀏覽器端解密。

## 工具頁

- `pcb-winding-auto-routing/`：PCB Winding Auto-Routing（無鐵芯軸向磁通 PCB 定子繞組佈線與電磁評估），單一 HTML 檔。

---
{"dg-publish":true,"permalink":"/jet-note/dotnet/signal-r-blazor/","title":"SignalR 推播機制、事件驅動架構與 Blazor 演進","tags":["SignalR","Event-Driven","Blazor","Real-time","WebSocket"],"dg-note-properties":{"title":"SignalR 推播機制、事件驅動架構與 Blazor 演進","tags":["SignalR","Event-Driven","Blazor","Real-time","WebSocket"],"created":"2026-12-02"}}
---


# SignalR 推播機制、事件驅動架構與 Blazor 演進

> 本篇聚焦**推播機制原理 + 完整實作 + 框架對比**。
> 高層次的 DDD 整合觀點（SignalR 作為通知層、事件設計原則、風險清單）請見 [[JetNote/dotnet/📌 SignalR × Event-Driven × DDD 總結筆記\|📌 SignalR × Event-Driven × DDD 總結筆記]]。

---

## 一、核心觀念：從 Polling 到事件驅動（Push）

* **傳統輪詢（Polling）**：前端像鬧鐘一樣每隔幾秒主動問後端「有新資料嗎？」，浪費頻寬且有延遲。
* **SignalR 推播（Pub/Sub 模型）**：建立持久性的雙向連線，平時保持靜默；當後端事件發生時，由伺服器主動把資料「推」給前端，實現零延遲自動刷新。
* **傳輸方式優先序**：`WebSockets` > `Server-Sent Events` > `Long Polling`（SignalR 會自動協商，取環境支援的最佳者）。

---

## 二、SignalR 與 Delegate / Invoke 的底層關聯

SignalR 本質上是一套**跨網路的遠端事件叫用（RPC）機制**，把本機記憶體中的委派概念延伸到「伺服器 ↔ 瀏覽器之間」：

| 程式概念 | 本機 C# 記憶體運作 | SignalR 跨網路運作 |
|----------|--------------------|--------------------|
| 定義與註冊（Delegate） | `event Action<Data> OnUpdate;`<br>`OnUpdate += RefreshUI;` | 前端 `connection.on("OnUpdate", refreshUI)`<br>（把處理函式註冊到 SignalR 內部字典託管） |
| 觸發與執行（Invoke） | `OnUpdate?.Invoke(newData);` | 後端 `Clients.All.SendAsync("OnUpdate", newData)`<br>（透過網路送封包，喚醒前端執行對應函式） |
| 反向呼叫 | 物件 A 呼叫物件 B 的方法 | 前端 `connection.invoke("ServerMethod")`<br>（前端主動跨網路執行後端 Hub 的 C# 方法） |

---

## 三、四層推播流程（心智模型）

```
[1. 後端商業邏輯 / API]
       │  注入 IHubContext<MyHub> 觸發廣播（喊一聲 Push）
       ▼
[2. 微軟 SignalR 訂閱中心 (Service + Middleware)]
       │  透過 WebSocket 跨網路發送封包
       ▼
[3. 微軟 SignalR 前端套件 (@microsoft/signalr)]
       │  收到封包，自動 Invoke 預先註冊的 Callback
       ▼
[4. 開發者寫的前端邏輯]
          執行真正的畫面刷新（更新 State 或操作 DOM）
```

微軟的 SignalR 套件扮演「**中央訂閱中心**（Middleware + DI Service）」的角色，封裝了連線管理與封包傳輸，把開發邊界明確切開。

---

## 四、系統架構與角色分工

### 實作關鍵細節

1. **後端觸發靠 `IHubContext`**：Hub 類別生命週期極短（用完即銷毀），外部 API 不能直接 `new Hub()`，必須透過依賴注入 `IHubContext<MyHub>` 來發送推播。
2. **刷新邏輯在前端**：後端 Hub 只負責送出「訊號或資料」，真正決定如何重畫畫面的程式碼，寫在前端 `connection.on(...)` 的回呼函式裡。
3. **兩種前端刷新策略**：

| 策略 | 作法 | 適用 |
|------|------|------|
| 直接帶資料推播 | 後端直接傳新物件，前端塞入現有陣列 | 即時性最高：聊天室、狀態燈號 |
| 僅發送變更訊號 | 後端只傳 `"DataUpdated"`，前端收到後再呼叫原本的 REST API 重撈 | 權限複雜、或需重新計算分頁/總和的報表 |

> 兩種都合法，差別在「即時性 vs 資料一致性/授權重算」的取捨。

---

## 五、完整實作範例

### 1. 後端：Hub 類別 `NotificationHub.cs`

前後端通訊的合約橋樑（可留空，或定義供前端主動 invoke 的方法）：

```csharp
using Microsoft.AspNetCore.SignalR;

public class NotificationHub : Hub
{
    // 若前端需要主動呼叫後端（connection.invoke），可在此定義方法
    public async Task SendMessageToAll(string user, string message)
    {
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}
```

### 2. 後端：註冊 Service 與掛載 Middleware `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. 註冊 SignalR 服務（建立中央訂閱中心）
builder.Services.AddSignalR();

// 若為前後端分離，需設定 CORS 並允許 Credentials
builder.Services.AddCors(options =>
{
    options.AddPolicy("ClientPermission", policy =>
    {
        policy.WithOrigins("http://localhost:5173") // 你的前端網址
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials(); // SignalR 必須允許憑證
    });
});

var app = builder.Build();

app.UseCors("ClientPermission");

// 2. 掛載 SignalR Middleware，設定前端連線的端點路由
app.MapHub<NotificationHub>("/notificationHub");

app.Run();
```

### 3. 後端：在業務邏輯 / API 觸發廣播 `OrderController.cs`

透過注入 `IHubContext<NotificationHub>` 取得廣播遙控器：

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.SignalR;

[ApiController]
[Route("api/[controller]")]
public class OrderController : ControllerBase
{
    private readonly IHubContext<NotificationHub> _hubContext;

    // 注入 IHubContext，而不是直接 new Hub
    public OrderController(IHubContext<NotificationHub> hubContext)
    {
        _hubContext = hubContext;
    }

    [HttpPost]
    public async Task<IActionResult> CreateOrder([FromBody] OrderDto newOrder)
    {
        // 1. 執行原本的商業邏輯（例如寫入資料庫）
        // await _orderService.SaveAsync(newOrder);

        // 2. 事件觸發：主動向所有訂閱中的前端推播，並夾帶新資料
        await _hubContext.Clients.All.SendAsync("ReceiveNewOrder", newOrder);

        return Ok(new { message = "訂單建立成功並已推播通知" });
    }
}
```

### 4. 前端：建立連線並註冊刷新邏輯 `signalr-client.js`

```bash
npm install @microsoft/signalr
```

```javascript
import * as signalR from "@microsoft/signalr";

// 1. 設定連線與斷線自動重連機制
const connection = new signalR.HubConnectionBuilder()
    .withUrl("https://localhost:7001/notificationHub") // 對應後端 MapHub 的路徑
    .withAutomaticReconnect() // 網路不穩斷線時自動嘗試重連
    .build();

// 2. 註冊 Delegate（監聽後端發送的事件名稱）
connection.on("ReceiveNewOrder", (newOrder) => {
    console.log("收到後端推播的新訂單：", newOrder);

    // 3. 在此撰寫「真正刷新畫面」的邏輯
    // - React/Vue：更新 State，例如 setOrders(prev => [newOrder, ...prev])
    // - 原生 JS：更新 DOM 元素，或呼叫 fetchOrders() 重新拉取最新列表
    refreshOrderListUI(newOrder);
});

// 4. 啟動連線（具備失敗重試機制）
async function startSignalR() {
    try {
        await connection.start();
        console.log("SignalR 訂閱中心連線成功！");
    } catch (err) {
        console.error("連線失敗，5 秒後重試...", err);
        setTimeout(startSignalR, 5000);
    }
}

startSignalR();
```

---

## 六、架構對比：為什麼不能直接用後端 Service Invoke 刷新畫面？

即使前後端寫在同一個專案，只要 UI 是在「瀏覽器」渲染，就存在**伺服器記憶體與瀏覽器記憶體的物理隔離**。能否直接用 C# `Invoke` 刷新畫面，取決於框架架構：

| 架構類型 | UI 邏輯執行位置 | 能否直接用後端 `Invoke()` 刷新畫面？ | 原因 |
|----------|-----------------|--------------------------------------|------|
| 前後端分離（API + Vue/React） | 瀏覽器 (JS) | 不行，需自己接 SignalR | 伺服器碰不到瀏覽器記憶體，必須靠 SignalR 跨網路通知 |
| 傳統一體式（MVC / Razor Pages） | 瀏覽器 (JS) | 不行，需自己接 SignalR | 雖然同專案，但網頁載入後連線即斷，仍需靠 SignalR 通知 |
| Blazor Server（Interactive Server） | 伺服器 (C#) | **可以** | 微軟在底層自動接了一條 SignalR 連線，開發者只需寫純 C# 事件 |

---

## 七、技術演進總結：Blazor 的核心價值

Blazor 的核心價值在於「**微軟把整套 SignalR 推播與 DOM 更新機制打包成底層基礎設施**」：

1. **隱形化的通訊層**：網頁開啟時自動建立專屬 SignalR 通道（Circuit）。後端 Service 觸發 `event.Invoke()` 時，Blazor 在伺服器端自動比對新舊 HTML 差異（RenderTree），透過內建 SignalR 只把變動的標籤推播給瀏覽器更新。
2. **零 API 搬運工**：前後端共用 C# 資料模型與驗證邏輯，大幅減少撰寫 DTO、Controller 與前端 JS 狀態管理的開發成本。
3. **選型權衡（Trade-offs）**：
   * **最適合 Blazor Server**：企業內部系統（ERP / CRM）、即時監控儀表板、C# 為主的團隊追求快速交付。
   * **較不適合**：需要離線運作、跨國高延遲網路環境，或需承受極高公開併發流量的純前端網站（這類更適合 Blazor WebAssembly 或傳統前端框架）。

---

## 相關連結

* [[JetNote/dotnet/📌 SignalR × Event-Driven × DDD 總結筆記\|📌 SignalR × Event-Driven × DDD 總結筆記]] — SignalR 作為 DDD 通知層的高層次觀點、事件設計原則、風險與檢驗清單

# 專案開發核心原則
### 核心原則
- **Razor Pages 開發**:所有新功能都使用 Razor Pages 實現
- **Page Model 模式**:使用 Page Model 處理頁面邏輯和資料
- **檔案位置**:所有新頁面都放在 `Pages` 資料夾中
- **靜態資源**:CSS 和 JavaScript 檔案放在 `wwwroot` 資料夾中
- **後端整合**:可以在 Page Model 中實現商業邏輯、資料處理和驗證azor Pages 開發**:所有新功能都使用 Razor Pages 的 Page Model 模式實現
- **檔案位置**:所有新開發的頁面都放在 `Pages` 資料夾中
- **Page Model 模式**:每個頁面由 `.cshtml` (視圖) 和 `.cshtml.cs` (Page Model) 兩個檔案組成
- **Layout**: 共用版面配置檔案放在 `Pages/Shared/_Layout.cshtml`，建立新頁面時，必須在 _Layout.cshtml 加上連結

## 專案概述
這是一個 ASP.NET Core Razor Pages 專案，所有新功能開發都採用 **Razor Pages Page Model** 方式實現。
 
### 目錄結構規範
```
Pages/
├── Index.cshtml           # 頁面視圖
├── Index.cshtml.cs        # Page Model
├── Privacy.cshtml
├── Privacy.cshtml.cs
├── 功能名稱.cshtml        # 新功能視圖
├── 功能名稱.cshtml.cs     # 新功能 Page Model
└── Shared/
    ├── _Layout.cshtml     # 版面配置
    └── _ValidationScriptsPartial.cshtml
```

### 開發流程

#### 新增功能時
1. **在 `Pages` 資料夾中建立 Razor Page**
   - 建立 `.cshtml` 檔案 (視圖)
   - 建立 `.cshtml.cs` 檔案 (Page Model)
   - 檔案命名：使用 PascalCase，例如 `BmiCalculator.cshtml`、`Contact.cshtml`

#### Razor Page 視圖檔案規範 (.cshtml)
```cshtml
@page
@model testBMI.Pages.功能名稱Model
@{
    ViewData["Title"] = "頁面標題";
}

<!-- 自訂樣式 -->
@section Styles {
    <link rel="stylesheet" href="~/css/功能名稱.css">
}

<div class="container">
    <h1>@ViewData["Title"]</h1>
    
    <form method="post">
        <!-- 表單內容 -->
        <div class="mb-3">
            <label asp-for="輸入屬性" class="form-label"></label>
            <input asp-for="輸入屬性" class="form-control" />
            <span asp-validation-for="輸入屬性" class="text-danger"></span>
        </div>
        
        <button type="submit" class="btn btn-primary">送出</button>
    </form>
    
    @if (Model.結果屬性 != null)
    {
        <div class="mt-3">
            <h3>結果: @Model.結果屬性</h3>
        </div>
    }
</div>

<!-- 自訂腳本 -->
@section Scripts {
    <script src="~/js/功能名稱.js"></script>
}
```

#### Page Model 檔案規範 (.cshtml.cs)
```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using System.ComponentModel.DataAnnotations;

namespace testBMI.Pages
{
    public class 功能名稱Model : PageModel
    {
        // 輸入屬性 (使用 BindProperty 進行模型繫結)
        [BindProperty]
        [Required(ErrorMessage = "此欄位為必填")]
        [Display(Name = "輸入欄位")]
        public double 輸入屬性 { get; set; }
        
        // 輸出屬性
        public string? 結果屬性 { get; set; }
        
        // GET 請求處理
        public void OnGet()
        {
            // 初始化頁面
        }
        
        // POST 請求處理
        public IActionResult OnPost()
        {
            if (!ModelState.IsValid)
            {
                return Page();
            }
            
            // 商業邏輯處理
            結果屬性 = PerformCalculation(輸入屬性);
            
            return Page();
        }
        
        // 私有方法：商業邏輯
        private string PerformCalculation(double input)
        {
            // 實作計算邏輯
            return $"計算結果: {input}";
        }
    }
}
```

## 注意事項

- ✅ **使用 Razor Pages** 在 `Pages/` 資料夾中建立新功能
- ✅ **Page Model 模式** 將頁面邏輯和視圖分離
- ✅ **使用 Tag Helpers** 進行表單繫結和驗證
- ✅ **充分利用** 已包含的 Bootstrap 和 jQuery
- ✅ **遵循** ASP.NET Core Razor Pages 最佳實踐
- ✅ **後端驗證** 在 Page Model 中實現資料驗證和商業邏輯

## 存取方式

開發的頁面可透過以下方式存取：
- Razor Pages 路由：`http://localhost:port/功能名稱`
- 例如：`http://localhost:5000/BmiCalculator`
- 根目錄頁面：`http://localhost:5000/` (Index.cshtml)

## Page Model 最佳實踐

1. **屬性繫結**：使用 `[BindProperty]` 進行自動模型繫結
2. **資料驗證**：使用 Data Annotations 進行驗證 (`[Required]`, `[Range]`, `[StringLength]` 等)
3. **OnGet/OnPost 方法**：分別處理 GET 和 POST 請求
4. **回傳類型**：
   - `void` 或 `IActionResult`：顯示當前頁面
   - `RedirectToPage()`：重導向到其他頁面
   - `Page()`：重新顯示當前頁面
5. **ViewData/TempData**：用於頁面間傳遞資料

## 總結

這個專案使用 ASP.NET Core Razor Pages 開發模式。所有新功能都應該使用 Razor Pages 的 Page Model 方式實現，將視圖 (`.cshtml`) 和邏輯 (`.cshtml.cs`) 分離，充分利用 ASP.NET Core 的後端功能，包括資料驗證、模型繫結和商業邏輯處理。

# 第3次練習題目-隨堂-QZ3
>
>學號：113111129
><br />
>姓名：呂霽芳
><br />
>作業撰寫時間：30 (mins，包含程式撰寫時間，換成自己的)
><br />
>最後撰寫文件日期：2026/11/30 
>

本份文件包含以下主題：(至少需下面兩項，若是有多者可以自行新增)
- [x] 說明內容
- [x] 其他 (可以包含心得或是想跟老師反映)

## 說明內容

開始寫說明，該說明需說明想法，
並於之後再對上述想法的每一部分將程式進一步進行展現，
若需引用程式區則使用下面方法，
若為.cs檔內程式除了於敘述中需註明檔案名稱外，
還需使用語法` ```語言種類 程式碼 ``` `，其中語言種類若是要用python則使用py，java則使用java，C/C++則使用cpp，
下段程式碼為語言種類選擇csharp使用後結果：

```csharp
public void mt_getResult(){
    ...
}
```

若要於內文中標示部分網頁檔，則使用以下標籤` ```html 程式碼 ``` `，
下段程式碼則為使用後結果：

```html
<%@ Page Language="C#" AutoEventWireup="true" ...>

<!DOCTYPE html>

<html xmlns="http://www.w3.org/1999/xhtml">
<head runat="server">
<meta http-equiv="Content-Type" ...>
    <title></title>
</head>
<body>
    <form id="form1" runat="server">
        <div>
        </div>
    </form>
</body>
</html>
```
更多markdown方法可參閱[https://ithelp.ithome.com.tw/articles/10203758](https://ithelp.ithome.com.tw/articles/10203758)

請在撰寫"說明程式與內容"該塊內容，請把原該塊內上述敘述刪除，該塊上述內容只是用來指引該怎麼撰寫內容。

1.


Ans:
建立敵人與設定標籤（11.1）：在場景中建立敵人物件，並為其設定 "Enemy" 標籤（Tag），作為後續程式辨識碰撞對象的依據。

撰寫敵人巡邏腳本（11.2）：新增 EnemyController.cs，透過設定移動速度（speed）與巡邏距離（patrolDistance），讓敵人從起始位置自動往返巡邏。

掛載腳本與測試調整（11.3 ～ 11.4）：將 EnemyController 腳本附加至敵人物件上，執行遊戲測試巡邏效果，並於 Inspector 面板微調速度與移動範圍。

實作碰撞扣血邏輯（11.5）：在玩家的 PlayerController.cs 中新增生命值變數（health = 3），並透過 OnTriggerEnter 偵測碰撞物件的 Tag；若碰到 "Coin" 則加分，若碰到 "Enemy" 則執行 health - 1（扣 1 滴血）。   
image_36b70a.png
+ 2

![alt text](p1.png)

#其他
這個作業跟敵人扣寫程式差不多，所以比較沒有太大問題
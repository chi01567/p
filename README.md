# 拾光・創作典藏｜文創系網站

文創系形象網站與歷屆學生作品榮譽牆。使用原生 HTML、CSS、JavaScript 製作，不需要建置步驟或套件安裝，可直接部署成 Render Static Site。

## 本機預覽

直接用瀏覽器開啟 `index.html`，或在專案資料夾啟動任一靜態檔案伺服器，例如：

```bash
python -m http.server 8000
```

接著瀏覽 `http://localhost:8000`。

## 上傳至 GitHub

在 GitHub 建立空白 repository，再於此資料夾執行：

```bash
git init
git add .
git commit -m "Build cultural creative department website"
git branch -M main
git remote add origin https://github.com/你的帳號/你的repository.git
git push -u origin main
```

## 部署至 Render

1. 在 Render 選擇 **New → Static Site**，連接剛建立的 GitHub repository。
2. Render 會讀取根目錄的 `render.yaml`；若手動設定，Publish Directory 請填 `.`，Build Command 留空。
3. 按 **Create Static Site**。之後推送到 `main` 的更新會自動部署。

## 編輯榮譽牆

在 `script.js` 編輯 `projects` 陣列即可新增、修改作品。每筆資料包含作品編號、年份、標題、作者、類別、標籤、圖片及作品介紹。圖片目前使用 Unsplash 圖片網址；正式上線時可替換成自己的圖片網址或放在 repository 的圖片資料夾。頁面上的聯絡信箱 `hello@example.edu.tw` 也請替換為系所實際信箱。

目前作品資料為網站版型示範內容，正式公開前請替換為已取得授權的學生作品、姓名及圖片。

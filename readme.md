# WebAR 3D 模型展示 - 完整使用指南 🎯

## 📋 功能特色

✅ **圖片追蹤** - 掃描特徵圖自動顯示 3D 模型  
✅ **旋轉動畫** - 讓模型自動繞 Y 軸旋轉  
✅ **內建動畫** - 播放 GLB 檔案內的動畫（如果有）  
✅ **互動縮放** - 點擊模型可放大/縮小  
✅ **淡入效果** - 模型出現時有平滑動畫  
✅ **響應式 UI** - 適配手機和平板裝置

---

## 🚀 快速開始

### 1. 準備檔案

需要以下 **3 個檔案**：

```
📁 你的專案資料夾/
├── ar-3d-model.html    ← 主程式（已提供）
├── model.glb           ← 你的 3D 模型
└── targets.mind        ← 特徵圖編譯檔
```

### 2. 準備 3D 模型 (GLB)

**方法 A：使用現有 GLB**
- 將你的 GLB 檔案重新命名為 `model.glb`
- 放在與 HTML 相同的資料夾

**方法 B：下載免費模型**
推薦網站：
- [Sketchfab](https://sketchfab.com/feed) - 搜尋並下載 GLB 格式
- [Poly Pizza](https://poly.pizza/) - 免費低多邊形模型
- [Quaternius](http://quaternius.com/) - 遊戲用模型

**方法 C：自己製作**
使用 Blender 匯出為 `.glb` 格式：
1. File → Export → glTF 2.0 (.glb/.gltf)
2. 選擇 GLB 格式
3. 勾選 Include Animations（如果有動畫）

### 3. 製作特徵圖 (targets.mind)

使用 **MindAR 編譯器** 將你的圖片轉換為特徵圖：

**線上工具：** https://hiukim.github.io/mind-ar-js-doc/tools/compile

**步驟：**
1. 上傳一張清晰的圖片（建議 1024x1024 以上）
2. 點擊 "Start" 編譯
3. 下載生成的 `targets.mind` 檔案
4. 放在與 HTML 相同的資料夾

**什麼樣的圖片適合當特徵圖？**
✅ 細節豐富、對比度高的圖片  
✅ 包含明顯邊角和紋理  
✅ 不是純色、漸層或對稱圖案  
❌ 避免模糊、低對比度的圖片

---

## 📤 部署到 GitHub Pages

### 方法 1：使用 GitHub 網頁介面

1. **建立 Repository**
   - 登入 GitHub
   - 點擊 "New repository"
   - 命名為 `my-ar-project`（可自訂）
   - 設為 Public
   - 點擊 "Create repository"

2. **上傳檔案**
   - 點擊 "uploading an existing file"
   - 拖曳 3 個檔案：
     - `ar-3d-model.html`
     - `model.glb`
     - `targets.mind`
   - 點擊 "Commit changes"

3. **啟用 GitHub Pages**
   - 進入 Settings → Pages
   - Source 選擇 "main" branch
   - 點擊 Save
   - 等待 1-2 分鐘

4. **訪問你的 WebAR**
   ```
   https://你的帳號.github.io/my-ar-project/ar-3d-model.html
   ```

### 方法 2：使用 Git 指令

```bash
# 建立資料夾並初始化
mkdir my-ar-project
cd my-ar-project
git init

# 複製你的 3 個檔案到這個資料夾

# 提交並推送
git add .
git commit -m "Initial AR project"
git branch -M main
git remote add origin https://github.com/你的帳號/my-ar-project.git
git push -u origin main

# 啟用 GitHub Pages（在 GitHub 網頁設定）
```

---

## 🎮 使用控制

### 🔄 旋轉按鈕（藍色）
- 點擊一次：**開始自動旋轉**
- 再點一次：**停止旋轉**
- 旋轉速度：8 秒一圈

### ▶️ 動畫按鈕（藍色）
- 點擊一次：**播放 GLB 內建動畫**
- 再點一次：**暫停動畫**
- ⚠️ 如果模型沒有動畫會彈出提示

### 👆 點擊模型
- 點擊模型本身：**放大/縮小**
- 淡入淡出效果

---

## ⚙️ 自訂設定

### 修改模型大小

在 HTML 中找到這行：
```html
<a-entity 
    id="model"
    scale="0.5 0.5 0.5"    ← 改這裡
```

- `0.5` = 原始大小的 50%
- `1.0` = 原始大小
- `2.0` = 放大 2 倍

### 修改模型位置

```html
position="0 0 0"
```
- 第一個數字：左右 (X 軸)
- 第二個數字：上下 (Y 軸)
- 第三個數字：前後 (Z 軸)

例如：`position="0 0.2 0"` 會讓模型上升

### 修改旋轉速度

找到這段：
```javascript
modelEl.setAttribute('animation__rotate', {
    property: 'rotation',
    to: '0 360 0',
    dur: 8000,    ← 改這裡（毫秒）
```

- `8000` = 8 秒
- `4000` = 4 秒（更快）
- `16000` = 16 秒（更慢）

### 使用多個模型

如果你想在同一個特徵圖上顯示多個模型：

```html
<a-entity id="arTarget" mindar-image-target="targetIndex: 0">
    <!-- 模型 1 -->
    <a-entity 
        gltf-model="#model3d"
        position="-0.3 0 0"
        scale="0.3 0.3 0.3">
    </a-entity>
    
    <!-- 模型 2 -->
    <a-entity 
        gltf-model="#model3d2"
        position="0.3 0 0"
        scale="0.3 0.3 0.3">
    </a-entity>
</a-entity>
```

記得在 `<a-assets>` 中也要加入第二個模型！

---

## 🐛 常見問題

### ❌ 模型不顯示

**原因 1：檔案路徑錯誤**
- 檢查 `model.glb` 是否在正確位置
- 檢查檔名大小寫是否一致

**原因 2：GLB 檔案損壞**
- 用 [glTF Viewer](https://gltf-viewer.donmccurdy.com/) 測試你的 GLB
- 確認瀏覽器 Console 有沒有錯誤訊息

**原因 3：模型太大**
- 壓縮你的 GLB 檔案（建議 < 10MB）
- 使用 [glTF-Pipeline](https://github.com/CesiumGS/gltf-pipeline) 壓縮

### ❌ 追蹤不穩定

**解決方法：**
1. 使用對比度更高的特徵圖
2. 確保充足的光線
3. 保持相機穩定，距離 20-50 公分
4. 調整 filterMinCF 和 filterBeta 參數（在 HTML 中）

### ❌ 動畫按鈕沒反應

**原因：** 你的 GLB 沒有內建動畫

**解決方法：**
1. 在 Blender 中為模型添加動畫
2. 匯出時勾選 "Include Animations"
3. 或者只使用旋轉功能（不需要內建動畫）

### ❌ 手機相機打不開

**原因：** 瀏覽器沒有相機權限

**解決方法：**
1. 必須使用 **HTTPS** 連線（GitHub Pages 預設是 HTTPS）
2. 在瀏覽器設定中允許相機權限
3. 重新整理頁面

---

## 🎨 進階功能

### 1. 添加光影效果

在 `<a-scene>` 中加入燈光：

```html
<a-entity light="type: ambient; intensity: 0.5"></a-entity>
<a-entity light="type: directional; intensity: 1" position="1 1 1"></a-entity>
```

### 2. 加入點擊音效

在 `<a-assets>` 中加入音檔：
```html
<audio id="clickSound" src="./click.mp3"></audio>
```

在 JavaScript 中加入：
```javascript
const clickSound = document.getElementById('clickSound');
modelEl.addEventListener('click', () => {
    clickSound.play();
});
```

### 3. 改變背景顏色

```html
<a-scene background="color: #87CEEB">  ← 天空藍
```

### 4. 使用多個特徵圖

編譯多個圖片到 `targets.mind`，然後：

```html
<!-- 特徵圖 1 -->
<a-entity mindar-image-target="targetIndex: 0">
    <a-entity gltf-model="#model1"></a-entity>
</a-entity>

<!-- 特徵圖 2 -->
<a-entity mindar-image-target="targetIndex: 1">
    <a-entity gltf-model="#model2"></a-entity>
</a-entity>
```

---

## 📚 參考資源

- **MindAR 文件**: https://hiukim.github.io/mind-ar-js-doc/
- **A-Frame 文件**: https://aframe.io/docs/
- **GLB 查看器**: https://gltf-viewer.donmccurdy.com/
- **Blender 下載**: https://www.blender.org/download/

---

## 💡 小技巧

1. **測試模型**: 上傳前先用 glTF Viewer 確認模型正常
2. **優化大小**: 使用 gltf-pipeline 壓縮模型
3. **特徵圖選擇**: 避免使用對稱或單色圖片
4. **光線環境**: 在明亮環境下追蹤更穩定
5. **瀏覽器**: 推薦使用 Chrome 或 Safari
6. **尺寸調整**: 根據特徵圖大小調整模型 scale

---

## 🎉 成功案例

你可以這樣使用 WebAR：
- 📦 產品展示卡片
- 🎓 教育互動教材
- 🎁 創意賀卡
- 🏛️ 博物館導覽
- 🎮 遊戲宣傳
- 🎨 藝術作品展覽

---

## ❓ 需要幫助？

如果遇到問題：
1. 檢查瀏覽器 Console (F12) 的錯誤訊息
2. 確認所有檔案都已上傳且路徑正確
3. 測試 GLB 檔案是否有效
4. 確認使用 HTTPS 連線

祝你創作愉快！🚀

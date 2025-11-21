# 🌍 GlobeMust - 互動式 3D 地球儀

一個酷炫的互動式 3D 地球儀專案，使用 Globe.gl 打造，具備國家選取、爆炸特效和音效等功能。

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## ✨ 功能特色

- 🌍 **逼真的 3D 地球模型** - 高品質地球貼圖與地形起伏效果
- 🔄 **自動旋轉動畫** - 流暢的地球自轉效果
- 🗺️ **國家界線顯示** - 清晰的青色國家邊界
- 🖱️ **互動操作** - 支援滑鼠拖曳旋轉、滾輪縮放
- 🎯 **國家選取** - 點擊國家會以淡粉色高亮顯示
- 💥 **爆炸特效** - 點擊時產生隕石爆炸動畫效果
- 🔊 **音效系統** - 逼真的爆炸音效（使用 Web Audio API）
- 🇹🇼 **繁體中文顯示** - 顯示國家中文名稱和首都
- ⭐ **星空背景** - 美麗的星空背景營造太空氛圍

## 🎬 功能展示

### 國家選取與資訊顯示
點擊任何國家：
- 該國家會變成淡粉色並浮起
- 左上角顯示國家名稱和首都（繁體中文）
- 觸發酷炫的隕石爆炸特效
- 播放震撼的爆炸音效

### 互動操作
- **旋轉**：按住滑鼠左鍵拖曳
- **縮放**：滾動滑鼠滾輪
- **平移**：按住滑鼠右鍵拖曳

## 🚀 快速開始

### 方式 1：直接打開（最簡單）

1. 下載或複製 `index.html`
2. 用瀏覽器直接打開檔案
3. 確保有網路連線（需載入地球貼圖）

### 方式 2：使用本機伺服器（推薦）

使用 Python：
```bash
python -m http.server 8000
```

使用 Node.js：
```bash
npx http-server
```

然後開啟瀏覽器前往 `http://localhost:8000`

## 🛠️ 技術架構

### 核心技術
- **Globe.gl** - 3D 地球視覺化函式庫
- **Three.js** - WebGL 3D 渲染引擎（Globe.gl 的底層）
- **TopoJSON** - 地理資料格式處理
- **Web Audio API** - 音效合成

### 資料來源
- **地球貼圖**：NASA Blue Marble
- **地形資料**：Earth Topology
- **國家界線**：World Atlas

## 📦 專案結構

```
GlobeMust/
├── index.html          # 主程式檔案（包含 HTML、CSS、JavaScript）
└── README.md           # 專案說明文件
```

## 🎨 自訂設定

在 `index.html` 中可以調整以下參數：

### 旋轉速度
```javascript
world.controls().autoRotateSpeed = 0.5;  // 調整數值改變速度
```

### 選取顏色
```javascript
.polygonCapColor(feat => feat === selectedCountry ? 'rgba(255, 182, 193, 0.7)' : 'rgba(0, 0, 0, 0)')
```

### 爆炸效果
```javascript
const particleCount = 25;  // 粒子數量
const distance = 60 + Math.random() * 40;  // 爆炸半徑
```

## 🌐 支援的國家

目前已包含 50+ 個國家的繁體中文翻譯，包括：
- 🇹🇼 台灣（台北）
- 🇯🇵 日本（東京）
- 🇺🇸 美國（華盛頓特區）
- 🇬🇧 英國（倫敦）
- 🇫🇷 法國（巴黎）
- 🇩🇪 德國（柏林）
- 🇨🇳 中國（北京）
- 🇰🇷 南韓（首爾）
- 等等...

未包含的國家會顯示英文名稱。

## 🎯 使用範例

### 基本使用
1. 打開頁面
2. 等待地球載入完成
3. 點擊任何國家
4. 欣賞爆炸特效和國家資訊

### 添加更多國家
在 `countryData` 物件中加入：
```javascript
'Country Name': { name: '中文名稱', capital: '首都名稱' }
```

## 🔧 瀏覽器相容性

- ✅ Chrome / Edge (推薦)
- ✅ Firefox
- ✅ Safari
- ⚠️ 需要支援 WebGL 和 Web Audio API

## 📄 授權

MIT License - 自由使用、修改和分發

## 🤝 貢獻

歡迎提出問題或貢獻程式碼！

## 📞 聯絡資訊

如有問題或建議，歡迎開 Issue。

## 🙏 致謝

- [Globe.gl](https://globe.gl/) - 優秀的 3D 地球視覺化函式庫
- [Three.js](https://threejs.org/) - 強大的 WebGL 引擎
- [World Atlas](https://github.com/topojson/world-atlas) - 地理資料來源

---

⭐ 如果喜歡這個專案，請給一顆星星！

# SMT组装宣传网页使用指南

## 如何添加图片和二维码

### 1. 准备图片文件
将您的图片文件（如生产线照片、二维码图片等）放入项目文件夹中。建议创建一个 `images` 文件夹来组织所有图片：

```
项目文件夹/
├── images/
│   ├── production-line-1.jpg
│   ├── production-line-2.jpg
│   ├── production-line-3.jpg
│   ├── wechat-qr.png
│   └── whatsapp-qr.png
├── index.html
├── index-en.html
├── styles.css
└── script.js
```

### 2. 替换生产线图片

在 `index.html` 和 `index-en.html` 中，找到生产线展示部分的图片占位符：

```html
<!-- 中文页面中的图片占位符 -->
<div class="production-image">
    <span>贴片机工作现场</span>
</div>

<!-- 英文页面中的图片占位符 -->
<div class="production-image">
    <span>Pick-and-Place Machine</span>
</div>
```

替换为实际图片：

```html
<!-- 替换为实际图片 -->
<div class="gallery-item">
    <img src="images/production-line-1.png" alt="贴片机工作现场" class="production-image">
</div>
```

### 3. 替换二维码图片

在联系信息部分，找到二维码占位符：

```html
<!-- 中文页面微信二维码 -->
<div class="qr-code-placeholder">
    <span>微信二维码</span>
</div>

<!-- 英文页面WhatsApp二维码 -->
<div class="qr-code-placeholder">
    <span>WhatsApp QR Code</span>
</div>
```

替换为实际二维码图片：

```html
<!-- 替换微信二维码 -->
<div class="qr-code-section">
    <h4>微信咨询</h4>
    <img src="images/wechat-qr.png" alt="微信二维码" class="qr-code-image">
    <p>扫描二维码添加微信</p>
</div>

<!-- 替换WhatsApp二维码 -->
<div class="qr-code-section">
    <h4>WhatsApp Consultation</h4>
    <img src="images/whatsapp-qr.png" alt="WhatsApp QR Code" class="qr-code-image">
    <p>Scan QR code to contact via WhatsApp</p>
</div>
```

### 4. 添加图片样式（如果需要）

在 `styles.css` 中添加图片样式：

```css
/* 生产线图片样式 */
.production-image {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 12px;
}

/* 二维码图片样式 */
.qr-code-image {
    width: 150px;
    height: 150px;
    border-radius: 12px;
    display: block;
    margin: 0 auto 1rem;
}
```

### 5. 图片文件命名建议

- 生产线图片：`production-line-1.jpg`, `production-line-2.jpg`, `production-line-3.jpg`
- 微信二维码：`wechat-qr.png`
- WhatsApp二维码：`whatsapp-qr.png`

### 6. 图片格式建议

- **生产线照片**：使用 JPG 格式，质量适中（文件大小 100-500KB）
- **二维码**：使用 PNG 格式，确保清晰度

### 7. 测试图片显示

替换完成后，刷新网页查看图片显示效果。如果图片不显示，请检查：
- 文件路径是否正确
- 文件名是否拼写正确
- 图片文件是否已放入正确目录

## 其他自定义选项

### 修改公司信息
在 `index.html` 和 `index-en.html` 中修改：
- 公司名称和logo
- 联系电话和邮箱
- 公司地址
- 服务内容描述

### 修改颜色主题
在 `styles.css` 中修改颜色变量：
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #1d4ed8;
    --text-color: #333;
}
```

## 技术支持

如果遇到任何问题，请检查：
1. 所有文件路径是否正确
2. 图片文件格式是否支持
3. 浏览器控制台是否有错误信息

网页设计采用了现代响应式布局，确保在手机、平板和电脑上都能良好显示。

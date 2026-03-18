# 个人博客网站

这是一个简洁美观的个人博客网站模板，采用现代网页设计技术开发。

## 文件结构

```
blog-dist/
├── index.html    # 主页面
├── style.css     # 样式文件
└── script.js     # 交互脚本
```

## 如何运行

### 本地预览

1. 确保已安装Python
2. 在命令行中运行：
   ```
   python -m http.server 8000
   ```
3. 在浏览器中访问：http://localhost:8000

### 直接打开

双击 `index.html` 文件即可在浏览器中预览。

## 部署上线

### 方式一：GitHub Pages
1. 创建GitHub仓库
2. 将文件上传到仓库
3. 在仓库设置中启用GitHub Pages

### 方式二：Vercel
1. 将文件上传到GitHub
2. 在Vercel中导入仓库
3. 自动部署完成

### 方式三：Netlify
1. 将文件压缩为ZIP
2. 在Netlify中上传ZIP包
3. 自动解压部署

## 自定义修改

- 修改文章：在 `index.html` 中编辑 article 标签内容
- 修改样式：在 `style.css` 中调整CSS属性
- 修改功能：在 `script.js` 中添加JavaScript代码

## 浏览器支持

- Chrome (最新版本)
- Firefox (最新版本)
- Safari (最新版本)
- Edge (最新版本)

## 许可证

MIT License

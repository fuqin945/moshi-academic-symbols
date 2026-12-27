# 墨式学术符号

一个轻量的 Windows 桌面工具，用来查找、组合和复制学术公式与符号。

## 功能

- 按数学、希腊字母、逻辑与集合、统计、物理和常用公式分类浏览
- 全局搜索符号、公式名称和关键词
- 点击卡片复制单个符号；点击「＋」将符号插入编辑台
- 复制组合表达式或 LaTeX 定界格式
- 在本机保存最近复制记录

## 开发

需要 Node.js 22 或更高版本。

```powershell
npm install
npm start
```

生成 Windows 安装版和便携版：

```powershell
npm run dist
```

也可以在 GitHub Actions 页面运行 Windows 构建工作流；推送 `v*` 标签会自动发布 Release。

## License

MIT

# Orispin Report · 客户诊断报告门户

部署在 https://report.orispin.com

## 目录结构

```
report-site/
├── index.html              # 首页（客户列表）
├── reports/
│   ├── index.html          # 转发用（重定向到首页）
│   └── nwt/
│       └── index.html      # 安康新伟泰 · 诊断报告
└── vercel.json             # Vercel 配置
```

## 添加新客户

1. 在 `reports/` 下创建 `客户缩写/` 文件夹
2. 放入 `index.html`
3. 更新 `reports/index.html` 添加卡片链接
4. 更新 `index.html` 添加卡片链接

推送到 GitHub → Vercel 自动部署。

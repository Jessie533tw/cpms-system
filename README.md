# 建設公司發包管理系統 (Construction Procurement Management System)

## 🎯 系統概述

完整的建設公司發包採購管理系統，涵蓋從工程數量計算到採購執行的全流程管理。

## ✨ 核心功能

- 📊 **工程數量計算** - 依據設計圖、施工圖進行數量計算
- 📋 **詢價管理** - 多廠商詢價與報價收集系統
- 📈 **比價分析** - 自動化報價比較與決標流程
- 📦 **採購管理** - 採購單生成與執行追蹤
- 📅 **進度追蹤** - Gantt 圖表與里程碑管理
- 📑 **報表系統** - 完整的業務分析報表
- 🔐 **權限控制** - JWT + RBAC 安全架構

## 🏗️ 技術架構

- **前端**: React 18 + TypeScript + Ant Design
- **後端**: Node.js + Express + MySQL
- **認證**: JWT + RBAC 權限控制
- **部署**: Docker + Zeabur 雲端平台

## 🚀 快速開始

### 本地開發

```bash
# 後端啟動
cd server
npm install
npm run dev

# 前端啟動
cd client
npm install
npm run dev
```

### Docker 部署

```bash
docker-compose up -d
```

## 🌐 雲端部署

系統已完整配置 Zeabur 雲端部署：

1. 部署 MySQL 資料庫
2. 部署後端 API (`server` 目錄)
3. 部署前端應用 (`client` 目錄)

## 🔑 測試帳號

- **用戶名**: admin
- **密碼**: admin123

## 📋 專案結構

```
cpms-system/
├── server/          # 後端 API
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── client/          # 前端應用
│   ├── src/
│   ├── Dockerfile
│   └── package.json
├── zeabur.json      # Zeabur 部署配置
└── docker-compose.yml
```

## 📞 技術支援

完整的建設業發包管理解決方案，支援完整的業務流程自動化。

---

🚀 Generated with [Claude Code](https://claude.ai/code)

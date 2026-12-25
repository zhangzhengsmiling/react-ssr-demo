# react-ssr-demo

React 服务端渲染（SSR）示例项目。基于 Express + React + Redux + React Router，客户端与服务端通过 Webpack 分别打包。

## 功能

- 服务端渲染
- 客户端 hydration
- 路由与状态管理（React Router + Redux）
- 图表/动画库集成（d3、echarts）
- antd UI 组件

## 快速开始

```bash
yarn install
yarn dev       # 并行构建 client/server 并启动 nodemon
```

## 目录结构

- `client/` — 客户端入口
- `server/` — 服务端入口
- `common/` — 公共代码
- `config/` — Webpack 配置（client / server）
- `containers/` — 页面组件
- `template/` — HTML 模板
- `utils/` — 工具函数

## 技术栈

- React / React Router / Redux
- Express
- Webpack

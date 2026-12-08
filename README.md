# 无畏契约 · 战术射击新纪元（粉丝网站）

一个基于原生 HTML / CSS / JavaScript 的《无畏契约》（VALORANT）主题粉丝站点，汇集干员、武器、地图、枪械皮肤与赛事战队套装等展示内容。

## 本地预览

无需构建或安装依赖，直接用浏览器打开根目录下的 `index.html` 即可；也可以在该目录启动一个静态服务器：

```powershell
# 任选其一
python -m http.server 8000
npx serve .
```

然后访问 <http://localhost:8000>。

## 目录结构

```
valorant-fan-site/
├── index.html        # 站点主页（页面结构 + 样式 + 交互脚本）
└── assets/           # 干员 / 武器 / 地图 / 皮肤 / 赛事图片资源
```

## 说明

- 本项目为个人学习与兴趣展示用途，画面与素材版权归 Riot Games 及相关赛事方所有。
- 页面为纯静态实现，不依赖后端服务。

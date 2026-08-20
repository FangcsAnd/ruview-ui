# RuView 实时传感数据面板

基于 [RuView](https://github.com/ruvnet/RuView) 的实时传感数据 Web 界面，部署在 GitHub Pages 供公网访问。

## 页面

- **`vitals.html`** — 实时数据面板：生命体征（呼吸率/心率）、存在检测、人数、信号特征、预警信号、整晚历史记录（趋势图 + CSV 导出）
- `index.html` — 主仪表盘
- `observatory.html` — 观测站

## 公网访问实时数据

GitHub Pages 是静态托管，**实时数据需要连接你电脑上运行的 sensing-server**。

### 方法：内网穿透（推荐 Cloudflare Tunnel / ngrok）

1. 在电脑上运行 sensing-server（绑定 `0.0.0.0:3000`）：
   ```bash
   cd v2
   ./target/debug/sensing-server --http-port 3000 --ws-port 3001 \
     --udp-bind 0.0.0.0 --udp-allow 192.168.1.0/24 \
     --bind-addr 0.0.0.0
   ```
2. 用内网穿透暴露 3000 端口，获得公网地址，例如：
   ```bash
   npx localtunnel --port 3000   # 或 cloudflared tunnel --url http://localhost:3000
   ```
3. 打开 `vitals.html?server=https://你的穿透地址`，或在页面右上角 ⚙ 设置里填入服务器地址，保存后刷新。

> 注意：ESP32 的 CSI 数据先发到电脑（`target_ip:5005`），再由 sensing-server 通过 WebSocket 转发。公网访问时电脑需保持运行。

## 部署到 GitHub Pages

```bash
git init
git add .
git commit -m "RuView UI dashboard"
gh repo create ruview-ui --public --source=. --push
gh api repos/FangcsAnd/ruview-ui/pages \
  -f build_type=legacy -f source_branch=main -f source_path=/ -X POST
```

访问 `https://FangcsAnd.github.io/ruview-ui/vitals.html`

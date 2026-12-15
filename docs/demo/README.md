# Connect Store · 省流量演示素材

10s 的 HITL 下单审批闭环（商品列表 `/` → 进入「AI 导购」→ 用户下单 → `placeOrder` 审批卡 → 确认下单 → 订单号回执）。
录制使用仓库自带的确定性 mock BFF（`e2e/mock-bff.mjs`）＋本地冻结商品快照（`server/data/products.json` + 订单夹具），
**不调用真实 LLM**，所以可重复、零成本、无隐私数据。

| 文件                           | 规格                    |   大小 | 用途                                    |
| ------------------------------ | ----------------------- | -----: | --------------------------------------- |
| `connect-store-hitl-demo.gif`  | 640×400 · 10fps · 10s   | 541 KB | GitHub README / 飞书聊天内联播放        |
| `connect-store-hitl-demo.mp4`  | 960×600 · 15fps · H.264 |  72 KB | 面试邮件、微信/招聘平台附件（最省流量） |
| `connect-store-hitl-demo.webm` | 1280×800 · 25fps · VP8  | 210 KB | 网页 `<video>` 源（高清晰度）           |
| `poster.jpg`                   | 960×600                 |  27 KB | 视频封面 / 静态预览                     |

带宽排序：**MP4 (72 KB) < WebM (210 KB) < GIF (541 KB)**。招聘系统/IM 优先发 MP4；
需要「点开就动」的静态场景（README、文档）用 GIF。

## 复现

1. 启动 `npm run dev` 与 `node e2e/mock-bff.mjs`（Playwright 默认配置即走 mock）。
2. 用 Playwright 录制 1280×800 浏览器视频：先访问 `/` 展示商品列表并点击「AI 导购」进入 `/assistant`；对 `/api/chat` 请求体末条 user 消息追加 `__e2e_order__` 场景标记，
   并 mock catalog API 返回 `server/data/products.json` 切片＋`p-order-1` / `p-order-2`，让界面同时展示真实目录卡片与中文下单审批明细。
3. `ffmpeg` 裁剪并转码：
   - WebM：裁剪掉首屏图片加载段，保留 ~10s 完整闭环（`-c:v libvpx -crf 22 -b:v 0`）
   - MP4：`-c:v libx264 -pix_fmt yuv420p -vf "fps=15,scale=960:-2" -crf 30 -movflags +faststart`
   - GIF：`fps=10,scale=640:-1` + `palettegen/paletteuse`
   - 海报：截审批卡帧（约 4.5s）。

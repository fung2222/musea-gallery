# MUSEA Gallery — HANDOVER（唯一入口・2026-12-31）

> 接手先讀本文。設計規範見 `docs/MUSEA-DESIGN-SYSTEM.md`；規則／CI 提示見 `AGENTS.md`。
> 舊文件（`docs/MUSEA-GALLERY-HANDOVER-2026-12-25.md`、`docs/MUSEA-2.0-UX-ARCHITECTURE-REVIEW.md`、`docs/MUSEA-UI-AUDIT-HANDOVER-2026-12-25.md`）已刪除，內容併入本文；git history 可查。
> 狀態：**Release Freeze（2026-12-28 起）** — 唔加新功能、唔改 API／資料結構／權限架構、唔重新設計 UI、唔改會員作品或畫廊資料；未經 Roy 批准唔部署 Production。只處理已確認重大安全問題／阻斷性錯誤／資料損壞。

## 0. 一秒睇現況

| 項目 | 值 |
|---|---|
| 網站（live） | https://musea-gallery.musea-gallery.workers.dev/ |
| API | https://musea-gallery-api.musea-gallery.workers.dev |
| Repo | `https://github.com/fung2222/musea-gallery`（`main`，PR-only 保護） |
| 主持 | **Roy（GitHub @fung2222）** — 唯一可 push 身分 |
| 前端 | `index.html`、`en.html`（兩個檔各自 SPA，HTML＋CSS＋原生 JS；`css` 內嵌） |
| 部署 | 前端：Cloudflare Workers Static Assets（`cloudflare/site/`，assets = repo 根目錄）；API：Worker `musea-gallery-api`（`cloudflare/worker/`） |
| 後台 | Cloudflare D1（`musea-gallery`）＋ KV `ARTWORKS`（作品圖）／`OAUTH_KV`（舊 state，未用） |
| 資料 | `data/gallery.json`（items）、`data/featured.json`（首頁精選 id）、`data/auto.json`、`data/backend.json` |
| 舊網址 | `https://fung2222.github.io/musea-gallery/` → 自動轉址 |
| SW | `sw.js` `CACHE = "musea-v57"`（network-first） |
| 每日自動 | cron `730bc80fccdc` 08:00（Muse）＋ 每日 Gemini＋Grok 各一張（NAS Chrome `chrome-agent` CDP 9223；script `/opt/data/scripts/musea_daily.py`，經 PR 入 repo） |

## 1. 產品

共享 AI 畫廊：每位成員用自己喜歡嘅 AI 創作 **9:16 手機桌布**，放圖＋提示詞上同一面牆，互相睇、互相 copy 提示詞。無每日挑戰、積分、排行榜、遊戲機制。

- 分頁：**首頁**（預設）／**全部**／**我的畫廊**／**規則**
  - 首頁：FEATURED ARTWORK（9:16 大圖；`data/featured.json` 指定 id → 否則按日期輪選）、LATEST CREATIONS（最新 6 張）、CREATORS
  - 全部：篩選 chip（全部作品／最新作品／按作者）、每格「作者 · MM/DD」＋「複製提示詞」
  - 我的畫廊：頭像／統計；「管理」模式 → 每格「置頂｜改｜刪」＋長按拖拉；空白畫廊引導上載
  - 規則：新手引導、四本手冊（使用者 6 段、FAQ 12 題、提示詞 5 段、AI 1 段）、quick start
- Viewer：左右滑動、鍵盤（Enter 開／→ 下一張／Esc 關）、沉浸模式（tap）、複製提示詞
- 視覺：炭黑底＋香檳金、幾何菱形 mark、9:16 密格；桌面 ≥820px main 1080px 置中；全站無 emoji

## 2. 帳號／權限

- 登入：**GitHub OAuth**（scope `read:user`），state 存 D1（10 分鐘）＋HttpOnly/Secure/SameSite=Lax cookie＋原子 DELETE 防重放；callback 即時 revoke GitHub token；session = HMAC-SHA256（`SESSION_SECRET` ≥32 字、30 日 exp、cookie 記住 30 日）。
- 會員：D1 `members`（owner_key：`roy`、`nyck`；`github_id`）。
- API 權限（worker `src/index.js`）：
  - `/api/me` 要有效 session＋D1 member，否則 401
  - `/api/upload` 要登入；每人每日 20 件（按 `created_at` rolling 24h 計）
  - PATCH／DELETE／order：`owner_key` 必須對上（否則 403）；order 要求 ids 剛好 = 自己全部作品
  - Roy 控制：`authOwner` 由 `/api/me` 設定；`autoBar`／`autoRow` 只 `authOwner==="roy"` 見到
- Secrets 只存 Worker（`SESSION_SECRET`、`GITHUB_CLIENT_SECRET` 等）；**唔准入 repo**。

## 3. 資料

- `data/gallery.json`：items（id、owner、media、prompt、at、ord、model、avatar 等在 members）— 現時 40+ 件（2026-12 起由 D1 記錄；repo 檔為同步副本）
- 圖片：既有圖 `media/`（repo，GitHub raw 提供）；新上載 → KV `ARTWORKS`，經 `/media/<id>` 讀
- `data/featured.json`：`{"id":"roy-..."}` 指定首頁精選（撳 `pickFeatured()` 讀 `FEATURED_ID`）；冇檔／id 唔存在 → 退回日期輪選
- `data/auto.json`：每日自動畫家設定；`data/backend.json`：apiBase
- ⚠️ **玩家資料（gallery items、media/）唔准亂動**（除非 Roy 明確叫）

## 4. 部署／出貨（唯一途徑）

```bash
# 前端（index.html / en.html / sw.js / data / media）
cd cloudflare/site && npx wrangler deploy     # assets 由 repo 根目錄 upload

# API Worker（cloudflare/worker/src/index.js）
cd cloudflare/worker && npx wrangler deploy
npx wrangler d1 migrations apply musea-gallery --remote   # 有 migration 時
```

- 所有 code／文件改動走 **PR**（main 有 ruleset：必須 PR；`guard.py` 只信任 fung2222）；合併後再 `wrangler deploy` 才生效。
- `tools/validate.py`、`tools/check_inline_js.py` 本地檢查；CI：`.github/workflows/validate.yml`、`join.yml`、`worker-validate.yml`。
- 改前端要 bump `sw.js` `CACHE`（network-first，但 bump 清舊 cache）。
- `_headers`：nosniff、Referrer-Policy、CSP Report-Only。

## 5. 檔案地圖

```
index.html  en.html        前端兩個 SPA
sw.js  manifest.json  _headers  .assetsignore
data/                      gallery.json / featured.json / auto.json / backend.json
media/                     作品圖、icon、avatar
cloudflare/site/           wrangler.toml（assets = repo 根）
cloudflare/worker/         wrangler.toml + src/index.js + migrations/ + README.md
docs/MUSEA-DESIGN-SYSTEM.md
tools/                     validate.py / check_inline_js.py / guard.py / join.py / test_*.py
AGENTS.md  CHANGELOG.md  README.md
```

## 6. 每日自動／cron（agent 側）

- **MUSEA 每日兩張（Gemini＋Grok）**：cron `730bc80fccdc` 每日 08:00；用 NAS `chrome-agent`（CDP `http://192.168.68.76:9223`）開 Gemini／Grok 出圖；`/opt/data/scripts/musea_daily.py` 經 PR 上載（`ONLY=Gemini`／`ONLY=Grok` 可單跑）。
- **Muse 自動**：另一支 auto job 定時更新 `data/auto.json` 同出圖（PR #6x）。
- 撞 id 處理：每日 ids 用 `roy-YYYYMMDD-NN`（`next_ids()` 自動數）；兩個 job 同時跑會共用 id。
- `chrome-agent` 容器停咗會 `ECONNREFUSED 9223` → 重啟容器（見 skill `musea-gallery-design`）。

## 7. 已知風險／未做（Freeze 期間保留清單）

- ⚠️ **Production 真實雙 OAuth Session 跨會員測試未完成**。本地用同一份 Worker 代碼＋兩個獨立測試 session 完成跨會員授權測試（18 項 / 34 checks PASS），但不能等同 Production 雙 OAuth 端到端測試。
- 登出只清 localStorage（session cookie 未 revoke）；KV 刪除失敗會有孤兒物件；未有 rate limit。
- 低風險 a11y：5 個 dialog 已有 aria-label；頁面 h1 已加。
- 未做（3.1+）：相簿、搜尋／按作者篩選、「今日推薦」、提示詞一鍵生成同款、縮圖／分頁。
- CSP 仍係 Report-Only。

## 8. 紅線

- Release Freeze 期間未經 Roy 批准唔好改功能／API／schema／UI／會員資料／部署 Production。
- 玩家資料（`data/gallery.json` items、`media/`）唔准亂動。
- Secrets／token 唔准入 repo。
- 前端或 API 改完要 `wrangler deploy` 才生效；**認 live**（curl／Playwright）唔好靠估。
- 改設計前讀 `docs/MUSEA-DESIGN-SYSTEM.md`；改完用 390×844＋iPhone UA 真瀏覽器截圖 vision 自己睇。

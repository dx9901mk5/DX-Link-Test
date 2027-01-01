# DX 直連測速（DX Link Test）

測試手機能分給平板多少網速的小工具。手機和平板用 Wi-Fi Direct 直接相連，不需要 root、手機熱點或路由器。

**下載：** [最新版 APK](https://github.com/dx9901mk5/DX-Link-Test/releases/latest)（Android 10 以上，手機和平板都要裝）

## 使用方式
1. 兩台都安裝並打開 Wi-Fi。Android 12 以下還要開啟定位。
2. 手機按「開始分享」，畫面會出現 8 位數配對碼。
3. 平板輸入配對碼，選一種測試：
   - **只測直連**：不用行動數據。
   - **完整測試**：再測手機自己上網，以及平板經手機上網，最多約用 300 MB 行動數據。
4. 結果會指出哪一段最慢，也會用通話大小的封包測 LINE 這類通話的品質（延遲、抖動、掉包）。

測試時請讓兩台的畫面都開著。

## 更新
App 打開時會自動檢查並下載新版。第一次要允許它安裝更新；Android 12 以上，之後多半可以直接更新。

## 隱私
沒有帳號、廣告或追蹤。完整測試會連到 Cloudflare 的測速網站（speed.cloudflare.com、stun.cloudflare.com），檢查更新會連到 GitHub。

---
A small tool that measures how fast a phone can share its connection with a tablet over Wi-Fi Direct. No root needed. The app is in Traditional Chinese.

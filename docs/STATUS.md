# 狀態（GW fork）

## 目前進度
- 分支 `gw`（從上游 987f28a 開出）：伺服器位址填 `gateway`/`auto` 時自動用 Wi-Fi 預設閘道 IPv4；預設值改為 `gateway`。
- debug 版套件名稱加 `.gw`、App 名稱「5G Proxy Client GW」，可與原版並存。
- 主畫面改版（MainActivity.buildUi／updateStatus）：最上面是狀態卡（灰＝未連線、黃＝連線中、綠＝已連線並顯示實際 IP、紅＝錯誤），下面是大的藍色啟動／紅色停止按鈕；伺服器、隧道模式用分組卡片；DNS、認證、其他、設定檔收進「進階設定」，預設收起，展開狀態存在偏好設定 ui_advanced_expanded。
- TunSocksService 新增 currentServerIp，給狀態卡顯示實際連到的 IP。
- 已確認 `./gradlew assembleDebug`（JDK 17）可編譯。
- 自動重連改成固定 3 秒（原本 10s→20s→…→300s 遞增）；修正重連成功後狀態卡停在「N 秒後自動重連」不變綠的問題（原專案就有的 bug）。實機停 Pro 再開確認：每 3 秒重連，Pro 回來後自動變回「隧道已啟用」。
- 自動判別有沒有 Pro（2026-11-23）：開隧道前先對 gateway:埠做 SOCKS5 打招呼，Pro 不在就不開隧道（網路照常走 Wi-Fi），服務與通知留著「等待 Pro」，每 10 秒＋換 Wi-Fi 時檢查，Pro 出現自動接上；運作中 Pro 不見（看門狗重連前探測失敗，或連續 2 次定時探測失敗）就關隧道回到等待。按停止才完全結束。V2126 連家裡 Wi-Fi 實測：顯示「等待 Pro」、沒有 VPN、網路正常。2026-11-24 V2126 在 X200 Pro 熱點上實測：Pro 停掉時 15:26:51 自動關隧道回到「等待 Pro」，Pro 再啟動時 15:35:50 自動接上。
- 首頁固定一頁（2026-11-23，/ui 12 點全做）：鎖直式；拿掉標題列；狀態卡 → 連線摘要卡（Pro 手機位址＝實際閘道 IP:埠、模式一句話，點一下開「連線設定」）→ [連線設定][進階設定] → 主按鈕在最下面（按下微縮＋震動）。連線設定、進階設定改成從下往上滑出的面板。連不上時狀態卡寫出實際連的 IP 並問「是不是沒連到 Pro 手機的熱點？」＋「Wi-Fi 設定 ›」。模式改一排三格切換鈕；「選擇 App（已選 N 個）」只在非全部模式出現；術語改白話；設定檔的儲存／刪除／匯出／匯入收進「⋯」選單；拿掉 emoji。V2126 實機截圖確認首頁與兩個面板。
- 2026-11-21 實機驗證成功（vivo V2126 連手機熱點、手機跑 5G Proxy Pro）：gateway 自動抓到閘道、狀態卡顯示綠色「已連線」。

- 摘要卡顯示這台 IP（2026-11-24）：「自動用 Wi-Fi 閘道 · 這台 10.63.154.76」，方便跟 Pro 的「誰在用」對照。V2126 實機確認。

- 跟 Pro 報名（2026-11-24）：探測 Pro 時，不用認證就順便 CONNECT「<8碼ID>.<名字hex>.gw-id.invalid」，ID 第一次用時亂數產生後固定，名字取系統裝置名稱（沒有就型號），讓 Pro GW 的「誰在用」認得這台；原版 Pro 只會當連線失敗，不影響探測結果。單元測試通過。V2126＋X200 Pro 實測：ID ea86c8dc 被 Pro 認出，清單顯示原本取的名字。

- App 內更新（2026-11-26，照 Weather One）：首頁最下面「目前版本 X · 檢查更新」，讀 GitHub `feed` release 的 update.json，下載後核對 SHA-256 再叫出系統安裝畫面；只在 GW（.gw）版出現，REQUEST_INSTALL_PACKAGES 只放 debug manifest。發版用 `tools/release.sh "說明"`（先調高 versionCode；一律 prerelease）。V2126 實測：1.7.0（23）→ 按檢查更新 → 下載 1.7.1（24）→ 第一次要在系統設定允許「安裝不明應用程式」→ 安裝成功。
- App 更新後自動開回隧道（2026-11-26，1.7.2／25）：MY_PACKAGE_REPLACED 不看「開機自動啟動」，只要更新前沒按過停止就開回來。V2126 實測：已連線時 App 內更新 1.7.1→1.7.2，07:22:17 BootReceiver 自動啟動，VPN 連上並通過驗證。
- 叫醒 Wi-Fi 搜尋（2026-11-26，WifiWaker.kt，只在 GW 版）：等待 Pro 時狀態卡多一行「立即搜尋 Wi-Fi ›」，畫面開著時也每 30 秒自動要系統搜尋一次（兩次至少隔 25 秒；Android 限制每 2 分鐘 4 次，App 不在前景時限制更嚴，所以要畫面開著才有效）。第一次按要允許位置權限（權限只放 debug manifest）。V2126 實測：允許「使用應用程式時」後 startScan 成功，30 秒後自動再搜一次。
- JJSans 字型（2026-11-27，1.7.3／26）：全 App 換成使用者自製的 JJSans（res/font/jj_sans，OFL 授權檔在 fonts/OFL.txt；原作者 MIT 不變）。主題設 android:fontFamily，程式裡寫死 Typeface.DEFAULT 的改用 JJSans。已發 v1.7.3-gw-26（prerelease），V2126、小新平板都裝好，截圖確認。

## 已定案的決定
- 保留原 LICENSE（MIT，版權屬原作者），說明寫在 README-GW.md。
- commit 使用 JJptt1980 的 GitHub noreply 信箱。

- App 內更新用 debug 金鑰簽的 debug APK（這台 Mac 的 ~/.android/debug.keystore）；換電腦或金鑰就沒辦法接著更新（2026-11-26）。
- 不對上游開 PR（2026-11-21 決定），只維護自己的 fork。
- 隧道執行中欄位不另外做變暗效果（2026-11-21 決定）。

## 遠端
- `origin` = https://github.com/JJptt1980/5G-Proxy-Client （fork，預設分支 `gw`）
- `upstream` = https://github.com/tokyoxpa3/5G-Proxy-Client （原專案）

## 下一步
- 待辦（使用者 2026-11-25 開車錄音的意見，經熱點雷達對話轉交；大改動要先列計畫、等使用者說「可以」才做）：
  1. 連線小浮動視窗：Client 畫面上一個小小的浮動視窗，不寫字，連上亮綠燈、沒連上亮紅燈。
  2. ~~App 內下載更新~~：2026-11-26 已完成（Client 與 Pro 都有）。
  3. Client 一直顯示「錯誤」：有時畫面一直顯示錯誤，但其實連得上，Pro 也顯示連線中；要查狀態判斷哪裡誤報。
  4. 橫向、直向版面做成同一頁；判斷接上來的是什麼設備（使用者說跟「網路 TOP」專案討論過，可參考那邊的做法；Pro 已有 ID 報名＋IP 末碼＋猜品牌）。

## 已知問題
- 無。

## 12-15 修 socket 洩漏（區網快傳 45454 被佔的真因）
- 真因：createProtectedSocket 用 ParcelFileDescriptor.fromDatagramSocket/fromSocket（會 dup 一份 fd），detachFd 後只關原本的 Java socket，dup 那份沒人關 → 每條連線漏一個綁著臨時埠的 socket。Moto 臨時埠 37000–50000，漏久了佔到 45454，區網快傳綁不上；沒人讀，被區網廣播塞滿 2MB。
- 實測（Moto，隧道接 X200 Pro）：送 100 條 UDP、等閒置回收 6 分半 → 舊版 UDP socket 105 個全留著；修後 0 個。
- 修法：pfd 與 Java socket 一起保管一起關；另外 relay UDP socket 設 SO_REUSEADDR 並 connect 到 relay（不收區網廣播、不擋同埠 App）。

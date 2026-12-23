# TypingTest 打字測驗

Windows 桌面上的中文打字測驗程式：先練習再正式測驗，時間到會響鈴提醒，結束後自動產生每個人的測驗報告。

- **自訂題目**：管理者可以在選單改題目，存在 `data.pkl`。
- **練習 + 測驗**：輸入姓名後先練習 5 分鐘，再進行兩次 2 分鐘測驗，畫面上倒數計時。
- **提醒與鬧鈴**：每段結束會跳出提醒視窗並播放鬧鈴，提醒文字和鈴聲檔都可以改。
- **測驗報告**：統計總字數、正確字數、錯誤字數、平均字數（每分鐘正確字數），用紅字標出打錯的字，存成 HTML 報告（檔名是「日期 時間 姓名」）。
- **管理功能加密碼**：修改題目、打開報告資料夾都要輸入管理密碼。

技術：Python 3、wxPython（GUI、計時器、音效）、pickle 存設定。

| 主程式 | 測驗畫面 | 測驗報告 |
| --- | --- | --- |
| ![主程式](https://i.imgur.com/8AhLywd.jpg) | ![測驗畫面](https://i.imgur.com/p8HKQGz.jpg) | ![測驗報告](https://i.imgur.com/mqw5QLH.jpg) |

<details>
<summary>更多截圖：輸入姓名、修改題目、報告目錄、提醒內容、鬧鈴路徑、任務欄圖標、檔案結構</summary>

| 輸入姓名 | 修改題目 |
| --- | --- |
| ![輸入姓名](https://i.imgur.com/6V6G9i4.jpg) | ![修改題目](https://i.imgur.com/paoxoS8.jpg) |
| **打開測驗報告目錄** | **提醒內容** |
| ![打開測驗報告目錄](https://i.imgur.com/k8X2JE0.jpg) | ![提醒內容](https://i.imgur.com/zUeYJHS.jpg) |
| **鬧鈴路徑** | **任務欄圖標** |
| ![鬧鈴路徑](https://i.imgur.com/1rPBdn1.jpg) | ![任務欄圖標](https://i.imgur.com/ooftVXY.jpg) |
| **檔案結構** | |
| ![檔案結構](https://i.imgur.com/vE0ZcEH.jpg) | |

</details>

---

## 快速開始

### 直接執行（Windows）

下載 `RELEASE/1.0/` 整個資料夾，執行 `main.exe`。

| 檔案 | 用途 |
| --- | --- |
| `main.exe` | 主程式 |
| `data.pkl` | 使用者自訂的題目與設定（第一次執行會自動產生） |
| `icon.ico` | 程式圖示 |
| `7519.wav` | 預設鬧鈴 |

### 從原始碼執行

```bash
pip install wxPython
# 在 repo 根目錄執行
set PYTHONPATH=.          # PowerShell：$env:PYTHONPATH="."
python bin/main.py
```

測驗報告存在 `%APPDATA%\typing\`。管理密碼的預設值在 `data/conf.py` 的 `PASSWORD`，正式使用前請改掉。

---

## 專案結構

```
bin/main.py      程式進入點
src/frame.py     主視窗：選單、開始測驗、設定
src/mydialog.py  測驗視窗（倒數、比對答案、統計）、提醒視窗、題目設定視窗
src/base.py      設定檔讀寫、產生 HTML 報告
data/conf.py     預設題目、提醒文字、鬧鈴、圖示、管理密碼
RELEASE/1.0/     打包好的 Windows 版
```

## 狀態

2019 年寫的版本，只支援 Windows（報告路徑用 `%APPDATA%`、打開資料夾用 `explorer`）。練習與測驗的時間寫在程式裡（練習 5 分鐘、測驗 2 分鐘 × 2 次）。

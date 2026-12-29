# 下載：Anyport、Chemvas、ChemView

[English](README.md) | **繁體中文**

這裡是可直接安裝的程式。各程式的更新按鈕也從這裡取得新版本。

| 程式 | 用途 | macOS 11 以上 | Windows 10 / 11，64 位元 | Linux x86_64 |
|---|---|---|---|---|
| **Anyport** | SSH、Telnet、序列埠連線工具，附檔案側邊欄 | [`.dmg`](Anyport/Anyport_v0.1.7.dmg) | [`.zip`](Anyport/Anyport_v0.1.7.zip) | [`.tar.gz`](Anyport/Anyport_v0.1.7.tar.gz) |
| **Chemvas** | 繪製化學結構與反應式 | [`.dmg`](Chemvas/Chemvas_v0.4.3.dmg) | [`.zip`](Chemvas/Chemvas_v0.4.3.zip) | [`.tar.gz`](Chemvas/Chemvas_v0.4.3.tar.gz) |
| **ChemView** | 建構分子並檢視計算結果 | [`.dmg`](ChemView/ChemView_v1.5.8.dmg) | [`.zip`](ChemView/ChemView_v1.5.8.zip) | [`.tar.gz`](ChemView/ChemView_v1.5.8.tar.gz) |

ChemView 也可以用瀏覽器執行：下載 [`ChemView.html`](ChemView/ChemView.html) 後開啟即可。

## 安裝

- **macOS**：打開 `.dmg`，把 App 拖到「應用程式」。第一次若被擋下，請到「系統設定 → 隱私權與安全性」按「強制打開」。
- **Windows**：解壓縮 `.zip`，雙擊 `.exe`。若出現 SmartScreen 警告，選「其他資訊」→「仍要執行」。
- **Linux**：解壓縮 `.tar.gz`，直接執行 `.AppImage`，或執行 `./install.sh` 加入選單。

## 更新

在程式裡按 **Check for updates**：

| 程式 | 位置 |
|---|---|
| Anyport | Settings → About and updates |
| Chemvas | Help → About and Updates |
| ChemView | 右上角的「?」 |

## 維護方式

執行 `package.sh all` 後，在同一個 commit 內替換該程式資料夾裡的三個套件與 `latest.txt`，並修改上方連結。`latest.txt` 記錄版本，以及每個套件的大小與 SHA-256；內容不符時，更新按鈕不會安裝。這個 repository 必須保持公開且不可改名，否則更新按鈕會失效。

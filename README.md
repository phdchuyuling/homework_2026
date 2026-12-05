# BMI 計算程式作業

本作業為德霖資工 1A、2A 同學的作業繳交說明。

## 作業要求

1. **作業名稱：** BMI 計算程式
2. **檔名：** `BMI`，並依程式語言加上正確副檔名。例如：`BMI.py`。Flutter 作業可改為提交完整的 `bmi/` 專案資料夾。
3. **可攜式架構：** 程式應能在不同電腦環境執行；避免使用僅適用於自己電腦的絕對路徑或環境設定，並一併提供程式執行所需的檔案與依賴說明。
4. **Fork：** 請先 Fork 本作業儲存庫至自己的 GitHub 帳號，再在自己的 Fork 中新增作業檔案。
5. **PR 繳交：** 完成並推送作業後，向本儲存庫的 `main` 分支建立 Pull Request（PR）作為繳交。建立 PR 時，請依 PR 內的「作業繳交檢核表」逐項確認並勾選。PR 標題請註明作業名稱，內容請提供程式執行方式及必要依賴。

> **個人資料提醒：** 請勿在 PR 標題、內容、檔名或作業檔案中公開姓名、學號、電話、地址等個人資料。若課程需要身分核對，請使用老師指定的私密管道提供。

## 學生作業流程：分兩階段完成

### 第一階段：Fork 並建立工作環境

先在 GitHub 登入帳號，Fork 本儲存庫到自己的帳號。之後選擇以下一種方式建立作業環境；兩種方式都會使用自己的 Fork，請不要直接 clone 原始儲存庫，否則通常沒有權限推送作業。

#### 方式 A：在自己的電腦使用 Git Clone

1. 在電腦安裝 Git，進入自己 Fork 的 GitHub 頁面，選擇 **Code → HTTPS** 並複製網址。
2. 開啟終端機，將 `YOUR-USERNAME` 換成自己的 GitHub 帳號名稱，執行：

   ```sh
   git clone https://github.com/YOUR-USERNAME/homework_2026.git
   cd homework_2026
   git switch -c bmi-homework
   ```

#### 方式 B：使用 GitHub Codespaces

1. 進入自己 Fork 的 GitHub 頁面，選擇 **Code → Codespaces → Create codespace on main**。首次建立可能需要幾分鐘。
2. Codespaces 會把目前選取的 Fork 複製到雲端工作環境，不會代替你建立 Fork；因此請先 Fork，再從自己的 Fork 建立 Codespace。使用 Codespaces 不需要另外執行 `git clone`。
3. 開啟終端機，建立作業分支：

   ```sh
   git switch -c bmi-homework
   ```

本儲存庫的 Codespaces 環境提供 Python 3.12 和 Flutter 3.29.3。使用 Codespaces 需要 GitHub 帳號及可用的 Codespaces 額度；超出免費額度可能產生費用。此環境提供 Flutter Web 預覽，不包含 Android 模擬器。

### 第二階段：完成作業、測試並提交

在第一階段建立的 `homework_2026` 資料夾中完成作業。Python 與 Flutter 作業擇一；若使用其他語言，請自行設定環境並在 PR 說明執行方式及必要依賴。

#### Python 作業

新增 `BMI.py`，完成後在終端機執行並確認程式可正常運作：

```sh
python BMI.py
```

#### Flutter Web 作業

在儲存庫根目錄建立 Flutter 專案，並編輯 `bmi/lib/main.dart`：

```sh
flutter create --platforms=web bmi
cd bmi
flutter run -d web-server --web-hostname 0.0.0.0 --web-port 8080
```

在 Codespaces 中，使用埠轉送通知或 **Ports（連接埠）** 面板開啟 8080 的瀏覽器網址，保留埠的私人可見性；在終端機按 `q` 可停止程式。在自己的電腦執行時，使用終端機顯示的本機網址預覽。

#### 推送作業並建立 PR

確認程式可執行後，在儲存庫根目錄提交作業並推送到自己的 Fork。Python 作業執行：

```sh
git add BMI.py
git commit -m "Add BMI homework"
git push -u origin bmi-homework
```

Flutter 作業若終端機目前位於 `bmi` 資料夾，先回到儲存庫根目錄，再提交完整專案：

```sh
cd ..
git add bmi/
git commit -m "Add BMI homework"
git push -u origin bmi-homework
```

若有其他作業檔案或依賴，也請一併提交必要檔案及安裝說明；不要提交密碼或其他機密。推送完成後，回到 GitHub，從自己的 `bmi-homework` 分支向本儲存庫的 `main` 建立 PR，填寫執行方式和必要依賴，並逐項完成 PR 內的「作業繳交檢核表」。完成後可停止或刪除不再使用的 Codespace，以避免不必要的使用量；刪除前請確認變更已推送。

## 驗收規格草案（待核定）

詳細的 BMI 計算案例、異常輸入檢查、可攜性檢查與建議評分表請見 [BMI 驗收規格草案](docs/BMI_ACCEPTANCE.md)。本規格及配分仍待核定；正式公告前僅供回饋與參考，不作為回溯扣分依據。

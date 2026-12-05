# BMI 計算程式作業

本作業為德霖資工 1A、2A 同學的作業繳交說明。

## 作業要求

1. **作業名稱：** BMI 計算程式
2. **檔名：** `BMI`，並依程式語言加上正確副檔名。例如：`BMI.py`。Flutter 作業可改為提交完整的 `bmi/` 專案資料夾。
3. **可攜式架構：** 程式應能在不同電腦環境執行；避免使用僅適用於自己電腦的絕對路徑或環境設定，並一併提供程式執行所需的檔案與依賴說明。
4. **Fork：** 請先 Fork 本作業儲存庫至自己的 GitHub 帳號，再在自己的 Fork 中新增作業檔案。
5. **PR 繳交：** 完成並推送作業後，向本儲存庫的 `main` 分支建立 Pull Request（PR）作為繳交。建立 PR 時，請依 PR 內的「作業繳交檢核表」逐項確認並勾選。PR 標題請註明作業名稱，內容請提供程式執行方式及必要依賴。

> **個人資料提醒：** 請勿在 PR 標題、內容、檔名或作業檔案中公開姓名、學號、電話、地址等個人資料。若課程需要身分核對，請使用老師指定的私密管道提供。

## 繳交流程

1. 登入 GitHub，Fork 本儲存庫。
2. 在自己的 Fork 新增 BMI 程式，並依規定命名檔案；Flutter 作業可提交 `bmi/` 專案資料夾。
3. Commit 並 Push 變更至自己的 Fork。
4. 從自己的作業分支建立 PR，目標為本儲存庫的 `main` 分支。
5. 完成 PR 內的「作業繳交檢核表」，確認檔案及執行說明正確且未包含個人資料後送出。

## 在自己的電腦使用 Git Clone

若不使用 Codespaces，可將自己 Fork 的作業儲存庫複製到電腦。請先在 GitHub 上 Fork 本儲存庫，並確認目前開啟的是自己的 Fork；不要直接 clone 原始儲存庫，否則通常沒有權限推送作業。

1. 在電腦安裝 Git，並複製自己 Fork 的網址（在 Fork 頁面選擇 **Code → HTTPS**）。
2. 開啟終端機，將下方 `YOUR-USERNAME` 換成自己的 GitHub 帳號名稱，再執行：

   ```sh
   git clone https://github.com/YOUR-USERNAME/homework_2026.git
   cd homework_2026
   git switch -c bmi-homework
   ```

3. 在此資料夾新增或修改作業檔案。Python 作業可執行 `python BMI.py` 測試；Flutter 作業請先安裝 Flutter SDK，再依下方 Flutter Web 步驟建立、執行及測試專案。
4. 確認程式可執行後，在儲存庫資料夾執行以下命令，將作業推送至自己的 Fork：

   ```sh
   git add BMI.py
   git commit -m "Add BMI homework"
   git push -u origin bmi-homework
   ```

   Flutter 作業請將 `git add BMI.py` 改為 `git add bmi/`。若有其他作業檔案，也請一併加入提交。
5. 到 GitHub 開啟本儲存庫，從自己的 `bmi-homework` 分支向本儲存庫的 `main` 建立 PR，並完成 PR 檢核表。

若已使用 Codespaces，Codespaces 會自動複製 Fork 並建立環境，不需要再執行 `git clone`；請依下方 Codespaces 流程操作。

## 使用 GitHub Codespaces（Python／Flutter Web）

本儲存庫提供 Python 3.12 和 Flutter 3.29.3 的 Codespaces 環境，可在瀏覽器中編輯程式及預覽 Flutter Web。使用 Codespaces 需要 GitHub 帳號及可用的 Codespaces 額度；超出免費額度可能產生費用。

1. 在 GitHub 上 Fork 本儲存庫，進入**自己的 Fork**。
2. 在 Fork 頁面選擇 **Code → Codespaces → Create codespace on main**。Codespaces 會自動複製 Fork 並建立環境，不需要另外執行 `git clone`。首次建立可能需要幾分鐘。
3. 開啟終端機，建立作業分支：

   ```sh
   git switch -c bmi-homework
   ```

4. 選擇下方的 Python 或 Flutter Web 流程完成作業，再建立 PR。

### Python

新增 `BMI.py`，完成後在終端機執行：

   ```sh
   python BMI.py
   ```

確認程式可執行後，將作業提交並推送到自己的 Fork：

   ```sh
   git add BMI.py
   git commit -m "Add BMI homework"
   git push -u origin bmi-homework
   ```

### Flutter Web

在儲存庫根目錄建立專案，編輯 `bmi/lib/main.dart`：

```sh
flutter create --platforms=web bmi
cd bmi
flutter run -d web-server --web-hostname 0.0.0.0 --web-port 8080
```

等待程式啟動後，使用 Codespaces 的埠轉送通知或 **Ports（連接埠）** 面板開啟 8080 的瀏覽器網址。保留埠的私人可見性；在終端機按 `q` 可停止程式。此環境提供 Web 預覽，不包含 Android 模擬器。

確認程式可執行後，回到儲存庫根目錄，提交完整專案並推送：

```sh
cd ..
git add bmi/
git commit -m "Add BMI homework"
git push -u origin bmi-homework
```

### 建立 PR

回到 GitHub，從自己的 `bmi-homework` 分支向本儲存庫的 `main` 建立 PR，填寫執行方式和必要依賴，並完成繳交檢核表。

若程式需要額外套件或檔案，請一併提交必要檔案及安裝說明；不要提交密碼或其他機密。使用其他語言的同學需自行設定環境並說明依賴。本環境是可選的，仍可使用自己的電腦完成作業。完成後可停止或刪除不再使用的 Codespace，以避免不必要的使用量；刪除前請確認變更已推送。

## 驗收規格草案（待核定）

詳細的 BMI 計算案例、異常輸入檢查、可攜性檢查與建議評分表請見 [BMI 驗收規格草案](docs/BMI_ACCEPTANCE.md)。本規格及配分仍待核定；正式公告前僅供回饋與參考，不作為回溯扣分依據。

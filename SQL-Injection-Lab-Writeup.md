# SQL Injection Lab | SQLmap Write-up

**Date:** 2026/12/26  
**Category:** Web Security · SQL Injection  
**Environment:** Local CTF Lab

## 這次在做什麼？

最近在學 Web 安全，剛好學到 SQL Injection 和 SQLmap。因為原本教學影片的靶機放在百度網盤，我沒辦法下載，所以改用 AI 協助建立的本機靶機來練習。

這次主要想搞懂 SQLmap 怎麼判斷網站有沒有 SQL 注入漏洞，以及找到漏洞之後，能取得哪些資料庫資訊。

## 實驗環境

| 項目 | 版本／設定 |
| --- | --- |
| OS | Kali Linux |
| Tool | SQLmap 1.10.12 |
| Web Server | Apache 2.4.72 |
| Backend | PHP 8.3.38 |
| Database | MariaDB 10.11 |
| Deployment | Docker Compose |
| Target | 本機 127.0.0.1:8088 |

靶機是一個簡單的商品查詢網站，所有資料都是虛構的。網站和資料庫各自運行在 Docker 容器中。

```mermaid
flowchart LR
    A[Kali Linux] --> B[PHP / Apache]
    B --> C[MariaDB]
```

## 1. 啟動靶機

剛開始執行測試程式時，六項測試全部失敗，出現了以下錯誤：

```text
Connection refused
```

後來確認是網站還沒有正常啟動。啟動 Docker 和靶機後，我用以下指令檢查：

```bash
sudo docker compose ps
python3 check.py
```

結果：

```text
PASS: home
PASS: valid product
PASS: unknown product
PASS: true condition
PASS: false condition
PASS: SQL error feedback
```

兩個容器都顯示 `healthy`，六項測試也全部通過。之後再執行啟動腳本時遇到 Docker 權限問題，不過容器本身仍然正常運行。

## 2. 使用 SQLmap 測試

靶機的商品查詢頁面有一個 GET 參數 `id`，負責決定顯示哪一筆商品資料。

SQLmap 測試後，確認這個參數存在 SQL Injection 漏洞。

```text
GET parameter 'id' is vulnerable.
sqlmap identified the following injection point(s) with a total of 46 HTTP(s) requests:
```

這次總共送出了 46 次 HTTP 請求，並成功辨識出四種 SQL 注入方式：

| Type | 中文 | 簡單理解 |
| --- | --- | --- |
| Boolean-based blind | 布林盲注 | 觀察網頁在不同條件下的回應差異 |
| Error-based | 報錯注入 | 利用資料庫回傳的錯誤資訊 |
| Time-based blind | 時間盲注 | 透過網站回應時間的差異來判斷 |
| UNION query | 聯合查詢注入 | 讓原本的查詢結果混入額外資料 |

這四種方式都出現在同一個 `id` 參數上，不是四個不同的漏洞。

SQLmap 也正確辨識出後端使用的是 MariaDB。

## 3. 查看資料庫

接著進行資料庫列舉，成功找到兩個資料庫：

```text
available databases [2]:
[*] ctf_lab
[*] information_schema
```

- `ctf_lab`：這次靶機的練習資料庫。
- `information_schema`：用來查看資料庫結構等中繼資訊的系統資料庫。

這次測試也出現了 `resuming back-end DBMS` 和 `stored session`，表示 SQLmap 使用了上一次測試記錄下來的資訊，所以不需要重新做完整的漏洞偵測。

## 4. 測試時遇到的 WARNING

一開始看到不少 WARNING，我以為靶機有問題。後來整理出以下三種：

| Warning | 我的理解 |
| --- | --- |
| `reflective value(s) found and filtering out` | 網站回傳了部分測試內容，SQLmap 會先過濾，避免影響判斷。 |
| `potential permission problems detected ('command denied')` | 資料庫帳號的權限有限，部分操作被拒絕。 |
| `time-based comparison requires larger statistical model` | SQLmap 需要收集更多回應時間，才能更準確地判斷時間盲注。 |

這些警告都沒有阻止這次漏洞偵測或資料庫列舉。第二個警告也符合靶機使用低權限資料庫帳號的設定。

## 5. 這次學到什麼？

這次除了練習 SQLmap，也遇到了 Docker 服務未啟動和權限不足的問題。

我發現看到 WARNING 不一定代表測試失敗，還是要看後面的執行結果。另外，同一個 SQL Injection 漏洞可以透過不同方式被偵測到，而資料庫權限限制也會影響工具能做哪些操作。

下一步想繼續完成靶機剩下的任務，再嘗試自己修補 SQL 注入漏洞，看修補前後有什麼差別。

---

All tests were performed on my own local CTF lab using fictional data. No external systems were tested.

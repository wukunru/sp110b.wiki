## 使用 yum 在 CentOS 7 上安裝 gsl-devel
```
sudo yum makecache
```
```
sudo yum -y install gsl-devel
```
## 使用 yum 在 CentOS 7 上安裝 blas-devel
```
sudo yum makecache
```
```
sudo yum -y install blas-devel
```
## 在 CentOS 7 上使用 yum 安裝 sqlite-devel 
```
sudo yum makecache
```
```
sudo yum -y install sqlite-devel
```
## SQLite指令
創建資料庫
```
sqlite3 DatebaseName.db
```
將SQLite輸出格式詳細點
```
.header on
.mode column
.timer on
```
檢查資料庫列表
```
.databases
```
退出SQLite
```
>.quit
```
導出資料庫
```
sqlite3 DatebaseName.db .dump > testDB.sql
```
導入資料庫
```
sqlite3 DatebaseName.db < testDB.sql
```
## makefile一些特殊符號的用法
$@ 表示目標文件

$^ 表示所有的依賴文件

$< 表示第一個依賴文件

$? 表示比目標還要新的依賴文件列表
## 參考資料
https://ithelp.ithome.com.tw/articles/10206146
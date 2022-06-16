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
## makefile一些特殊符號的用法
$@ 表示目標文件

$^ 表示所有的依賴文件

$< 表示第一個依賴文件

$? 表示比目標還要新的依賴文件列表
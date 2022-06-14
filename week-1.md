## 使用Make編譯程序
main.c
```
#include <stdio.h>
#include "sum.h"
int main() {
int t = sum(10);
printf("sum(10)=%d\n", t);
}
```
sum.c
```
#include "sum.h"

int sum(int n) {
int s = 0;
for (int i=0; i<=n; i++) {
s=s+i;
}
return s;
}
```
sum.h
```
int sum(int n);
```
編譯此代碼集合
```
$ gcc -o sum main.c sum.c -I.
```

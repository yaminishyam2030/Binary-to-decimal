# Binary-to-decimal

C PROGRAM:
```c 
#include<stdio.h>
int main()
{
int binary,rem,num, decimal=0;
int base=1;
printf("Enter binary number:");
scanf("%d",&binary);
num=binary;
while(binary!=0)
{
rem=binary%10;
decimal=decimal+rem*base;
binary=binary/10;
base=base*2;
}
return 0;
}
```

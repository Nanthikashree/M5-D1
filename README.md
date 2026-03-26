# M5-D1
AIM:
Write a C program to check whether the number 933 is even number or odd number using pointers. 
PROGRAM:
```
#include <stdio.h>
int main()
{
    int a,*p;
    scanf("%d",&a);
    p=&a;
    if((*p%2)==0)
    {
        printf("%d is even.",a);
    }
    else
    {
        printf("%d is odd.",a);
    }
}
```
OUTPUT:
<img width="699" height="357" alt="image" src="https://github.com/user-attachments/assets/b25d8378-bc69-4cf8-8a2f-41bcfe4773da" />
RESULT:
Thus the code run successfully!

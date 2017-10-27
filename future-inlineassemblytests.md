### Floatingpoint squareroot

(not implemented yet in sulong)

Snippet from: https://stackoverflow.com/a/6514740/2967999

```c
#include <stdio.h>

int main(void)
{
   double y;
   const double k = 150.0;

   __asm__ ("fldl %1;"
            "fsqrt;"
            "fstl %0;" : "=m" (y) : "m" (k) );

   printf("%f\n", y);

   return 0;
}
```
## turn on
```
#include <stdio.h>
#include <wiringPi.h>
#define LED1 4
int main(void)
{
if(wiringPiSetup () == -1)
return 1;
pinMode(LED1, OUTPUT);
digitalWrite(LED1, 1);

FILE *fp;
fp = fopen("light.js", "w");
fprintf(fp, "1");
fclose(fp);

return 0;
}
```

## turn off
```
#include <stdio.h>
#include <wiringPi.h>
#define LED1 4
int main(void)
{
if(wiringPiSetup () == -1)
return 1;
pinMode(LED1, OUTPUT);
digitalWrite(LED1, 0);

FILE *fp;
fp = fopen("light.js", "w");
fprintf(fp, "0");
fclose(fp);

return 0;
}
```

### gcc
```
gcc -o on on.c -lwiringPi
gcc -o off off.c -lwiringPi

```
# p-12
/* WACP to check a number for prime by defining isprime()function */
#include<stdio.h>
int isprime(int n)
{
    int i;
    if(n<=1)
        return 0;
    for(i=2;i*i<=n;i++)
    {
        if(n%i==0)
            return 0;
    }
    return 1;
}
int main()
{
    int n;
    printf("enter the number to check prime\n");
    scanf("%d",&n);
    if(isprime(n))
        printf("number is prime\n");
    else
        printf("number is not prime\n");
    return 0;
}
output:
enter the number to check prime
34
number is not prime

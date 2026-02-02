#include <stdio.h>   
#include <stdlib.h>
#include <time.h>   

int main() 
{
    int random_num1 = (rand() % 100) + 1;
    int random_num2 = (rand() % 100) + 1;
    int random_num3 = (rand() % 100) + 1;

    printf("Random number 1: %d\n", random_num1);
    printf("Random number 2: %d\n", random_num2);
    printf("Random number 3: %d\n", random_num3);

    return 0;
}

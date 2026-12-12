# ADV-C-EXP_6-TO-10

## EXP NO:6 C PROGRAM PRINT THE LOWERCASE ENGLISH WORD CORRESPONDING TO THE NUMBER 

## Aim: 

To write a C program print the lowercase English word corresponding to the number Algorithm:

## ALGORITHM

Start

Initialize an integer variable n.

Input Validation

Switch Statement cases.

Case 5: Print "seventy one"

Case 6: Print "seventy two"

Case 13: Print "seventy three"

...

Case 13: Print "seventy nine"

Default: Print "Greater than 13"

Exit the program.

## Program:
```
#include <stdio.h>

int main() {
    int n;
    scanf("%d", &n);

    if (n >= 71 && n <= 79) {
        switch (n) {
            case 71: printf("seventy one\n"); break;
            case 72: printf("seventy two\n"); break;
            case 73: printf("seventy three\n"); break;
            case 74: printf("seventy four\n"); break;
            case 75: printf("seventy five\n"); break;
            case 76: printf("seventy six\n"); break;
            case 77: printf("seventy seven\n"); break;
            case 78: printf("seventy eight\n"); break;
            case 79: printf("seventy nine\n"); break;
        }
    } 
    else if (n > 79) {
        printf("Greater than 79\n");
    }

    return 0;
}

```

## Output:

<img width="556" height="231" alt="image" src="https://github.com/user-attachments/assets/1567992f-67d8-42ef-b511-ea1f1e101538" />


## Result:

Thus, the program is verified successfully

# EXP NO:7 C PROGRAM TO PRINT TEN SPACE-SEPARATED INTEGERS IN A SINGLE LINE DENOTING THE FREQUENCY OF EACH DIGIT FROM 0 TO 3 . 

## Aim: 

To write a C program to print ten space-separated integers in a single line denoting the frequency of each digit from 0 to 3.

## Algorithm:

Start

Declare char array a[50] outer loop for each digit from 0 to 3

Initialize counter c to 0

For each character in the string print count c for current digit, followed by a space

Increment h to move to the next digit

End

## Program:

```
#include <stdio.h>

int main() {
    char str[1000];
    int freq[10] = {0};

    scanf("%s", str);

    for (int i = 0; str[i] != '\0'; i++) {
        if (str[i] >= '0' && str[i] <= '9')
            freq[str[i] - '0']++;
    }

    for (int i = 0; i < 10; i++)
        printf("%d ", freq[i]);

    return 0;
}
```

## Output:

<img width="674" height="189" alt="image" src="https://github.com/user-attachments/assets/180cf595-5876-4d8a-856e-70b04f42e371" />


## Result:

Thus, the program is verified successfully

# EXP NO:8 C PROGRAM TO PRINT ALL OF ITS PERMUTATIONS IN STRICT LEXICOGRAPHICAL ORDER.

## Aim: 

To write a C program to print all of its permutations in strict lexicographical order.

## Algorithm:

Start

Declare variables s (pointer to an array of strings) and n (number of strings)

Memory Allocation Dynamically allocate memory for s to store an array of strings

Input Read the number of strings n from the user Dynamically allocate memory for each string in s

Permutation Generation Loop

Memory Deallocation Free the memory allocated for each string in s Free the memory allocated for s

End

## Program:
```

#include <stdio.h>
#include <string.h>
#include <stdlib.h>
void swap(char **a, char **b) {
    char *temp = *a;
    *a = *b;
    *b = temp;
}

int next_permutation(char *arr[], int n) {
    int i = n - 2;
    while (i >= 0 && strcmp(arr[i], arr[i + 1]) >= 0)
        i--;
    if (i < 0)
        return 0;
    int j = n - 1;
    while (strcmp(arr[i], arr[j]) >= 0)
        j--;
    swap(&arr[i], &arr[j]);
    for (int l = i + 1, r = n - 1; l < r; l++, r--)
        swap(&arr[l], &arr[r]);
    return 1;
}

int compare(const void *a, const void *b) {
    return strcmp(*(const char **)a, *(const char **)b);
}

int main() {
    int n;
    scanf("%d", &n);
    char **arr = (char **)malloc(n * sizeof(char *));
    for (int i = 0; i < n; i++) {
        arr[i] = (char *)malloc(101 * sizeof(char)); 
        scanf("%s", arr[i]);
    }
        qsort(arr, n, sizeof(char *), compare);
    
    do {
        for (int i = 0; i < n; i++)
            printf("%s%c", arr[i], i == n - 1 ? '\n' : ' ');
    } while (next_permutation(arr, n));
    for (int i = 0; i < n; i++)
        free(arr[i]);
    free(arr);
    
    return 0;
}

```
## Output:

<img width="470" height="351" alt="image" src="https://github.com/user-attachments/assets/2975c6d3-cbe6-4903-b24e-8dbb6e65850c" />


## Result: 

Thus, the program is verified successfully

# EXP NO:9 C PROGRAM PRINT A PATTERN OF NUMBERS FROM 1 TO N AS SHOWN BELOW. 

## Aim: 

To write a C program to print a pattern of numbers from 1 to n as shown below.

## Algorithm:

Start

Declare integer variables n, i, j, min


Read the value of n from the user

Calculate the length of the side of the square matrix: len = n * 2 - 1

Matrix Generation Loop

Calculate min as the minimum distance to the borders

End

## Program:

```
#include <stdio.h>

void printPattern(int n) {
    int size = 2 * n - 1;
    for (int i = 0; i < size; i++) 
    {

        for (int j = 0; j < size; j++) 
        {
            int value = n - (i < j ? (i < size - j - 1 ? i : size - j - 1) : (j < size - i - 1 ? j : size - i - 1));
            printf("%d ", value);
        }
        printf("\n");
    }
}

int main() {
    int n;
    scanf("%d", &n);
    printPattern(n);
    return 0;
}
```

## Output:

<img width="604" height="793" alt="image" src="https://github.com/user-attachments/assets/f46eb00a-5324-4d45-a609-9169a687f5ad" />


## Result: 

Thus, the program is verified successfully

# EXP NO:10 C PROGRAM TO FIND A SQUARE OF NUMBER USING FUNCTION WITHOUT ARGUMENTS WITH RETURN TYPE

## Aim:

To write a C program that calculates the square of a number using a function that does not take any arguments, but returns the square of the number.

## Algorithm:

Start.

Define a function square() with no parameters. This function will return an integer value.

Inside the function: o Declare an integer variable to store the number. o Ask the user to input a number. o Calculate the 

square of the number (multiply the number by itself). o Return the squared value.

In the main function: o Call the square() function and display the result.

End.

## Program:
```
#include <stdio.h>
void square();
int main(){
    square();
    return 0;
}
void square(){
    int a;
    scanf("%d",&a);
    float ans = a*a;
    printf("The square of %d is : %.2f",a,ans);
}
```

## Output:

<img width="913" height="286" alt="image" src="https://github.com/user-attachments/assets/bfdd296c-ca08-43af-bae8-0274c2b19644" />


## Result: 

Thus, the program is verified successfully

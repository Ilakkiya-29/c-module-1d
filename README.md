# c-module-1d
# EX-NO:1)d)- Find whether the given character is a vowel or not.

# AIM: 
Write a C program to check whether the given character is a vowel or not.

# ALGORITHM: 
1)Get a character input from the user. 
2)Check whether it is vowel or not using if else statement. 
3)Print the result using printf() function.

# PROGRAM:
```
#include<stdio.h>
int main()
{
    char ch;
    scanf("%c",&ch);
    if((ch>='a' && ch<='z') || (ch>='A' && ch<='Z'))
    {
        if(ch=='a'||ch=='e'||ch=='i'||ch=='o'||ch=='u'||ch=='A'||ch=='E'||ch=='I'||ch=='O'||ch=='U')
        printf("Vowel.");
        else
        printf("Consonant.");
    }
}
```

# OUTPUT: 
<img width="380" height="147" alt="image" src="https://github.com/user-attachments/assets/d78bc64a-5556-4130-90af-d4a5cd413243" />

# RESULT: 
Thus the C program to check whether the given character is vowel or not is executed successfully.

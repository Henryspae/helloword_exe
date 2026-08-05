# helloword_exe
As it seems there is no hello world cpp exe for download available - here is one


No guarantuees - nothing at all - this was the code

#include <iostream>

int main()
{
    std::cout << "Hello World!\n";
    std::cin.get();
}

--- over and out



Code of Hello.exe:
#include <stdio.h>
int main() {
    FILE *open;
    open = fopen("hello2.txt", "w");
    fprintf(open, "Hello, World!\n");
    fclose(open);
    printf("File written successfully.\n");
    return 0;
}

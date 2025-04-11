3.Write a C program to implement the Brute Force Technique of Top Down Parsing.

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
char input[100];
int inde = 0;
int error = 0;
void E();
void T();
void F();
void match(char c) {
 if (input[inde] == c) {
 inde++;
 } else {
error = 1;
 }
}
void E() {
 T();
 if (input[inde] == '+') {
 match('+');
 E();
 }
}
void T() {
 F();
 if (input[inde] == '*') {
 match('*');
 T();
 }
}
void F() {
 if (input[inde] == '(') {
 match('(');
 E();
 match(')');
 } else if (input[inde] == 'i') {
 match('i');
 } else {
 error = 1;
}
}
int main() {
 printf("Enter an arithmetic expression: ");
 fgets(input, 100, stdin);
 // Remove newline character
 input[strcspn(input, "\n")] = '\0';
 E();
 if (error == 0 && inde == strlen(input)) {
 printf("Valid expression\n");
 } else {
 printf("Invalid expression\n");
 }
 return 0;
}
Output:
Enter an arithmetic expression: (i+i)*i
Valid expression
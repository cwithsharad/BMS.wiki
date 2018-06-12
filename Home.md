# MINOR PROJECT 1 : BANK MANAGEMENT SOFTWARE
### Made in ANSI C programming language
### Developed using Code::Blocks IDE
Hi ! there welcome to the Wiki of my summer project which I had made after the second semester exams of my U.G.
So moving on to the project, It was not given by any of my teachers, I just made it for having fun with C, actually I thought that I should put my knowledge of  C in this project, well this is just a small project and nothing so BIG, but I guess one should have a solid proof of his knowledge, and in my case I thought that I have not developed anything using C language, so I should do it. Okay now we should move on to the project leaving my personal views at one side.

**The project is divided into following sections majorly :**

1. Header Files.
2. Macros for some printing stuff and the Windows CLS system command.
3. Functions for performing tasks on accounts.
4. Functions for printing lines.
5. Type-defined structure for the account information.
6. FILE pointer for the database storage.
7. Global flag variable for checking the login.
8. Main function.
9. Function for credits,login and loading animation.

***

**HEADER FILES**

I have used only three header files which are : 
* stdio.h 
* string.h
* windows.h

**MACROS**

Macros used are : 
* #define SIDETAB printf("\t\t\t\t\t");
* #define CLS system("cls");

**FUNCTIONS**

* void lists(void) - FOR DISPLAYING THE LIST OF ALL ACCOUNTS 
* void close(void) - CLOSING AN ACCOUNT                  
* void acc(void) - THE ADD & REMOVE ACCOUNT MENU      
* void show(void) - DISPLAYING A SINGLE ACCOUNT DETAILS
* void login(void) - THE LOGIN SCREEN                   
* void credits(void) - THE DISPLAY OF CREDITS ON EXIT     
* void loading(void) - THE LOADING ANIMATION AT THE START  
* void modify(void) - MODIFICATION OF AN ACCOUNT DETAILS 
* void withdraw(void) - MODIFICATION OF AN ACCOUNT DETAILS 
* void deposit(void) - MODIFICATION OF AN ACCOUNT DETAILS 

**FUNCTIONS FOR PRINTING LINES**

*void line(void)
*void newline(void)
*void solidline(void)
*void newsolidline(void)
*void hashline(void)

**In function loading, solidline and newsolidline  I used ASCII BLACK SQUARE (CODE - 254), Equals sign and the **

 ![ASCII BLACK SQUARE](http://www.theasciicode.com.ar/ascii-codes/black-square-ascii-code-254.gif)

**and Equals sign ( = ) and the Number sign ( # )**

![=](http://www.theasciicode.com.ar/ascii-codes/equals-sign-ascii-code-61.gif)
![#](http://www.theasciicode.com.ar/ascii-codes/number-sign-ascii-code-35.gif)


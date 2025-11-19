                       Activity - 3


Problem statement: Develop a C program to search for the location or area of a person based on their phone number in telephone directory.The program should utilize an array to store the phone numbers along with their corresponding locations or areas. Upon receiving a specific phone number as an input from a user ,the program should search the array and display the corresponding location or area if the phone number is found. If the phone number is not found , the program should output a message indicating that the number is not in the directory. Additionally the program should handle invalid input and provide appropriate error messages.



Research :
https://en.wikipedia.org/wiki/Telephone_directory

https://stackoverflow.com/questions/31127260/strcasecmp-a-non-standard-function

https://www.geeksforgeeks.org/c/getchar-function-in-c/


A telephone directory also known as a telephone book, phonebook, address book, or the white and yellow pages is a listing of telephone subscribers in a particular geographic area or of customers served by the organization producing the directory. Its main purpose is to help users find the telephone number of a subscriber based on their name and address.

Searching algorithms are essential tools in computer science used to locate specific items within a collection of data.. When we search an item in an array, there are two most common algorithms used based on the type of input array.

Linear Search : It is used for an unsorted array. It mainly does one by one comparison of the item to be searched with array elements.

Binary Search : It is used for a sorted array. It mainly compares the array's middle element first and if the middle element is the same as input, then it returns. Otherwise it searches in either left half or right half based on comparison results (Whether the mid element is smaller or greater). This algorithm is faster than linear search and takes O(Log n) time.


Analysis:


For linear search, we first create a database using an array in structure, by inputting the values we create a number of strings which can be compared with the user's given element . 
Then, we iterate over all the elements of the array and check if the current element is equal to the target element. If we find any element to be equal to the target element, then we return the index of the current element. Otherwise, if no element is equal to the target element, then we return (-1) , as the element is not found. Linear search is also known as sequential search.
strcmp()
For comparing strings we have strcmp() function.
The strcmp() function compares two strings and returns an integer indicating which one is greater.
For this comparison, characters at the same position from both strings are compared one by one, starting from the left until one of them does not match or the end of a string has been reached. 


There are three possible scenarios:
If the end of both strings has been reached without any mismatches then the function returns zero.
At the first mismatch, if the ASCII value of the character in the first string is greater then the function returns a positive number.
At the first mismatch, if the ASCII value of the character in the second string is greater then the function returns a negative number.
Syntax: if(strcmp (string1,string2)==0) ;
The strcmp() function can be used only when we have used the header file called as #include<string.h>, it is a standard header file in the C language that contains functions for manipulating strings (arrays of characters).
strcasecmp()
strcasecmp() is a case-insensitive string comparison function provided by UNIX-like systems ,such as LINUX ,MacOS, BSD.
It is not part of ISO C, so it is not guaranteed to exist on every platform (notably missing on Windows/MSVC).
The alternatives were complex so I have decided to use this function.
getchar()
getchar() is used before scanf("%[^\n]") to remove the newline leftover in the input buffer, preventing %[^\n] from terminating immediately.
Ideate:
A search engine which contains a prebuilt database containing multiple titles of anime. The user can input a search query of the name of the English title and Japanese title in English, where the output is the information regarding the anime such as episode count ,genre, dub availability, etc.
 Build:
#include<stdio.h>
#include<string.h>
int n=20;
struct animelist
{
    char egname[50];
    char jpname[50];
    int season;
    float ep;
    int dub;
};
void jp(struct animelist s[],int *n, char input[50]);
void eg(struct animelist s[],int *n, char input[50]);
void add(struct animelist s[],int *n, char input[50]);
int main()
{
    char input[50];
    int option;
    struct animelist s[100]=
    {
        {"naruto","naruto",2,720,1},
        {"bleach","bleach",2,720,1},
        {"one piece","one piece",1,1050,1},
        {"Attack on Titan","Shingeki no kyojin",4,107,1},
        {"spirited away","sen to chihiro no kamikakushi",1,1,1},
        {"neon genesis evangelion","shinseiki evangelion",1,26,1},
        {"demon slayer","kimetsu no yaiba",4,63,1},
        {"erased","boku dake ga inai machi",1,12,1},
        {"bleach","bleach",2,720,1},
    
  };
    printf("Welcome to myanime.list\n");
    option:
    printf("Enter language to search title in: \n 1) English \n 2) Japanese (Japanglish)\n");
    scanf("%d",&option);
    if(option!=1 && option!=2)
    {
        printf("Invalid input \n Enter valid input");
    goto option;
    }
    getchar();
    printf("Enter name of the anime \n");
    scanf("%[^\n]",&input);
    switch (option)
    {
        case 1:
        eg(s,&n,input);
        break;
        case 2:
        jp(s,&n,input);
        break;
        default:
        printf("Invalid input \n Enter valid input");
    }
    return 0;
}



void jp(struct animelist s[], int *n, char input[50])
{
    int i,choice;
  printf("Checking title names in japanese... \n")  ;
  for(i=0;i<*n;i++)
  {
   if(strcasecmp(input,s[i].jpname)==0)
   {
    printf("Found matching result : \n")  ;
    printf(" Name: %s\n Season count: %d\n Episode count: %.2f\n Dub availability: %s\n",s[i].jpname,s[i].season,s[i].ep,s[i].dub?"Yes":"No");
    return;
   }
   }
   if(strcasecmp(input,s[i].jpname)!=0)
 {
 add(s,n,input);
 }
 
}    
void eg(struct animelist s[], int *n , char input[50])
{
      int i,choice;
      printf("Checking title names in english. \n")  ;
        for(i=0;i<*n;i++)
  {
   if(strcasecmp(input,s[i].egname)==0)
   {
    printf("Found matching result : \n")  ;
    printf("Name: %s\n Season count: %d\n Episode count: %.2f\n Dub availability: %s\n",s[i].egname,s[i].season,s[i].ep,s[i].dub?"Yes":"No");
    return;
   }
   }
   if(strcasecmp(input,s[i].egname)!=0)
 {
 add(s,n,input);
 } 
}
void add(struct animelist s[], int *n , char input[50])
{
    int choice;
  printf("No result found : \n")  ;
  printf("Would you like to add your title to the database?\n1) Yes \n 2) No");
  scanf("%d",&choice);
  switch (choice)
    {
      case 1 :

   printf("Enter following details of your title :\n");
     getchar();
   printf("English name: \n ");
   scanf("%[^\n]",&s[*n].egname);
     getchar();
   printf("Japanese name\n");
   scanf("%[^\n]",&s[*n].jpname);
   printf("No.of seasons :\n");
   scanf("%d",&s[*n].season);
   printf("No.of episodes :\n");
   scanf("%f",&s[*n].ep);
    printf("Dub availability :\n 1) Yes \n 2) No \n");
    scanf("%d",&s[*n].dub);   
     (*n)++;
     printf("Anime added successfully!\n");
printf("\nHere is the information you added:\n");
printf("English Name: %s\n", s[*n - 1].egname);
printf("Japanese Name: %s\n", s[*n - 1].jpname);
printf("Seasons: %d\n", s[*n - 1].season);
printf("Episodes: %.2f\n", s[*n - 1].ep);
printf("Dub: %s\n", s[*n - 1].dub ? "Yes" : "No");
break;
case 2:
              
   printf(" We are sorry for not providing result.\n");
  break;
             
              
  }
}



TEST:

Case 1: Japanese

Welcome to myanime.list
Enter language to search title in: 
 1) English 
 2) Japanese (Japanglish)
3
Invalid input 
 Enter valid inputEnter language to search title in: 
 1) English 
 2) Japanese (Japanglish)
2
Enter name of the anime 
arifureta
Checking title names in japanese... 
No result found : 
Would you like to add your title to the database?
1) Yes 
 2) No1
Enter following details of your title :
English name: 
 arifureta
Japanese name
arifureta
No.of seasons :
2
No.of episodes :
24
Dub availability :
 1) Yes 
 2) No 
1
Anime added successfully!

Here is the information you added:
English Name: arifureta
Japanese Name: arifureta
Seasons: 2
Episodes: 24.00
Dub: Yes

Case 2: English

Welcome to myanime.list
Enter language to search title in: 
 1) English 
 2) Japanese (Japanglish)
1
Enter name of the anime 
erased
Checking title names in english. 
Found matching result : 
Name: erased
 Season count: 1
 Episode count: 12.00
 Dub availability: Yes




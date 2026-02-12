# CSCI124-CH08-EXERCISES
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik  
## CH08PE02 Instructions  
Write a C++ function, `smallestIndex`, that takes as parameters an `int` array and its size and returns the index of the first occurrence of the smallest element in the array. To test your function, write a `main` that prompts a user for a list of 15 integers and outputs the index and value of the first occurrence of the smallest value. 

An example of the program is shown below: 
```
Enter 15 integers: 
1
2
3
4
5
6
7
8
9
0
10
11
12
13
14
1 2 3 4 5 6 7 8 9 0 10 11 12 13 14 
The position of the first occurrence of the smallest element in list is: 9
The smallest element in list is: 0
```

You can use the following integer lists to test your code: 
* 56, 34, 67, 54, 56, 87, 66, 92, 15, 32, 55, 54, 88, 92, 30
* 79, 26, 97, 87, 73, 44, 67, 46, 55, 13, 20, 20, 33, 42, 60
* 63, 1, 40, 81, 30, 11, 26, 44, 98, 1, 80, 98, 15, 3, 42

### CH08PE02 Test 1  
**Input:**  
56 34 67 54 56 87 66 92 15 32 55 54 88 92 30  
**Output:**  
The position of the first occurrence of the smallest element in list is: 8  
The smallest element in list is: 15  

### CH08PE02 Test 2  
**Input:**  
79 26 97 87 73 44 67 46 55 13 20 20 33 42 60  
**Output:**  
The position of the first occurrence of the smallest element in list is: 9  
The smallest element in list is: 13  

### CH08PE02 Test 3  
**Input:**  
63 1 40 81 30 11 26 44 98 1 80 98 15 3 42  
**Output:**  
The position of the first occurrence of the smallest element in list is: 1  
The smallest element in list is: 1  

## CH08PE04 Instructions  
Write a program that reads a file consisting of students’ test scores in the range **0–200**. It should then determine the number of students having scores in each of the following ranges:  
 **0–24, 25–49, 50–74, 75–99, 100–124, 125–149, 150–174, and 175–200**.  
Output the score ranges and the number of students. (Run your program with the following input data): 
```
76, 89, 150, 135, 200, 76, 12, 100, 150, 28, 178, 189, 167, 
200, 175, 150, 87, 99, 129, 149, 176, 
200, 87, 35, 157, 189
```
  
**Note: Ch8_Ex4Data.txt is provided for you to use**  

### CH08PE04 Test  
**Input:**  
*none*  
**Output:**  
```
   Range       # of Students  
  0 -  24              1  
 25 -  49              2  
 50 -  74              0  
 75 -  99              6  
100 - 124              1  
125 - 149              3  
150 - 174              5  
175 - 200              8  
```

## CH08PE06 Instructions  
The history teacher at your school needs help in grading a True/False test. The students’ IDs and test answers are stored in a file. The first entry in the file contains answers to the test in the form:  
**TFFTFFTTTTFFTFTFTFTT**  
Every other entry in the file is the student ID, followed by a blank, followed by the student’s responses. For example, the entry:  
**ABC54301 TFTFTFTT TFTFTFFTTFT**  
indicates that the student ID is **ABC54301** and the answer to question 1 is True, the answer to question 2 is False, and so on. This student did not answer question 9. 

The exam has 20 questions, and the class has more than 150 students. Each correct answer is awarded two points, each wrong answer gets one point deducted, and no answer gets zero points. 

Write a program that processes the test data. The output should be the student’s ID, followed by the answers, followed by the test score, followed by the test grade. Assume the following grade scale:  
**90%–100%, A; 80%–89.99%, B; 70%–79.99%, C; 60%–69.99%, D; and 0%–59.99%, F**  
**Note: Ch8_Ex6Data.txt is provided for you to use**  

### CH08PE06 Test  
**Input:**  
*none*  
**Output:**  
```
Processing Data
Key: TTFTFTTTFTFTFFTTFTTF
ABC54102 T FTFTFTTTFTTFTTF TF  27  D
DEF56278 TTFTFTTTFTFTFFTTFTTF  40  A
ABC42366 TTFTFTTTFTFTFFTTF     34  B
ABC42586 TTTTFTTT TFTFFFTF     26  D
```
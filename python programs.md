&#x20;                                               python programs



\#program 1

write a programs for simple data input using input() and formatted output using print()



name=input("Enter your name: ")

print("Hello", name)





output :Enter your name: Mounika

Hello Mounika



\#program 2

implement programs for computing area ,simple interest , and basic arithmetic expressions.



length=float(input("enter length:"  ))

breadth=float(input("enter breadth:"))

area= length \* breadth

print("area of rectangle",area)



**output** :enter length:5

enter breadth:2

area of rectangle 10.0



principal = float(input("Enter principal amount: "))

rate = float(input("Enter rate of interest: "))

time = float(input("Enter time (in years): "))



si = (principal \* rate \* time) / 100



print(f"Simple Interest = {si}")



output: Enter principal amount: 30

Enter rate of interest: 2

Enter time (in years): 1

Simple Interest = 0.6



a = float(input("Enter first number: "))

b = float(input("Enter second number: "))



print(f"Addition = {a + b}")

print(f"Subtraction = {a - b}")

print(f"Multiplication = {a \* b}")

print(f"Division = {a / b}")

print(f"Modulus = {a % b}")



output: Enter first number: 7

Enter second number: 8

Addition = 15.0

Subtraction = -1.0

Multiplication = 56.0

Division = 0.875

Modulus = 7.0



\#program 3

code program for number comparison ,grading system ,and decision making using elif-else



a = float(input("Enter first number: "))

b = float(input("Enter second number: "))



if a > b:

&#x20;   print("First number is greater")

elif a < b:

&#x20;   print("Second number is greater")

else:

&#x20;   print("Both numbers are equal")



output: Enter first number: 4

Enter second number: 10

Second number is greater



marks = float(input("Enter your marks: "))



if marks >= 90:

&#x20;   print("Grade: A")

elif marks >= 75:

&#x20;   print("Grade: B")

elif marks >= 50:

&#x20;   print("Grade: C")

else:

&#x20;   print("Grade: Fail")



output:Enter your marks: 95

Grade: A



year = int(input("Enter a year: "))



if (year % 4 == 0 and year % 100 != 0):

&#x20;   print("Leap Year")

elif (year % 400 == 0):

&#x20;   print("Leap Year")

else:

&#x20;   print("Not a Leap Year")



output:Enter a year: 2008

Leap Year



\#program 4

&#x20;generate multiplication tables na d compute sequence sums using for loop



num = int(input("Enter a number: "))



print("\\nMultiplication Table:")

for i in range(1, 11):

&#x20;   print(f"{num} x {i} = {num \* i}")



n = int(input("\\nEnter n for sum: "))

sum = 0



for i in range(1, n + 1):

&#x20;   sum += i



print("Sum =", sum)



Output:

Enter a number: 5



Multiplication Table:

5 x 1 = 5

5 x 2 = 10

5 x 3 = 15

5 x 4 = 20

5 x 5 = 25

5 x 6 = 30

5 x 7 = 35

5 x 8 = 40

5 x 9 = 45

5 x 10 = 50 

Enter n for sum: 5

Sum = 15



\#program 5

implement programs such as factorial calculation using while loops.



n = int(input("Enter a number: "))



fact = 1

i = 1



while i <= n:

&#x20;   fact \*= i

&#x20;   i += 1



print(f"Factorial of {n} = {fact}")



output:Enter a number: 3

Factorial of 3 = 6



\#program 6

write a program to determine whether a number is even or odd



num = int(input("Enter a number: "))



if num % 2 == 0:

&#x20;   print("The number is Even")

else:

&#x20;   print("The number is Odd")



output:Enter a number: 92

The number is Even







